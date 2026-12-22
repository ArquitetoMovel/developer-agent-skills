# Developer Agent Skills

[English](README.md) · **Português (Brasil)**

Três fluxos de trabalho reutilizáveis para agentes de programação com IA.
Use as skills para escrever instruções sobre o repositório, abrir um pull
request no GitHub ou avaliar uma aplicação Python que usa um modelo de linguagem.

| Skill | Quando usar | Resultado |
| --- | --- | --- |
| [`agents-md`](agents-md/SKILL.md) | O agente precisa de instruções confiáveis para configurar o ambiente, executar testes e usar o Git | Um `AGENTS.md` adaptado ao projeto ou um diagnóstico de regras conflitantes |
| [`git-pub`](git-pub/SKILL.md) | As alterações locais estão prontas para revisão | Um commit, uma branch enviada ao repositório remoto e, se desejar, um pull request no GitHub |
| [`python-langfuse-eval`](python-langfuse-eval/SKILL.md) | Você quer medir a qualidade das respostas ou comparar duas variantes de um pipeline | Casos de teste versionados, avaliadores, experimentos no Langfuse e relatórios locais |

Cada diretório contém um arquivo `SKILL.md` com a descrição em inglês e as
instruções em português do Brasil. O agente segue essas instruções no seu
projeto. Este repositório reúne apenas arquivos Markdown, sem aplicações para
compilar ou scripts de avaliação para executar.

## Início rápido

Na raiz do **projeto em que você quer usar as skills**, use a
[CLI skills](https://github.com/vercel-labs/skills#quick-start) com Node.js
e `npx` para consultar as opções disponíveis e instalar uma skill.

```sh
npx skills add ArquitetoMovel/developer-agent-skills --list
npx skills add ArquitetoMovel/developer-agent-skills --skill agents-md
npx skills list
```

Substitua `agents-md` por outro nome da tabela ou omita `--skill agents-md`
para escolher de forma interativa. Acrescente `-g` para disponibilizar a
skill em todos os projetos do seu usuário.

Abra o projeto no seu agente e selecione a skill explicitamente. No Codex,
por exemplo, experimente começar com este pedido no chat para analisar o
repositório sem alterar arquivos.

```text
$agents-md Examine o repositório e liste os comandos de configuração e teste
que conseguir verificar. Mostre as instruções conflitantes antes de editar
qualquer arquivo.
```

Os exemplos usam a sintaxe `$skill-name` do Codex. Em clientes que usam
comandos com barra, digite o comando correspondente, como `/agents-md`.

### Instalação manual no Codex

Se você já clonou este repositório, copie o **diretório completo da skill**
para que o agente tenha acesso aos modelos de arquivo e aos exemplos.
Execute os comandos abaixo na raiz do projeto de destino e ajuste o caminho
em `source_dir` de acordo com o local da sua cópia.

```sh
source_dir="$HOME/Developer/developer-agent-skills"
mkdir -p .agents/skills
cp -R "$source_dir/python-langfuse-eval" .agents/skills/
```

Para usar a skill em vários projetos, escolha `$HOME/.agents/skills/` como
destino. Cópias manuais não recebem atualizações automáticas. Revise as
alterações locais antes de copiar uma nova versão. Se a skill não aparecer
no seletor, confira se o caminho termina em `.agents/skills/<skill-name>/SKILL.md`
e reinicie o Codex. Consulte a [documentação do Codex](https://developers.openai.com/codex/skills/#where-codex-loads-local-skills)
para conhecer os diretórios aceitos.

## Fluxos de trabalho

### Criar ou revisar um AGENTS.md

Invoque `agents-md` explicitamente para criar um guia curto que oriente os
próximos agentes a trabalhar no repositório. A skill orienta o agente a
examinar os manifestos de dependências, os scripts, a configuração de
integração contínua (CI) e a documentação existente.

```text
$agents-md Refatore o AGENTS.md da raiz. Confira se os comandos correspondem
aos usados na CI, aponte conflitos com o CLAUDE.md e mova explicações longas
para guias separados. Inclua links para esses guias no AGENTS.md.
```

Ao criar o arquivo, o agente adapta o [modelo de AGENTS.md](agents-md/references/AGENTS.md)
para documentar a configuração do ambiente, os comandos de build e teste,
os principais diretórios, as convenções de código, as regras de Git e os
problemas conhecidos. Se o projeto não tiver testes, o agente registra essa
lacuna.

Se o arquivo já existir, o agente identifica instruções repetidas ou
contraditórias e pede que você resolva os conflitos antes de sobrescrever
o conteúdo. Em um monorepo, também avalia se os diretórios que usam
tecnologias diferentes precisam de instruções próprias.

### Abrir um pull request no GitHub

Use `git-pub` em um repositório Git local. Para criar repositórios e abrir
pull requests, você precisa da CLI do GitHub (`gh`), de uma conta autenticada
(`gh auth login`) e de permissão para publicar no destino.

```text
$git-pub Envie para origin apenas as alterações da branch atual em
src/parser.py e tests/test_parser.py. Mostre a mensagem de commit antes
do push e o título e a descrição do PR antes de abri-lo com destino à main.
```

O agente prepara as alterações, cria o commit e oferece a oportunidade de
revisar a mensagem antes do push. Em seguida, pode abrir o PR com
`gh pr create`. Se o projeto ainda não tiver um repositório no GitHub, o
agente pode verificar se o nome está disponível, criar o repositório,
configurar o remoto `origin` e enviar a primeira branch. Ao solicitar um
novo repositório, informe a conta ou organização proprietária e a visibilidade
desejada.

**Para ver apenas uma prévia**, peça a lista de arquivos e os rascunhos das
mensagens. Instrua o agente a parar antes de executar `git add`, criar o
commit ou publicar qualquer alteração.

### Avaliar uma aplicação Python com Langfuse

Use `python-langfuse-eval` em um projeto Python no qual seja possível chamar
um modelo, agente ou pipeline. Comece definindo os casos de teste localmente
para revisá-los antes de gastar com chamadas ao modelo ou enviar dados a
outro serviço.

```text
$python-langfuse-eval Analise nosso assistente de suporte e crie um pequeno
conjunto de dados em JSONL com base nos arquivos de docs/. Inclua perguntas
que o assistente deve responder, pedidos que deve recusar e casos em que
deve pedir esclarecimentos. Execute a validação offline e pare antes de
chamar um modelo ou gravar dados no Langfuse.
```

A skill orienta o agente a executar sete etapas no projeto de destino.

1. Identificar as entradas e saídas do componente avaliado, a variante de referência e os campos permitidos nos relatórios e na telemetria.
2. Criar ou ampliar um conjunto de dados versionado em JSONL e validá-lo offline com Pydantic e pytest.
3. Sincronizar os casos aprovados com um conjunto de dados versionado no Langfuse, usando identificadores estáveis para evitar duplicações.
4. Verificar critérios objetivos em Python e definir uma rubrica versionada para o modelo que atuará como juiz dos critérios semânticos.
5. Calibrar o juiz com uma boa resposta e exemplos que apresentem um erro específico por vez.
6. Revisar um teste inicial com três casos antes de executar o experimento completo e registrar as métricas agregadas.
7. Salvar relatórios JSON com data e hora e comparar qualidade, latência, consumo de tokens e custo estimado.

Para execuções remotas, configure `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`
e `LANGFUSE_HOST` no ambiente de destino, além das credenciais exigidas pelo
provedor do modelo. Mantenha os segredos fora do Git. O fluxo prevê sua
aprovação antes de consumir tokens ou gravar dados no Langfuse. Defina quais
campos podem sair do projeto e mantenha os dados pessoais e os trechos
brutos recuperados pelo sistema fora da telemetria.

O [guia de referência em Python](python-langfuse-eval/reference.md) apresenta
padrões de implementação. Os [exemplos práticos](python-langfuse-eval/examples.md)
incluem casos em JSONL, testes de calibração, uma rubrica e uma comparação de
resultados. Ajuste os nomes dos campos antes de combinar os materiais. Por
exemplo, o campo `question` dos exemplos corresponde a `input_text` no esquema
de referência.

As opções `--validate-only`, `--calibrate`, `--limit 3` e
`--compare baseline candidate` pertencem aos scripts que o agente cria no seu
projeto. Para comparar duas execuções, use o mesmo conjunto de dados e a
mesma quantidade de casos aplicáveis a cada métrica. Se usar um modelo como
juiz, mantenha também a mesma versão da rubrica.

## Como adicionar ou atualizar uma skill

1. Crie um diretório na raiz do repositório para cada fluxo de trabalho e inclua nele um arquivo `SKILL.md`.
2. No cabeçalho YAML, defina `name` com o mesmo nome do diretório e use `description` para explicar quando usar a skill.
3. Mantenha os modelos de arquivo e os exemplos detalhados no diretório da skill. Use links relativos para que continuem funcionando após a instalação.
4. Na raiz deste repositório, execute `npx skills add . --list` para verificar se a CLI encontra a skill. Depois, experimente a skill em um projeto temporário e confira os resultados e os pedidos de aprovação.

O repositório ainda não tem uma suíte de testes automatizados. A listagem
confirma que a CLI encontra a skill. A execução em um projeto temporário
permite verificar como o agente segue as instruções.
