---
name: spec-api-integration-builder
description: Creates and refines technical Feature Design Docs (FDD) for integration APIs, SDKs, middleware, and contract changes, covering public contracts, configuration, concurrency, error handling and fallbacks, observability, compatibility, quantitative acceptance criteria, risks, and optional JSON export. Supports both repository-backed discovery and one-question-at-a-time greenfield interviews when no prior code or documentation exists. Use when writing or reviewing an API integration specification, Feature Design Doc (FDD), SDK interface design, or technical spec with security, performance, or compatibility impacts.
metadata:
  version: 2.2.0
---

# spec-api-integration-builder: Feature Design Doc (FDD)

Conduz a criação e revisão de um **FDD (Feature Design Doc)** técnico, claro e acionável, descrevendo **como implementar uma feature específica** no contexto do HLD, sem repetir a narrativa de negócio do PRD e com foco em comportamento técnico verificável.

## Quando usar

- Ao especificar uma nova API de integração (HTTP/REST, gRPC, webhook, fila/stream), SDK ou middleware.
- Ao alterar contratos públicos, payloads, headers, assinaturas ou opções de configuração.
- Ao projetar componentes com impacto relevante em concorrência, resiliência, segurança/PII, performance ou compatibilidade.
- Quando não existe código-fonte nem documentação prévia e o usuário precisa construir o FDD do zero por entrevista guiada.

**Quando não usar:** narrativa puramente de negócio sem contrato técnico (prefira um PRD) ou documentação genérica de usuário final (`README.md`).

## Checklist de Progresso

Copie e acompanhe este checklist durante a execução:

```text
FDD Progress:
- [ ] Fase 1: Diagnóstico de insumos (Modo A: Com insumos | Modo B: Entrevista Greenfield)
- [ ] Fase 2: Redação do FDD em português seguindo o template oficial
- [ ] Fase 3: Revisão crítica contra o checklist de qualidade técnica
- [ ] Fase 4: Entrega, salvamento em docs/fdd-<slug>.md e oferta de exportação em JSON
```

---

## Fase 1: Descoberta e Alinhamento

Verifique primeiro se há insumos no workspace ou na mensagem do usuário e siga o fluxo correspondente:

### Modo A: Com insumos (código, contratos ou documentação existentes)

1. **Inspecione o repositório ou artefatos:** leia manifestos (`go.mod`, `package.json`, `pyproject.toml`, `pom.xml`, etc.), contratos existentes (OpenAPI, `.proto`, interfaces públicas), infraestrutura local (`Dockerfile`, `docker-compose.yml`) e observabilidade para extrair fatos reais em vez de assumir versões ou ferramentas.
2. **Cubra apenas lacunas críticas:** pergunte o que não estiver definido nos insumos (encaixe no HLD, política de fallback, metas numéricas, proteção de PII, exclusões de escopo), sem repetir perguntas já respondidas pelo código.
3. **Respeite pedidos diretos:** se o usuário fornecer todos os detalhes ou pedir geração imediata, siga direto para a Fase 2 rotulando eventuais lacunas como **hipótese**.

### Modo B: Sem insumos prévios (Greenfield / Entrevista Estruturada)

Ative este modo quando **não existir repositório, código-fonte, contrato nem documentação prévia** (ou quando o usuário pedir para desenhar o FDD do zero). Siga rigorosamente [references/interview-guide.md](references/interview-guide.md):

1. **Faça uma pergunta por vez** e aguarde a resposta antes de avançar.
2. Use linguagem técnica simples e direta e **não use travessões "—"**.
3. Se o usuário não souber responder, ofereça **2 ou 3 opções plausíveis** marcando a escolha como **hipótese**.
4. Ao final de cada etapa da entrevista, apresente um **resumo curto (3 a 6 linhas)** e peça confirmação.
5. Em caso de inconsistências, **sinalize e peça ajuste antes de continuar**.
6. Não invente detalhes técnicos sem rotular explicitamente como **hipótese**.
7. Durante a entrevista, consolide internamente os dados seguindo [templates/fdd-schema.json](templates/fdd-schema.json).

---

## Fase 2: Redação do FDD

Redija o documento em português usando [templates/fdd-template.md](templates/fdd-template.md) como modelo de saída e [references/fdd-example-rate-limiter.md](references/fdd-example-rate-limiter.md) como referência de profundidade.

Garanta cobertura de todas as seções essenciais:

1. **Cabeçalho de metadados:** nome da feature, versão, data (`YYYY-MM-DD`) e responsável técnico.
2. **Contexto e motivação técnica:** problema técnico real, encaixe no HLD, atores, limites, suposições e restrições explícitas.
3. **Objetivos técnicos:** resultados técnicos mensuráveis e garantias/invariantes determinísticos.
4. **Escopo e exclusões:** listas explícitas de **Incluído** e **Excluído**.
5. **Fluxos detalhados e diagramas:** fluxo principal, fluxos alternativos e exceções (validações, persistência, cache, chamadas externas) e diagramas opcionais (sequência, fluxo ou estados; se omitidos, registrar explicitamente).
6. **Contratos públicos (assinaturas, endpoints, headers, exemplos):** tipo (`function|method|http_endpoint|queue|stream|sdk`), assinatura/rota, método, semântica de status/headers, exemplos mínimos de requisição/resposta ou uso, limites (taxa, tamanho de payload, timeout) e compatibilidade/versionamento.
7. **Configuração e opções** *(incluir quando houver opções configuráveis, parâmetros com defaults, storage/runtime ou setup local)*: linguagem/runtime, armazenamento, Docker/Compose local, segurança e rede (TLS/mTLS, credenciais via env, pools, timeouts), estrutura pública de opções e validações *fail-fast* na inicialização.
8. **Erros, exceções e fallback:** concorrência e atomicidade (quando houver estado compartilhado/alta concorrência), matriz de erros previstos e tratamentos, estratégias de resiliência (`timeouts`, `retries`, `backoff`, `circuit breaker`), política de fallback (`fail-open` vs. `fail-closed`, quando usar e quando não usar) e invariantes críticos.
9. **Observabilidade:** métricas essenciais, logs estruturados (formato, campos, níveis, supressão de ruído), tracing (spans e amostragem), proteção de dados sensíveis (PII: hash/mascaramento, TTL, TLS/mTLS) e dashboards/alertas mínimos.
10. **Dependências e compatibilidade:** tabela `Componente | Versão mínima | Observações` e garantias de compatibilidade/paridade e versionamento semântico.
11. **Critérios de aceite técnicos:** checklist objetivo com metas numéricas (funcional/contratos, testes automatizados/cobertura/concorrência/fuzzing, performance/p95/p99/throughput/soak test, resiliência/fault-injection e observabilidade).
12. **Riscos e mitigação:** riscos técnicos priorizados com probabilidade (`low|medium|high`), impacto, mitigações (com múltiplos subitens quando aplicável) e plano de contingência.
13. **Anexos / Referências** *(opcional)*: bibliotecas, materiais e documentação oficial reais, sem inventar URLs.

---

## Diretrizes de Estilo

- **Não use travessões "—".** Prefira dois-pontos, vírgulas ou parênteses.
- **Denso e verificável:** evite narrativa de negócio e adjetivos vagos ("rápido", "escalável"); use números, invariantes e comportamentos testáveis.
- **Terminologia consistente:** escolha um termo por conceito e mantenha-o em todo o FDD.
- **Hipóteses explícitas:** rotule claramente qualquer valor ou decisão sugerida ainda não confirmada.

---

## Fase 3: Revisão Crítica (Checklist de Saída)

Antes de entregar ou salvar o FDD, verifique:

- [ ] Nenhum travessão "—" foi utilizado no texto gerado.
- [ ] Cabeçalho (`Versão`, `Data`, `Responsável`) e todas as seções obrigatórias estão presentes.
- [ ] Suposições, restrições e hipóteses estão explicitamente sinalizadas.
- [ ] `Incluído` e `Excluído` estão separados com clareza.
- [ ] Cada contrato público traz exemplos mínimos, semântica de campos/headers/status e limites esperados.
- [ ] Matriz de erros, estratégias de resiliência, política de fallback e invariantes estão consistentes entre si.
- [ ] Observabilidade cobre métricas, logs, tracing/amostragem, proteção de PII e alertas/dashboards mínimos.
- [ ] Critérios de aceite contêm metas objetivas e verificáveis.
- [ ] Riscos trazem probabilidade, impacto, mitigações claras e plano de contingência quando aplicável.

---

## Fase 4: Entrega, Persistência e Exportação JSON

1. Apresente o FDD final em português ao usuário para revisão.
2. Após confirmação (ou imediatamente se o caminho já foi informado), salve o Markdown em `docs/fdd-<slug>.md` (ex.: `docs/fdd-rate-limiter.md`) ou no destino escolhido.
3. **Oferta obrigatória de exportação JSON:** após gerar o FDD, pergunte ao usuário se ele deseja o documento exportado em JSON seguindo [templates/fdd-schema.json](templates/fdd-schema.json), com **chaves em inglês**, **conteúdo em português** e **sem campos vazios**. Se confirmado, gere o JSON (e salve em `docs/fdd-<slug>.json` se solicitado).

## Recursos Adicionais

- Modelo de saída do FDD (Markdown): [templates/fdd-template.md](templates/fdd-template.md)
- Estrutura de dados para armazenamento e exportação JSON: [templates/fdd-schema.json](templates/fdd-schema.json)
- Roteiro de entrevista passo a passo (sem insumos): [references/interview-guide.md](references/interview-guide.md)
- Exemplo completo de referência (Rate Limiter): [references/fdd-example-rate-limiter.md](references/fdd-example-rate-limiter.md)
