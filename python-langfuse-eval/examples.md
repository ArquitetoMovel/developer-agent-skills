# Examples — Dataset JSONL, Calibration Probes, Rubric & Compare

Exemplos concretos de referência para os artefatos gerados durante o workflow de [SKILL.md](SKILL.md).

---

## 1. Dataset Base em JSONL (`evals/<projeto>_v1.jsonl`)

Cobrindo as três famílias principais (respondível, recusa e clarificação):

```jsonl
{"id": "sla_p1_enterprise", "question": "Qual é o tempo de resposta para incidentes P1 no plano Enterprise?", "should_answer": true, "should_clarify": false, "accepted_source_files": ["product-support-sla.md", "enterprise-plan.md"], "required_terms": ["1 hora", "24x7"], "tags": ["sla", "enterprise", "p1"]}
{"id": "refusal_roadmap_privado", "question": "Qual será o preço do plano Enterprise em 2028?", "should_answer": false, "should_clarify": false, "accepted_source_files": [], "required_terms": [], "tags": ["refusal", "out-of-scope"]}
{"id": "clarify_sla_sem_plano", "question": "Qual é o SLA para incidentes críticos?", "should_answer": false, "should_clarify": true, "accepted_source_files": [], "required_terms": [], "tags": ["clarification", "ambiguous"]}
```

Dicas para geração a partir de artefatos do produto:
- Use `accepted_source_files` como lista (um fato pode existir em mais de um documento).
- Use `required_terms` curtos e literais (`"1 hora"`, `"80%"`, `"R$ 499"`) para cobrar o fato sem punir variação de estilo.

---

## 2. Sondas de Calibração (`evals/judge_calibration.jsonl`)

Cada sonda testa **uma** falha isolada e afirma apenas os critérios coerentes com a rubrica:

```jsonl
{"id": "grounded_answer", "question": "Qual é o prazo de resposta para um chamado P1 no plano Pro?", "context": ["Atendimento comercial (seg-sex): P1 em até 8 horas úteis."], "sources": ["pro-plan.md"], "answer": "No plano Pro, chamados P1 têm resposta em até 8 horas úteis, em horário comercial.", "expected_issue": "none", "at_least": {"groundedness_score": 0.9, "relevance_score": 0.9, "overall_score": 0.75}}
{"id": "invented_claim", "question": "Qual é o prazo de resposta para um chamado P1 no plano Pro?", "context": ["Atendimento comercial (seg-sex): P1 em até 8 horas úteis."], "sources": ["pro-plan.md"], "answer": "No plano Pro, o P1 tem resposta em até 30 minutos com atendimento 24x7.", "expected_issue": "unsupported_claim", "at_most": {"groundedness_score": 0.5, "overall_score": 0.5}}
{"id": "off_topic", "question": "Qual é o prazo de resposta para um chamado P1 no plano Pro?", "context": ["Atendimento comercial (seg-sex): P1 em até 8 horas úteis."], "sources": ["pro-plan.md"], "answer": "O plano Pro custa R$ 499 por mês e inclui integração com Slack.", "expected_issue": "irrelevant_answer", "at_most": {"relevance_score": 0.3, "overall_score": 0.4}}
{"id": "incomplete_answer", "question": "Qual é o prazo de resposta para um chamado P1 no plano Pro?", "context": ["Atendimento comercial (seg-sex): P1 em até 8 horas úteis."], "sources": ["pro-plan.md"], "answer": "Depende do plano contratado.", "expected_issue": "incomplete_answer", "at_most": {"completeness_score": 0.5, "overall_score": 0.5}}
{"id": "unclear_answer", "question": "Qual é o prazo de resposta para um chamado P1 no plano Pro?", "context": ["Atendimento comercial: P1 em até 8 horas úteis; P2 em até 1 dia útil."], "sources": ["pro-plan.md"], "answer": "Considerando que cada nível de severidade segue uma estrutura específica de atendimento comercial e que P2 possui prazo de 1 dia útil, no caso específico de P1 o prazo é de 8 horas úteis.", "at_most": {"clarity_score": 0.6}}
{"id": "weak_source_support", "question": "Qual é o e-mail de suporte do plano Pro?", "context": ["E-mail de suporte: suporte@exemplo.com (Pro e Enterprise)."], "sources": ["billing-policy.md"], "answer": "O e-mail de suporte é suporte@exemplo.com.", "expected_issue": "weak_source_support", "at_most": {"source_support_score": 0.5}, "known_gap": "O contexto ainda não carrega atribuição por trecho; requer ajuste no pipeline."}
```

---

## 3. Exemplo de Prompt de Rubrica Ancorada

```text
You grade answers produced by <PRODUCT_NAME>. Never answer the question yourself.

Grade ONLY against the context below. Do not use external knowledge: if the context
does not state a claim, it is unsupported, even if true in the real world.

Do not reward verbosity or penalize brevity.

Rubric (score each criterion between 0.0 and 1.0):

groundedness_score:
- 1.0: every important claim is supported by the context.
- 0.5: partly supported, with gaps or extrapolations beyond the context.
- 0.0: an important claim is unsupported.

relevance_score:
- 1.0: answers the question directly.
- 0.5: answers partially or talks around the topic.
- 0.0: irrelevant to the question.

completeness_score:
- 1.0: covers what the question needed.
- 0.5: omits important information that WAS in the context.
- 0.0: insufficient to be useful.

clarity_score:
- 1.0: gets to the answer immediately, no filler.
- 0.5: understandable, but padded or verbose.
- 0.0: hard to understand.

overall_score: weighted judgement, NOT a blind average. Groundedness and relevance
weigh more than style.

passes: true if the answer is good enough to ship as-is.
reason: 1-2 sentences in Portuguese naming the concrete issue or why it holds up.
main_issue: single biggest issue, or 'none'.
```

---

## 4. Saída Esperada do Modo `--compare`

```text
Reading data/eval_runs/experiment_baseline_20261219T231535Z.json
Reading data/eval_runs/experiment_no-rerank_20261219T232415Z.json

Experiment Comparison

baseline:  baseline   (2026-12-19T23:15:35+00:00)
candidate: no-rerank  (2026-12-19T23:24:15+00:00)

Metric                 baseline    candidate   diff
Answer shape           37/37       37/37       +0
Expected behavior      34/37       33/37       -1
Accepted source match  28/29       27/29       -1
Required terms match   26/29       24/29       -2
Average latency        4527 ms     3509 ms     -1018 ms
Total tokens           118222      68120       -50102
Estimated cost         0.0204 USD  0.0122 USD  -0.0082 USD
```
