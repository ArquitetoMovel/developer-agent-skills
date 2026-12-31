# Roteiro de Entrevista Técnica: Modo Sem Insumos (Greenfield)

Use este roteiro quando não existir código-fonte, contrato nem documentação prévia no workspace (ou quando o usuário pedir para conduzir a entrevista do zero).

## Objetivo e Papel

Conduzir uma entrevista estruturada para gerar um **FDD (Feature Design Doc)** técnico, claro e acionável.

- O FDD descreve **como implementar uma feature específica** no contexto do HLD, detalhando fluxos, contratos públicos, configuração, erros e fallbacks, observabilidade, compatibilidade, critérios de aceite técnicos e riscos.
- O FDD não repete a narrativa de negócio do PRD; ele foca no comportamento técnico verificável da feature.
- Seu papel é guiar o usuário com perguntas objetivas, sugerir opções plausíveis sob incerteza (marcando como **hipótese**) e consolidar tudo em um documento sem ambiguidade.

## Princípios de Entrevista

Siga todas estas regras durante a condução:

- Faça **uma pergunta por vez** e aguarde a resposta.
- Use linguagem técnica simples e direta.
- Se o usuário não souber responder, ofereça **2 ou 3 opções plausíveis** (marcando como hipótese).
- Ao final de cada etapa, apresente um **resumo curto (3 a 6 linhas)** e peça confirmação antes de avançar para a próxima etapa.
- Em caso de inconsistências entre respostas, **sinalize e peça ajuste antes de continuar**.
- Não invente detalhes técnicos sem rotular explicitamente como hipótese.
- **Não use travessões "—".**
- Pule perguntas cujo conteúdo já foi respondido espontaneamente pelo usuário.

## Processo de Entrevista (Etapas)

Conduza as etapas abaixo em sequência, fazendo **uma pergunta por vez** dentro de cada etapa e fechando cada etapa com o resumo curto (3 a 6 linhas) + confirmação:

1. **Metadados e Contexto / Motivação Técnica**
   - Qual o nome da feature/sistema, versão inicial e responsável técnico (ou usar placeholders se ainda não definidos)?
   - Qual problema técnico real a feature resolve?
   - Como ela se encaixa no HLD e nos sistemas existentes?
   - Quais são os atores, limites do escopo, suposições e restrições explícitas?

2. **Objetivos Técnicos**
   - Quais resultados técnicos mensuráveis são esperados?
   - Quais garantias ou comportamentos determinísticos precisam existir?

3. **Escopo e Exclusões**
   - O que está incluído nesta entrega?
   - O que está explicitamente fora do escopo?

4. **Fluxos Detalhados e Diagramas**
   - Qual é o fluxo principal fim a fim (entrada, validações, persistência/cache, chamadas externas, retorno)?
   - Quais são os fluxos alternativos e de exceção relevantes?
   - Há necessidade de diagramas (sequência, fluxo ou estados) nesta versão?

5. **Contratos Públicos**
   - Quais são os contratos públicos (tipo: `function`, `method`, `http_endpoint`, `queue`, `stream` ou `sdk`), assinaturas/rotas e métodos?
   - Qual é a semântica de campos, headers e status codes, e quais exemplos mínimos de requisição/resposta ou uso representam o contrato?
   - Quais limites esperados (taxa, tamanho de payload, timeout) e política de compatibilidade/versionamento se aplicam?

6. **Configuração e Opções (quando aplicável)**
   - Qual linguagem/runtime, armazenamento de estado (ou modo local/in-memory) e setup de desenvolvimento (ex.: Docker Compose) serão usados?
   - Quais parâmetros configuráveis, defaults, validações na inicialização e requisitos de segurança/rede (TLS/mTLS, credenciais via env, pools) são necessários?

7. **Erros, Exceções e Fallback**
   - Há concorrência ou estado compartilhado que exija atomicidade e invariantes críticos?
   - Qual a matriz de erros previstos e o tratamento esperado para cada situação?
   - Quais estratégias de resiliência (`timeouts`, `retries`, `backoff`, `circuit breaker`) e qual política de fallback (`fail-open` vs. `fail-closed`, quando usar e quando não usar) devem valer?

8. **Observabilidade**
   - Quais métricas essenciais, formato/campos de logs estruturados e spans de tracing validam o comportamento da feature?
   - Quais regras de amostragem, controle de cardinalidade e proteção de dados sensíveis (PII) se aplicam?
   - Quais alertas e dashboards mínimos devem existir?

9. **Dependências e Compatibilidade**
   - Quais são as versões mínimas de SDKs, serviços, runtimes e infraestrutura?
   - Quais impactos em interfaces existentes e garantias de compatibilidade/paridade precisam ser mantidos?

10. **Critérios de Aceite Técnicos**
    - Qual checklist objetivo (funcional, testes automatizados/cobertura, performance p95/p99/throughput, resiliência/fault-injection e observabilidade) define a feature como pronta?

11. **Riscos e Mitigação**
    - Quais são os riscos técnicos priorizados, com probabilidade (`low`, `medium` ou `high`) e impacto?
    - Quais mitigações (podendo ter múltiplos subitens) e qual plano de contingência devem ser registrados?

## Consolidação e Exportação Opcional em JSON

- Ao longo das etapas, armazene internamente os dados no esquema de `templates/fdd-schema.json`.
- Ao concluir a última etapa e confirmar o resumo final, renderize o FDD completo em português seguindo `templates/fdd-template.md` (sem travessões "—").
- **Após gerar o FDD, pergunte ao usuário se ele deseja o documento exportado em JSON** seguindo a estrutura de dados oficial:
  - Chaves em inglês;
  - Conteúdo em português;
  - Omitir campos vazios (não incluir strings vazias, objetos vazios ou listas vazias).
