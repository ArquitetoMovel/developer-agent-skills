# Reference Patterns — Python Evaluation & Langfuse

Padrões reutilizáveis e agnósticos de framework Python para implementar cada etapa do workflow descrito em [SKILL.md](SKILL.md). Adapte imports e nomes de módulos à arquitetura do projeto alvo.

---

## 1. Schema do Dataset e Validação Offline (`eval_dataset.py`)

```python
from pathlib import Path
from pydantic import BaseModel, Field, ValidationError, model_validator


class EvalCase(BaseModel):
    id: str
    input_text: str  # ou "question" conforme o domínio
    expected_behavior: str = "answer"  # ex.: "answer" | "refusal" | "clarification"
    accepted_sources: list[str] = Field(default_factory=list)
    required_terms: list[str] = Field(default_factory=list)
    tags: list[str] = Field(min_length=1)

    @model_validator(mode="after")
    def validate_rules(self) -> "EvalCase":
        if not self.id.strip() or not self.input_text.strip():
            raise ValueError("id and input_text cannot be empty")
        if self.expected_behavior == "answer" and not self.required_terms:
            raise ValueError("answerable cases require required_terms")
        if self.expected_behavior != "answer" and self.accepted_sources:
            raise ValueError("non-answerable cases should not require sources")
        return self


def load_jsonl(path: Path) -> list[EvalCase]:
    cases: list[EvalCase] = []
    with path.open(encoding="utf-8") as handle:
        for line_no, raw in enumerate(handle, start=1):
            raw = raw.strip()
            if not raw:
                continue
            try:
                cases.append(EvalCase.model_validate_json(raw))
            except ValidationError as exc:
                raise ValueError(f"{path}:{line_no}: {exc}") from exc
    return cases


def validate_cases(cases: list[EvalCase], known_sources: set[str] | None = None) -> list[str]:
    errors: list[str] = []
    seen: set[str] = set()
    for case in cases:
        if case.id in seen:
            errors.append(f"duplicated id: {case.id}")
        seen.add(case.id)
        if known_sources is not None:
            unknown = sorted(set(case.accepted_sources) - known_sources)
            if unknown:
                errors.append(f"{case.id}: unknown sources: {', '.join(unknown)}")
    return errors
```

Adicione um teste `pytest` que carrega o JSONL e verifica:
- `validate_cases(cases) == []`
- presença de cada família esperada (ex.: `answer`, `refusal`, `clarification`).

---

## 2. Sync Idempotente no Langfuse

```python
from langfuse import Langfuse


def connect_langfuse(public_key: str, secret_key: str, host: str) -> Langfuse:
    if not public_key or not secret_key:
        raise RuntimeError("LANGFUSE_PUBLIC_KEY and LANGFUSE_SECRET_KEY are required")
    client = Langfuse(public_key=public_key, secret_key=secret_key, host=host)
    if not client.auth_check():
        raise RuntimeError(f"Langfuse rejected credentials for {host}")
    return client


def sync_dataset(client: Langfuse, dataset_name: str, description: str, cases: list[EvalCase]) -> int:
    client.create_dataset(name=dataset_name, description=description)
    for case in cases:
        client.create_dataset_item(
            dataset_name=dataset_name,
            id=case.id,  # idempotente: atualiza em vez de duplicar
            input={"question": case.input_text},
            expected_output=case.model_dump(exclude={"id", "input_text"}),
            metadata={"tags": case.tags},
        )
    client.flush()
    return len(cases)
```

---

## 3. Captura Segura de Contexto e Allowlist de Output

Quando o sistema usa contexto interno (ex.: chunks RAG), entregue os textos ao avaliador apenas em memória via callback — nunca nos campos serializados pela API ou telemetria:

```python
def run_for_evaluation(pipeline, question: str) -> tuple[object, list[str]]:
    contexts: list[str] = []
    result = pipeline.run(question, on_context=contexts.extend)
    return result, contexts
```

No `task` enviado ao Langfuse, construa o dicionário por **allowlist** (nunca removendo chaves de um payload grande):

```python
def safe_experiment_output(result, latency_ms: float, total_tokens: int, cost_usd: float) -> dict:
    return {
        "answer": result.answer,
        "behavior": result.behavior,
        "sources": list(dict.fromkeys(result.sources)),
        "total_ms": latency_ms,
        "total_tokens": total_tokens,
        "estimated_cost_usd": cost_usd,
    }
```

---

## 4. LLM-as-a-Judge Estruturado (SDK Agnóstico)

```python
from typing import Literal
from pydantic import BaseModel, Field

RUBRIC_VERSION = "1"

SCORE_NAMES = {
    "groundedness_score": "judge_groundedness",
    "relevance_score": "judge_relevance",
    "completeness_score": "judge_completeness",
    "clarity_score": "judge_clarity",
    "overall_score": "judge_overall",
}
PASS_SCORE_NAME = "judge_pass"

MainIssue = Literal[
    "unsupported_claim",
    "incomplete_answer",
    "irrelevant_answer",
    "unclear_answer",
    "none",
]


class JudgeVerdict(BaseModel):
    groundedness_score: float = Field(ge=0.0, le=1.0)
    relevance_score: float = Field(ge=0.0, le=1.0)
    completeness_score: float = Field(ge=0.0, le=1.0)
    clarity_score: float = Field(ge=0.0, le=1.0)
    overall_score: float = Field(ge=0.0, le=1.0)
    passes: bool
    reason: str
    main_issue: MainIssue = "none"


def passed(verdict: JudgeVerdict, min_score: float) -> bool:
    # Limiar aplicado na aplicação, nunca informado no prompt do juiz.
    return verdict.overall_score >= min_score
```

**Com OpenAI SDK:**
```python
from openai import OpenAI

client = OpenAI()
response = client.beta.chat.completions.parse(
    model=judge_model,
    messages=[
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": user_prompt},
    ],
    response_format=JudgeVerdict,
)
verdict: JudgeVerdict = response.choices[0].message.parsed
```

**Com LangChain:**
```python
from langchain.chat_models import init_chat_model

model = init_chat_model(judge_model, model_provider="openai")
judge = model.with_structured_output(JudgeVerdict)
verdict: JudgeVerdict = judge.invoke(messages)
```

---

## 5. Consolidação no Langfuse com `run_experiment` e `run_evaluators`

```python
from langfuse import Evaluation


def required_terms_evaluator(*, output, expected_output, **kwargs) -> Evaluation | None:
    if expected_output.get("expected_behavior") != "answer":
        return None  # n/a: não distorce o denominador
    answer = (output.get("answer") or "").casefold()
    missing = [t for t in expected_output["required_terms"] if t.casefold() not in answer]
    return Evaluation(
        name="eval_required_terms_match",
        value=0.0 if missing else 1.0,
        comment=f"missing: {', '.join(missing)}" if missing else "all terms present",
    )


def run_summary_evaluator(*, item_results, **kwargs) -> list[Evaluation]:
    latencies = [r.output["total_ms"] for r in item_results if r.output.get("total_ms") is not None]
    total_tokens = sum(r.output.get("total_tokens", 0) for r in item_results)
    total_cost = round(sum(r.output.get("estimated_cost_usd", 0.0) for r in item_results), 6)

    aggregates = [
        Evaluation(name="experiment_total_tokens", value=float(total_tokens)),
        Evaluation(name="experiment_estimated_cost_usd", value=total_cost),
    ]
    if latencies:
        aggregates.append(
            Evaluation(
                name="experiment_average_latency_ms",
                value=round(sum(latencies) / len(latencies), 2),
            )
        )
    return aggregates


experiment = client.run_experiment(
    name=experiment_name,
    description=experiment_description,
    data=selected_items,
    task=target_fn,
    evaluators=[required_terms_evaluator, judge_evaluator],
    run_evaluators=[run_summary_evaluator],
    metadata={
        "variant": variant,
        "cases": str(len(selected_items)),
        "rubric_version": RUBRIC_VERSION,
        "judge_model": judge_model,
    },
    max_concurrency=1,  # ajuste se não houver estado compartilhado/ledger
)
```

---

## 6. Guardas de Comparabilidade (`--compare`)

```python
def ensure_comparable(baseline: dict, candidate: dict, score_names: list[str]) -> None:
    if baseline["dataset_name"] != candidate["dataset_name"]:
        raise ValueError(
            f"different datasets: {baseline['dataset_name']} vs {candidate['dataset_name']}"
        )
    if baseline.get("rubric_version") != candidate.get("rubric_version"):
        raise ValueError(
            f"different rubric versions: {baseline.get('rubric_version')} vs {candidate.get('rubric_version')}"
        )
    mismatched = [
        name
        for name in score_names
        if baseline["summary"][f"{name}_applicable"] != candidate["summary"][f"{name}_applicable"]
    ]
    if mismatched:
        raise ValueError(
            f"incomparable case counts for {', '.join(mismatched)}: "
            f"{baseline['total_cases']} vs {candidate['total_cases']} cases"
        )
```
