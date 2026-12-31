### FDD: [nome da feature]

Versão: [versão, ex.: 1.0.0]
Data: [YYYY-MM-DD]
Responsável: [responsável técnico]

---

### 1. Contexto e motivação técnica

[Explicar o problema técnico real, o encaixe no HLD e nos sistemas existentes, os atores envolvidos e os limites do escopo.]

**Suposições e restrições**

- Suposição: [premissa ou hipótese explícita]
- Restrição: [restrição técnica, regulatória ou operacional]

---

### 2. Objetivos técnicos

- [Objetivo 1 com medida ou invariante verificável]
- [Objetivo 2 com medida ou invariante verificável]
- [Objetivo 3 com medida ou invariante verificável]

---

### 3. Escopo e exclusões

**Incluído**

- [Item incluído 1]
- [Item incluído 2]

**Excluído**

- [Item explicitamente excluído 1]
- [Item explicitamente excluído 2]

---

### 4. Fluxos detalhados e diagramas

**Fluxo principal**

- [Passo 1: entrada e validações]
- [Passo 2: consulta de cache/persistência ou regra central]
- [Passo 3: chamada externa e retorno]

**Fluxos alternativos e exceções**

- [Variação 1: ex.: cache miss, retry, modo local]
- [Variação 2: ex.: timeout de dependência e acionamento de fallback]

**Diagramas** (opcional)

- [Diagrama Mermaid de sequência, fluxo ou estados; ou registrar "Sem diagramas nesta versão."]

---

### 5. Contratos públicos (assinaturas, endpoints, headers, exemplos)

**[Contrato 1]**

- Tipo: `[function|method|http_endpoint|queue|stream|sdk]`
- Assinatura/Rota: `[ex.: POST /v1/recurso/check ou Check(ctx, key) (Decision, error)]`
- Método: `[GET|POST|... ou N/A para SDK]`
- Limites: taxa `[ex.: X req/s]`, payload `[ex.: <= 64 KB]`, timeout `[ex.: <= 100 ms]`
- Versionamento: `[ex.: /v1 ou SemVer major]`
- Semântica de status/headers:
  - `[status/header 1]`: [significado exato]
  - `[status/header 2]`: [significado exato]

**Exemplo de requisição / uso**

```json
{}
```

**Exemplo de resposta**

```json
{}
```

---

### 6. Configuração e opções (incluir quando aplicável)

**Linguagem, runtime e dependências de estado**

- [Linguagem/versão mínima, SO/arquitetura alvo]
- [Storage ou dependência principal e modo local/in-memory, se houver]

**Ambiente de desenvolvimento**

- [Docker, Docker Compose, healthchecks e variáveis de ambiente para alternância de modo]

**Segurança e rede**

- [TLS/mTLS, credenciais via variáveis de ambiente, pool de conexões e timeouts curtos]

**Estrutura de opções e defaults**

```text
[Struct, schema ou tabela de parâmetros configuráveis e valores default]
```

**Validações na inicialização**

- [Checagens fail-fast obrigatórias, coerência entre parâmetros e limites mínimos/máximos]

---

### 7. Erros, exceções e fallback

**Concorrência e atomicidade** (incluir quando houver estado compartilhado ou alta concorrência)

- Por que é crítico: [riscos de race condition, contagem dupla ou violação de invariante]
- Mecanismos por modo/backend: [ex.: script Lua/EVALSHA no primário vs. lock por chave e relógio monotônico em memória]
- Performance e mitigações: [latência esperada sob contenção, sharding lógico, TTL]

**Matriz de erros previstos e tratamentos**

| Situação | Tratamento (alto nível) | Observações |
| --- | --- | --- |
| Timeout em dependência | [Retorna erro ou aplica fallback conforme política] | [Timeout efetivo <= X ms] |
| Pool esgotado / conexão recusada | [Log `ERROR`; aplica fallback conforme política] | [Sinalizar métrica de erro] |
| Entrada vazia ou malformada | [Rejeição imediata + log `WARN`; sem efeito colateral] | [Sem consumo de quota/recurso] |
| Failover / indisponibilidade parcial | [Reconexão/retry limitado e reexecução ou fallback] | [Evitar busy waiting] |
| Falha em telemetria/log | [Ignorar erro de observabilidade; preservar operação principal] | [Não degradar caminho crítico] |

**Estratégias de resiliência**

- `[timeouts, retries, backoff, circuit breaker]` (detalhar parâmetros efetivos)

**Política de fallback**

- Comportamento sob falha: [`fail-open` vs. `fail-closed`, efeito em estado/quota, log `WARN` e métrica dedicada]
- Recuperação: [retorno automático ao modo normal após restabelecimento]
- Quando usar: [cenários críticos de disponibilidade]
- Quando não usar: [cenários sensíveis a abuso, fraude ou integridade estrita]
- Tempo máximo de espera por backend: `[ex.: <= 100 ms]`

**Invariantes críticos**

- [Invariante 1: ex.: nenhum cliente excede o limite configurado]
- [Invariante 2: ex.: valores de saldo/remaining nunca ficam negativos]

---

### 8. Observabilidade

**Métricas**

- `[prefixo_decisoes_total{...}]` (contador)
- `[prefixo_latencia_ms]` (histograma)
- `[prefixo_erros_backend_total]` (contador)
- `[prefixo_fallback_total]` (contador)

**Logs estruturados**

- Formato e destino: [ex.: JSON em `stdout`]
- Campos essenciais: `timestamp`, `level`, `operation`, `status`, `latency_ms`, `key_hash`, `trace_id`, `span_id`
- Níveis e controle de ruído: `INFO` (normal), `WARN` (fallback/entrada inválida), `ERROR` (falha de backend/interno); supressão opcional em tempestades de erro

**Tracing**

- Spans principais e atributos: [ex.: span principal + sub-span de I/O externo]
- Amostragem e cardinalidade: [ex.: amostragem controlada, evitar labels de alta cardinalidade]

**Proteção de dados sensíveis (PII)**

- [Não logar chaves, tokens ou IDs em claro; aplicar hash com salt ou mascaramento, TTL de retenção e TLS/mTLS]

**Dashboards e alertas mínimos**

- [Painel: taxa de decisões/requisições, latência p95/p99, taxa de erro e fallback]
- [Alerta: p99 acima da meta, pico de fallback ou erro de backend acima do limiar]

---

### 9. Dependências e compatibilidade

| Componente | Versão mínima | Observações |
| --- | --- | --- |
| [Componente 1] | [vX.Y] | [Notas relevantes] |
| [Componente 2] | [vX.Y] | [Notas relevantes] |

**Garantias de compatibilidade**

- [Paridade esperada entre modos/storages e diferenças inerentes documentadas]
- [Política de versionamento semântico: mudanças breaking apenas em versões major]

---

### 10. Critérios de aceite técnicos

**Funcional e contratos**

- [Determinismo, conformidade de contrato/headers/status e paridade entre modos]

**Testes automatizados**

- [Cobertura mínima no core >= X%, testes de contrato, testes de concorrência com race detector, property-based tests e fuzzing quando aplicável]

**Performance e carga**

- [Latência p95 < X ms, p99 < Y ms, throughput >= N ops/min/instância, soak test >= H h sem vazamento de memória]

**Resiliência e observabilidade**

- [Fallback e fault-injection validados, timeout efetivo <= T ms, métricas/logs/traces emitidos sem exposição de PII]

---

### 11. Riscos e mitigação

| Risco | Probabilidade | Impacto | Mitigação | Plano de contingência |
| --- | --- | --- | --- | --- |
| [Risco 1: dependência indisponível] | `medium` | [Impacto operacional] | [1) Mitigação A; 2) Mitigação B] | [Ação imediata de contingência] |
| [Risco 2: hot keys / contenção] | `medium` | [Latência alta] | [1) Sharding lógico; 2) Limite de pool/timeout] | [Isolamento ou throttle emergencial] |
| [Risco 3: exposição de PII] | `low` | [Vazamento de dados] | [1) Hash com salt; 2) TLS/mTLS e revisão de logs] | [Rotação de salt e expurgo de logs] |

---

### Anexos / Referências (opcional)

- [Categoria]: [Nome e URL real verificada]
