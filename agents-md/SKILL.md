---
name: agents-md
description: >
   Generates or refactors a project's AGENTS.md initialization file following best practices for AI coding agents, including environment setup, exact commands, testing rules, Git policies, and progressive disclosure. Trigger only when explicitly invoked by the user via command (/agents-md). 
   Don't use for general README.md documentation or creating other skills. 
disable-slash: false
disable-model-invocation: true
metadata:
    version: 1.0
---

# AGENTS.md Generation AGENTS instructions

Esta skill orienta a criação ou refatoração intencional de um arquivo `AGENTS.md` para qualquer projeto, garantindo que agentes de IA tenham um mapa operacional enxuto, determinístico e livre de ruído desde o primeiro carregamento.

## Quando usar

* Apenas sob invocação explícita do usuário via comando (`/agents-md`).
* Para criar um `AGENTS.md` do zero em um repositório novo ou existente.
* Para auditar e refatorar um `AGENTS.md` (ou arquivo legado como `CLAUDE.md` / `cloud.md`) que cresceu demais ou induz erros.

## Árvore de Decisão

Antes de escrever qualquer linha, verifique o estado do repositório:

1. **Já existe um `AGENTS.md` (ou equivalente como `CLAUDE.md` / `cloud.md`)?**

  * **Sim** → Siga o fluxo **Modo Refatoração** (inicie pelo diagnóstico de conflitos).
  * **Não** → Siga o fluxo **Modo Criação** (inicie pela inspeção do repositório).
2. **O projeto é um monorepo com stacks distintas?**

  * **Sim** → Gere um `AGENTS.md` raiz com regras globais/compartilhadas e avalie `AGENTS.md` locais nos subdiretórios principais.
  * **Não** → Gere um único `AGENTS.md` na raiz do repositório.

## Fluxo de Execução

### Fase 1: Diagnóstico e Coleta de Fatos

#### No Modo Criação:

Inspecione apenas os arquivos estruturais necessários para extrair fatos reais (nunca invente comandos, portas ou flags):

* Manifestos de dependências e scripts (`package.json`, `pyproject.toml`, `Makefile`, `pom.xml`, etc.).
* Configuração de ambiente e containers (`Dockerfile`, `docker-compose.yml`, `.env.example`, pasta `env.scripts/` ou similar).
* `README.md` existente (para identificar setup inicial e convenções já documentadas).
* Configuração de CI/CD e linters (`.github/workflows/`, `.eslintrc`, `ruff.toml`, `tsconfig.json`, etc.).
* Pasta `.agents/skills/` ou `docs/` (para mapear conhecimento sob demanda).

#### No Modo Refatoração:

**Não pode nem resuma o arquivo diretamente.** Execute primeiro um diagnóstico:

1. Localize contradições explícitas e implícitas (uma regra invalidando outra).
2. Identifique instruções duplicadas ou conflitantes com `.agents/skills/` existentes.
3. Separe o que é **núcleo operacional sempre carregado** do que é **conhecimento sob demanda** (que deve ser externalizado para `docs/` ou Skills).

### Fase 2: Critérios de Seleção e Poda

Aplique este filtro rigoroso a cada bloco antes de incluí-lo no `AGENTS.md`:

#### O que DEVE entrar (Core Operacional)

1. **Contexto em 1 linha**: O que é o projeto, stack principal e problema que resolve.
2. **Comandos exatos e não interativos**:  
  * Setup/inicialização (`back-end`, `front-end`, ambos), verificação de `status`, parada/reset/limpeza de volumes e `migrations`.
  * Build, typecheck, lint e formatação com parâmetros completos.
  * Testes (suíte completa, unitários, integração, teste por nome). Inclua flags não interativas (ex.: `--watchAll=false`, `--reporter=list`) e regras de container (ex.: executar no container omitindo `-it` do Docker).
3. **Diretórios-chave**: Apenas pontos de entrada essenciais para evitar varredura desnecessária.
4. **Regras de Código (Always-On) concretas**: Convenções verificáveis (ex.: `TypeScript strict mode`, proibição de `any`, padrão de tratamento de erros).
5. **Testabilidade e Escopo**: Marcadores de teste (`unit`, `integration`), helpers/fixtures reutilizáveis, quando rodar testes locais vs. suíte completa, o que priorizar e o que não testar.
6. **Git Policy e Restrições**: Proibições nominais (nunca `force push` na `main`/`master`, nunca `--no-verify`, nunca commitar `.env`/segredos), padrão de commits e abertura de PR.
7. **Gotchas e Notas Estáveis**: Armadilhas recorrentes do projeto e problemas conhecidos de ambiente.
8. **Referências Sob Demanda (Progressive Disclosure)**: Links ou caminhos relativos em crases para `docs/` e `.agents/skills/` com o **gatilho** (quando o agente deve ler). **Nunca use a sintaxe `@arquivo`** (é proprietária e não funciona na especificação aberta do `AGENTS.md`).

#### O que NÃO deve entrar (Excluir ou Externalizar)

* Inventário completo de arquivos, classes ou funções que o agente consegue deduzir navegando no repositório (exceção: "arquivos marcantes" com armadilhas críticas).
* Instruções vagas ou genéricas ("use boas práticas", "escreva código limpo e seguro").
* Informações voláteis que mudam com frequência e envelhecem rápido.
* Documentação extensa de APIs ou guias longos (mova para `docs/`).

## Casos de Borda (Edge Cases)

* **Projeto sem testes ou scripts configurados**: Não invente comandos. Registre explicitamente *"Testes automatizados ainda não configurados"* e sugira ao usuário a criação de scripts mínimos de validação.
* **Regras em conflito no Modo Refatoração**: Pare e liste os conflitos encontrados para o usuário decidir qual regra prevalece antes de sobrescrever o arquivo.
* **Instrução crítica que ainda gera erro mesmo em Skill**: Mantenha-a temporariamente no `AGENTS.md` até que o comportamento esteja estabilizado.

### Fase 4: Revisão Crítica (Checklist de Saída)

Antes de entregar o `AGENTS.md` ao usuário, valide:

* [ ] **Sem comandos inventados**: Todos os comandos existem nos scripts/manifests do projeto?
* [ ] **Sem modo interativo**: Flags de watch ou prompts interativos foram desativadas?
* [ ] **Sem sintaxe `@arquivo`**: Todas as referências externas usam caminhos relativos em crases ou links Markdown?
* [ ] **Sem regras vagas**: Toda regra altera uma decisão concreta do agente?
* [ ] **Concisão equilibrada**: O arquivo está curto e denso, sem perder informações que evitam erros recorrentes?
* [ ] **Ciclo de ambiente completo**: O agente consegue iniciar, checar status, testar e resetar o ambiente só com este arquivo?

## Casos de Borda (Edge Cases)

* **Projeto sem testes ou scripts configurados**: Não invente comandos. Registre explicitamente *"Testes automatizados ainda não configurados"* e sugira ao usuário a criação de scripts mínimos de validação.
* **Regras em conflito no Modo Refatoração**: Pare e liste os conflitos encontrados para o usuário decidir qual regra prevalece antes de sobrescrever o arquivo.
* **Instrução crítica que ainda gera erro mesmo em Skill**: Mantenha-a temporariamente no `AGENTS.md` até que o comportamento esteja estabilizado.
* Regras já cobertas por Skills específicas (evite duplicação para não gerar conflito).

### Fase 3: Estrutura de Saída (`AGENTS.md`)

Gere o arquivo seguindo esta estrutura enxuta e acionável (adapte as seções à realidade do projeto, sem criar blocos vazios): [AGENTS.md](references/AGENTS.md).

## Casos de Borda (Edge Cases)

* **Projeto sem testes ou scripts configurados**: Não invente comandos. Registre explicitamente *"Testes automatizados ainda não configurados"* e sugira ao usuário a criação de scripts mínimos de validação.
* **Regras em conflito no Modo Refatoração**: Pare e liste os conflitos encontrados para o usuário decidir qual regra prevalece antes de sobrescrever o arquivo.
* **Instrução crítica que ainda gera erro mesmo em Skill**: Mantenha-a temporariamente no `AGENTS.md` até que o comportamento esteja estabilizado.ces/AGENTS.md)

### Fase 4: Revisão Crítica (Checklist de Saída)

Antes de entregar o `AGENTS.md` ao usuário, valide:

* [ ] **Sem comandos inventados**: Todos os comandos existem nos scripts/manifests do projeto?
* [ ] **Sem modo interativo**: Flags de watch ou prompts interativos foram desativadas?
* [ ] **Sem sintaxe `@arquivo`**: Todas as referências externas usam caminhos relativos em crases ou links Markdown?
* [ ] **Sem regras vagas**: Toda regra altera uma decisão concreta do agente?
* [ ] **Concisão equilibrada**: O arquivo está curto e denso, sem perder informações que evitam erros recorrentes?
* [ ] **Ciclo de ambiente completo**: O agente consegue iniciar, checar status, testar e resetar o ambiente só com este arquivo?

## Casos de Borda (Edge Cases)

* **Projeto sem testes ou scripts configurados**: Não invente comandos. Registre explicitamente *"Testes automatizados ainda não configurados"* e sugira ao usuário a criação de scripts mínimos de validação.
* **Regras em conflito no Modo Refatoração**: Pare e liste os conflitos encontrados para o usuário decidir qual regra prevalece antes de sobrescrever o arquivo.
* **Instrução crítica que ainda gera erro mesmo em Skill**: Mantenha-a temporariamente no `AGENTS.md` até que o comportamento esteja estabilizado.

### Fase 4: Revisão Crítica (Checklist de Saída)

Antes de entregar o `AGENTS.md` ao usuário, valide:

* [ ] **Sem comandos inventados**: Todos os comandos existem nos scripts/manifests do projeto?
* [ ] **Sem modo interativo**: Flags de watch ou prompts interativos foram desativadas?
* [ ] **Sem sintaxe `@arquivo`**: Todas as referências externas usam caminhos relativos em crases ou links Markdown?
* [ ] **Sem regras vagas**: Toda regra altera uma decisão concreta do agente?
* [ ] **Concisão equilibrada**: O arquivo está curto e denso, sem perder informações que evitam erros recorrentes?
* [ ] **Ciclo de ambiente completo**: O agente consegue iniciar, checar status, testar e resetar o ambiente só com este arquivo?

## Casos de Borda (Edge Cases)

* **Projeto sem testes ou scripts configurados**: Não invente comandos. Registre explicitamente *"Testes automatizados ainda não configurados"* e sugira ao usuário a criação de scripts mínimos de validação.
* **Regras em conflito no Modo Refatoração**: Pare e liste os conflitos encontrados para o usuário decidir qual regra prevalece antes de sobrescrever o arquivo.
* **Instrução crítica que ainda gera erro mesmo em Skill**: Mantenha-a temporariamente no `AGENTS.md` até que o comportamento esteja estabilizado.
