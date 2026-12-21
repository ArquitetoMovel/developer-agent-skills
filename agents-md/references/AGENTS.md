# AGENTS.md

## Visão Geral
- **Projeto:** [Nome] — [descrição objetiva em 1 linha].
- **Stack:** [linguagens, frameworks e bancos principais].
- **Arquitetura:** [ex.: Clean Architecture / Monorepo com `backend/` e `frontend/`].

## Comandos Essenciais
- **Status do ambiente:** `[comando]`
- **Subir ambiente (primeira execução / com migrations):** `[comando]`
- **Subir apenas back-end / front-end:** `[comando]`
- **Parar / resetar e limpar:** `[comando]`
- **Testes (unitários / integração / completo / por nome):** `[comandos exatos sem modo watch/interativo]`
- **Lint / Formatação / Typecheck / Build:** `[comandos exatos]`

> **Regra de execução:** [ex.: Sempre rode comandos dentro do container omitindo `-it`.]

## Diretórios-Chave
- `src/` — [papel principal]
- `tests/` — [espelho ou organização dos testes + helpers/fixtures principais]
- `docs/` — [ADRs e guias técnicos]
- `.agents/skills/` — [workflows reutilizáveis sob demanda]

## Regras de Código e Estilo (Always-On)
- [Regra concreta e verificável 1]
- [Regra concreta e verificável 2]

## Testes e Validação
- **Escopo:** Durante a tarefa, rode apenas testes relacionados aos arquivos alterados; antes de PR ou em mudanças amplas, rode a suíte completa.
- **Prioridade:** [fluxos críticos do negócio, autenticação, permissões, edge cases].
- **Não testar:** [validações de biblioteca externa, CRUD trivial já coberto em integração].

## Git Policy e Segurança
- **Proibido:** `git push --force` na `main`/`master`, `git reset --hard` sem confirmação, `--no-verify` em hooks, commit de segredos ou `.env`.
- **Commits e PRs:** [padrão esperado, ex.: Conventional Commits].

## Fluxo de Trabalho e Gotchas
1. Leia os arquivos relacionados e confirme o impacto em testes antes de editar.
2. Faça mudanças mínimas e focadas no escopo solicitado.
3. Após editar, execute lint e testes relevantes antes de concluir.
- **Gotchas conhecidos:** [armadilhas reais do projeto ou ambiente].

## Documentação Sob Demanda (Progressive Disclosure)
Leia apenas quando a tarefa exigir:
- `docs/architecture.md` — [gatilho de quando ler]
- `docs/testing.md` — [gatilho de quando ler]
