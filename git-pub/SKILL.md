---
name: git-pub
description: A command line tool to publish git repositories to GitHub.
disable-model-invocation: true
version: 1.0.0
---

# Publicação de PRs no GitHub

Essa SKILL, conduz a publicação de PRs (Pull Requests) no GitHub, permitindo que você envie alterações de código para revisão e integração em um repositório remoto.

## Passos para Publicação de PRs

1. **Staging das Alterações**: Certifique-se de que todas as alterações desejadas foram adicionadas ao seu repositório local e estão prontas para serem enviadas -> Use `git add <arquivos>` para adicionar arquivos específicos ou `git add .` para adicionar todas as alterações.
2. **Commit das Alterações**: Faça o commit das alterações com uma mensagem descritiva -> Use `git commit -m "[Informações relevantes das alterações que estão seno confirmadas]"` para criar um commit.
3. Apresente a mensagem de commit para revisão e integração no repositório remoto, permitindo que o usuário consiga alterar a mensagem de commit antes de enviar para o repositório remoto.
4. **Envio para o Repositório Remoto**: Envie as alterações para o repositório remoto no GitHub -> Use `git push origin <nome-da-branch>` para enviar as alterações para a branch específica, caso a branch não exista, será criada automaticamente -> `--set-upstream origin <nome-da-branch>` para definir a branch remota como upstream.
5. **Criação do Pull Request**: Após o envio das alterações, você pode criar um Pull Request no GitHub para revisão e integração -> Use a ferramenta de linha de comando `gh pr create` para criar o PR.
    * Monte a mensagem do PR com base na mensagem de commit, mas permita que o usuário edite a mensagem antes de enviar.
    * Caso o *GitHub CLI* não esteja instalado, forneça instruções para instalação e configuração.
    * Forneça instruções para autenticação no GitHub, caso necessário, usando `gh auth login`.

### Passos adicionais para publicação e criação de um novo repositório no GitHub com o mesmo nome do repositório local, caso ele não exista no GitHub:

1. **Verificação da Existência do Repositório**: Antes de criar um novo repositório no GitHub, verifique se o repositório com o mesmo nome já existe no GitHub.
2. **Criação do Repositório no GitHub**: Caso o repositório não exista, utilize o comando `gh repo create <nome-do-repositorio>` para criar um novo repositório no GitHub com o mesmo nome do repositório local.
3. **Configuração do Repositório Remoto**: Após a criação do repositório, configure o repositório remoto no seu repositório local usando `git remote add origin <url-do-repositorio>`.
4. **Envio das Alterações para o Repositório Remoto**: Após configurar o repositório remoto, envie as alterações para o repositório remoto no GitHub usando `git push -u origin <nome-da-branch>` para enviar as alterações e definir a branch remota como upstream.


## Checklist de Pré-Publicação

- [ ] Certifique-se de que todas as alterações foram adicionadas ao staging.
- [ ] Faça o commit das alterações com uma mensagem clara e descritiva.
- [ ] Revise a mensagem de commit antes de enviar para o repositório remoto.
- [ ] Verifique se você tem permissões para criar Pull Requests no repositório remoto.
- [ ] Confirme se o *GitHub CLI* está instalado e configurado corretamente.
- [ ] Autentique-se no GitHub usando `gh auth login`, se necessário.
