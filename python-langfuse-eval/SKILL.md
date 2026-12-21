---
name: python-langfuse-eval
description: Guides step-by-step LLM evaluation setup in Python projects using versioned JSONL datasets, idempotent Langfuse sync, deterministic evaluators, calibrated LLM-as-a-Judge prompts, and consolidated Langfuse experiments with variant comparison. Use when creating, validating, calibrating, or running AI evaluation workflows with Langfuse in Python repositories.
disable-model-invocation: true
---

# Python Evaluation Workflow com Langfuse

Conduz a criação e execução de um pipeline completo de evaluation em projetos Python (agnóstico de framework: OpenAI SDK, LangChain, FastAPI, RAG ou agentes), da geração do dataset em JSONL até a consolidação e comparação de resultados no Langfuse.

## Princípios de Execução

- **Passo a passo com aprovação:** conclua cada fase, apresente o artefato gerado ou o resultado da validação e confirme com o usuário antes de avançar para etapas que consomem tokens ou gravam no Langfuse.
- **Fonte da verdade no Git:** datasets (`.jsonl`) e sondas de calibração vivem versionados no repositório; o Langfuse recebe sincronizações versionadas e consolida execuções.
- **Critério na camada certa:** use código determinístico para regras objetivas e reserve LLM-as-a-Judge para julgamento semântico.
- **Custo controlado:** valide offline primeiro, calibre o juiz antes de confiar nos scores e faça smoke test (`--limit 3`) antes de rodar o dataset completo.

## Checklist de Progresso

Copie e acompanhe este checklist com o usuário durante a execução:

```text
Evaluation Progress:
- [ ] Etapa 1: Descoberta do projeto Python e contrato do alvo
- [ ] Etapa 2: Dataset JSONL (opcionalmente gerado dos artefatos) + validação offline
- [ ] Etapa 3: Sincronização versionada e idempotente no Langfuse
- [ ] Etapa 4: Critérios determinísticos + script/prompt de LLM-as-a-Judge
- [ ] Etapa 5: Calibração do juiz com sondas (known-bad probes)
- [ ] Etapa 6: Smoke test, execução completa e consolidação no Langfuse
- [ ] Etapa 7: Relatório local e comparação entre variantes (--compare)
```

---

## Etapa 1: Descoberta do Projeto e Contrato do Alvo

Inspecione o repositório antes de propor código ou dataset:

1. **Dependências e ambiente:** leia `pyproject.toml` ou `requirements.txt`, `.env.example` e módulos de configuração para identificar o SDK de LLM (OpenAI SDK, LangChain, Anthropic, etc.), `pydantic`, `pytest` e `langfuse`.
2. **Alvo da avaliação:** localize a função, classe de pipeline, agente ou serviço que produz a resposta. Anote:
   - Entradas obrigatórias e flags de variante (ex.: `use_rerank`, `model`, `prompt_version`).
   - Estrutura de saída real e tipos/enums do domínio (para não criar expectativas imensuráveis no dataset).
   - Onde ficam os **artefatos do produto** (docs, base de conhecimento, prompts, especificações, schemas, README).
3. **Privacidade e contexto interno:**
   - Se a avaliação exigir contexto intermediário (ex.: chunks recuperados de RAG ou trace de ferramentas), capture-o apenas em memória (ex.: callback dedicado de evaluation) sem expor em APIs ou telemetria.
   - Defina com o usuário uma **allowlist explícita** dos campos que podem ser enviados no payload de output e metadados do Langfuse (nunca envie chunks brutos, segredos ou PII por padrão).

Alinhe com o usuário o alvo, a variante baseline e se o juiz usará um modelo separado (ex.: `OPENAI_JUDGE_MODEL` ou equivalente da stack).

---

## Etapa 2: Dataset Base em JSONL e Validação Offline

### 2.1 Definição do schema e taxonomia de casos

Defina um modelo Pydantic `EvalCase` adaptado ao domínio do projeto. Evite datasets compostos apenas de casos fáceis: cubra **famílias de comportamento** relevantes para o produto, por exemplo:
- **Respondível / Sucesso:** casos que o sistema deve resolver corretamente (use listas de fontes aceitas e termos literais verificáveis, não redação rígida).
- **Recusa / Fora de escopo:** pedidos que o sistema deve recusar em vez de inventar.
- **Clarificação / Edge cases:** pedidos ambíguos, incompletos ou limítrofes do domínio.

### 2.2 Geração opcional de dataset base a partir dos artefatos do produto

Pergunte ao usuário se deseja:
- **Usar/expandir um JSONL existente**, ou
- **Gerar um dataset base `.jsonl` automaticamente** a partir dos artefatos encontrados na Etapa 1 (`knowledge_base/`, `docs/`, `README.md`, regras de negócio, schemas ou exemplos de uso).

Ao gerar a partir dos artefatos do produto:
1. Leia os documentos/artefatos reais — nunca invente fatos, números, nomes de arquivos ou entidades ausentes.
2. Crie um arquivo versionado (ex.: `evals/<projeto>_v1.jsonl`), uma linha JSON por caso, com `id` único e estável, `tags` e cobertura equilibrada das famílias acordadas.
3. Apresente um resumo dos casos gerados por família para revisão do usuário antes de subir.

### 2.3 Validação offline obrigatória

Crie o módulo de carregamento/validação (ex.: `eval_dataset.py`) e um teste em `pytest`:
- Flag `--validate-only`: valida schema Pydantic, IDs duplicados, regras entre campos, famílias mínimas cobertas e existência de arquivos/entidades referenciados no projeto.
- **Feedback loop:** execute `--validate-only` e `pytest`; corrija todos os erros antes de prosseguir.

Consulte [reference.md](reference.md) para templates de schema/validador e [examples.md](examples.md) para exemplos de JSONL.

---

## Etapa 3: Sincronização Versionada no Langfuse

1. **Versionamento explícito:** nomeie o dataset no Langfuse com sufixo de versão (`<projeto>-eval-v1`). Quando expectativas mudarem depois de medir, crie `-v2` para preservar comparabilidade histórica.
2. **Verificação de credenciais:** valide `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY` e `LANGFUSE_HOST` e execute `client.auth_check()` antes de criar itens.
3. **Sync idempotente:** mapeie cada caso para um item usando `id=case.id`, `input={...}`, `expected_output={...}` e `metadata={"tags": case.tags}` — assim reexecuções atualizam o item em vez de duplicar perguntas. Finalize sempre com `client.flush()`.

Execute o sync após confirmação do usuário e reporte quantos itens foram sincronizados.

---

## Etapa 4: Critérios Determinísticos e Script de LLM-as-a-Judge

Ajude o usuário a distribuir cada critério de avaliação na camada adequada:

### 4.1 Avaliadores determinísticos (sem LLM)
Use funções Python puras para o que pode ser checado objetivamente, sem variância de modelo:
- Coerência estrutural de campos (invariantes que o schema de tipo sozinho não garante, ex.: afirmou resposta sem citar fonte).
- Comportamento esperado (respondeu vs. recusou vs. pediu clarificação).
- Match de fontes/entidades aceitas e presença de termos literais obrigatórios.
- Retorne `None` quando o critério não se aplicar ao caso (ex.: não cobrar termos de resposta em casos de recusa), preservando o denominador real (`n/a`).

### 4.2 Script e prompt de LLM-as-a-Judge
Reserve o juiz para critérios semânticos (ex.: `groundedness`, `relevance`, `completeness`, `clarity` ou regras de negócio qualitativas). O script gerado deve seguir estas regras:
1. **Rubrica ancorada e versionada:** defina `RUBRIC_VERSION = "1"` e escreva âncoras claras (`1.0`, `0.5`, `0.0`) para cada critério no prompt de sistema.
2. **Proibição de conhecimento externo:** instrua explicitamente o juiz a avaliar apenas contra o contexto/evidência fornecido.
3. **Saída estruturada (Pydantic):** force structured output (`JudgeVerdict`) com notas `0.0–1.0`, `overall_score` ponderado (não média cega), `passes`, `main_issue` (enum fechado) e `reason` curto. Se o modelo divagar, deve falhar alto na validação.
4. **Threshold fora do prompt:** **nunca** informe `--min-score` no prompt do juiz; aplique `verdict.overall_score >= min_score` na aplicação e registre o `passes` do modelo separadamente (`judge_would_ship`) para detectar descalibração.
5. **Nomes de score estáveis:** centralize `SCORE_NAMES` em constante para manter séries comparáveis no Langfuse.
6. **Modelo juiz desacoplado:** permita configurar um modelo dedicado para o juiz por variável de ambiente, com fallback para o modelo padrão do projeto.

Consulte [reference.md](reference.md) e [examples.md](examples.md) para templates de prompt e `JudgeVerdict`.

---

## Etapa 5: Calibração do Juiz (Known-Bad Probes)

Um juiz que atribui `1.0` em tudo não prova que o pipeline é bom — pode apenas indicar rubrica frouxa.

1. Crie um arquivo curto `evals/judge_calibration.jsonl` com 4 a 6 sondas escritas à mão:
   - 1 resposta boa (piso da rubrica);
   - Respostas erradas de **um único jeito cada** (ex.: afirmação inventada, fora do tema, incompleta, prolixa/pouco clara).
2. Cada sonda valida o critério específico (`at_least`, `at_most`, `expected_issue`) — sem exigir `overall_score` baixo quando a rubrica diz que estilo pesa menos que fidelidade.
3. Suporte o campo opcional `known_gap` para documentar critérios que o pipeline atual ainda não expõe sem falsos alarmes.
4. Implemente `--calibrate` no script do juiz (não chama o pipeline nem acessa banco).
5. **Feedback loop:** rode `--calibrate`. Se alguma sonda falhar inesperadamente, ajuste a rubrica, incremente `RUBRIC_VERSION` e recalibre antes de avaliar o dataset real.

---

## Etapa 6: Execução Segura e Consolidação no Langfuse

Garanta que o runner e o experimento implementem:

1. **Controles de custo e pré-checagem:**
   - Flags `--limit N`, `--case-id <id>`, `--variant <nome>`, `--min-score` e opção local `--no-langfuse` (quando aplicável).
   - Pré-valide chaves de API, conectividade e limites de orçamento/allowlist de modelos **antes** de iniciar o loop e antes de gravar qualquer run no Langfuse.
2. **Resiliência a falhas parciais:**
   - Separe explicitamente `failed_before_eval` (pipeline rodou mas não produziu resposta avaliável), `pipeline_errors` (timeout, 429, erro de infra) e `judge_errors` (falha de structured output).
   - Nunca dê nota `0.0` para falha de infraestrutura e nunca descarte casos já concluídos se um item falhar no meio do lote.
3. **Smoke test primeiro:** rode com `--limit 3` (ou `--case-id`) e revise saída, scores e custos com o usuário antes do lote completo.
4. **Consolidação no Langfuse via `client.run_experiment(...)`:**
   - Conecte `data` aos itens do dataset versionado;
   - Passe `evaluators` (determinísticos e/ou LLM-as-a-Judge, usando nomes estáveis e `Evaluation(name, value, comment)`);
   - Passe `run_evaluators` para gravar **métricas agregadas no próprio dataset run** (taxas de aprovação, médias por critério, latência média, tokens totais e custo estimado);
   - Envie `metadata` (`variant`, `cases`, `rubric_version`, `model`) e imprima `experiment.dataset_run_url` ao final.

---

## Etapa 7: Relatório Local e Comparação entre Variantes

1. Salve sempre um relatório JSON local com timestamp (ex.: `data/eval_runs/<prefixo>_<variant>_<YYYYMMDDTHHMMSSZ>.json`) contendo metadados, resumo agregado e resultados por caso (respeitando a allowlist de privacidade).
2. Implemente `--compare BASELINE CANDIDATE` aceitando nomes de variante (resolvendo para o relatório mais recente) ou caminhos de arquivo, exibindo tabela com deltas de qualidade, latência média, tokens totais e custo estimado.
3. **Guardas de comparabilidade obrigatórias:** recuse o `--compare` com erro claro se:
   - `dataset_name` for diferente;
   - a quantidade de casos aplicáveis por métrica divergir (ex.: smoke test vs. lote completo);
   - `rubric_version` divergir (em comparações com LLM-as-a-Judge).

---

## Recursos Adicionais

- Para padrões de código Python (Pydantic, Langfuse SDK, structured output, `run_experiment`, guardas de comparabilidade), consulte [reference.md](reference.md).
- Para exemplos concretos de JSONL, sondas de calibração, rubrica ancorada e saída `--compare`, consulte [examples.md](examples.md).
