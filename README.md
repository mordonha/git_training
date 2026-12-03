# Git & GitHub Training Lab: Engenharia de Versionamento, CI/CD e Notas de Estudos

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Commitizen friendly](https://img.shields.io/badge/commitizen-friendly-brightgreen.svg)](http://commitizen.github.io/cz-cli/)

Laboratório prático e repositório de estudos dedicado a controle de versão com **Git** (`git version 2.56.0.windows.3`), colaboração no **GitHub**, fundamentos de linha de comando (**Bash**, **PowerShell** e **CMD**), padronização de histórico e automação de releases.

A base conceitual acompanha a trilha do curso **TeoMeWhy — Introdução ao Git e GitHub** e **The Linux command line for beginners**, expandida para um ambiente de prática (_Training Lab_) com **Git Flow**, **Conventional Commits**, **Commitlint**, **Commitizen**, **Git Tag**, **Semantic Versioning (SemVer)**, **semantic-release** e **CI/CD com GitHub Actions**.

---

## Sumário

1. [Sobre o Training Lab](#sobre-o-training-lab)
2. [Estrutura do Repositório](#estrutura-do-repositório)
3. [Trilha de Estudos e Notas](#trilha-de-estudos-e-notas)
4. [Fluxo Prático: Padronização, Versionamento e CI/CD](#fluxo-prático-padronização-versionamento-e-cicd)
5. [Referências](#referências)
6. [Licença](#licença)

---

## Sobre o Training Lab

- **Do estudo à prática de engenharia:** Vai além de anotações passivas ao servir como espaço de experimentação para comandos de terminal e Git, _branches_, resolução de conflitos, _Pull Requests_, _forks_ e automação de entregas.
- **Base teórica estruturada:** As anotações ficam organizadas em `library/notas_de_estudo_git_e_github_teomewhy_2025.md` e `library/terminal_shell.md`, apoiadas por _cheatsheets_ dedicados em `library/git_cheatsheet.md` e `library/bash_cheatsheet.md`.
- **Higiene do repositório e automação:** Arquivos locais, dependências, checkpoints e artefatos gerados ficam fora do rastreamento via `.gitignore` (`*.pdf`, `*.js`, `.husky/`, `node_modules/`, `*.json`, `.ipynb_checkpoints/`), enquanto configurações de _workflow_ em CI/CD (como GitHub Actions) organizam a automação na `main`.

---

## Estrutura do Repositório

A organização abaixo reflete a estrutura do repositório (`COURSE_TMW_GIT_2025`) e os arquivos/pastas locais ignorados via `.gitignore`:

```text
COURSE_TMW_GIT_2025/
├── .github/                                           # Workflows e automações de CI/CD (ex.: GitHub Actions)
├── .husky/                                            # (Ignorado via .gitignore) Hooks locais do Git
├── .ipynb_checkpoints/                                # (Ignorado via .gitignore) Checkpoints locais de notebooks
├── library/
│   ├── .ipynb_checkpoints/                            # (Ignorado via .gitignore) Checkpoints em library/
│   ├── presentation/                                  # Materiais de apresentação (PDFs locais ignorados via .gitignore)
│   ├── bash_cheatsheet.md                             # Consulta rápida de comandos Bash
│   ├── git_cheatsheet.md                              # Consulta rápida de comandos Git
│   ├── git_work_flow_cheatsheet.jpeg                  # Visão gráfica do fluxo de trabalho no Git
│   ├── notas_de_estudo_git_e_github_teomewhy_2025.md  # Caderno de estudos de Git e GitHub
│   └── terminal_shell.md                              # Notas de terminal, shell, CLI e comparativos (CMD/PowerShell/Bash)
├── node_modules/                                      # (Ignorado via .gitignore) Dependências Node.js
├── .gitignore                                         # Regras de exclusão (*.pdf, *.js, .husky/, node_modules/, *.json, .ipynb_checkpoints/)
├── .releaserc.json                                    # (Ignorado via .gitignore) Configuração local do semantic-release
├── commitlint.config.js                               # (Ignorado via .gitignore) Configuração local do Commitlint
├── LICENSE                                            # Licença do repositório
├── package-lock.json                                  # (Ignorado via .gitignore) Lockfile de dependências
├── package.json                                       # (Ignorado via .gitignore) Manifesto de pacotes/scripts locais
└── README.md                                          # Visão geral do Training Lab e guia de uso
```

---

## Trilha de Estudos e Notas

> **Cheatsheets:** [Git Commands](library/git_cheatsheet.md) | [Bash Cheatsheet](library/bash_cheatsheet.md)
> **Notas de Terminal e Shell:** [Terminal e Shell](library/terminal_shell.md)

![git_work_flow_cheatsheet](library/git_work_flow_cheatsheet.jpeg)

### Terminal, Shell e Linha de Comando (`library/terminal_shell.md`)

Aprofunda os fundamentos operacionais do ambiente de linha de comando com foco em **Bash** (e paralelos com **PowerShell** e **CMD**):

1. **Overview:** distinção entre Terminal, Shell, CLI, SDKs e comparativo entre CMD, PowerShell e Bash.
2. **Opening a Terminal:** navegação em diretórios (`pwd`, `cd`, `ls`, `whoami`).
3. **Creating folders and files:** criação de pastas (`mkdir`, `mkdir -p`), leitura/escrita (`cat`, `echo`, `>`, `>>`) e atalhos.
4. **Moving and manipulating files:** movimentação, cópia e remoção (`mv`, `cp`, `rm`, `rmdir`, _wildcards_).
5. **A bit of plumbing:** contagem (`wc`), redirecionamento, _pipes_ (`|`) e consulta de ajuda (`man`).
6. **The command line and the superuser:** privilégios elevados (`sudo`, `su`, `sudo su`, `exit`, `Ctrl + D`).
7. **Hidden files:** arquivos ocultos com prefixo `.` e flag `-a`.

### Git e GitHub (`library/notas_de_estudo_git_e_github_teomewhy_2025.md`)

O material em `library/notas_de_estudo_git_e_github_teomewhy_2025.md` cobre o ciclo completo de versionamento e colaboração:

1. **Instalação e primeiros conceitos (`commit tree`):** configuração inicial (`user.name`, `user.email`, `init.defaultBranch`, `core.editor`), área de _staging_ e árvore de commits.
2. **Primeiros comandos:** navegação no terminal (Shell/Bash), inicialização, inspeção (`status`, `diff`, `log`) e ciclo de vida de alterações (`add`, `reset`, `rm`, `commit`, `revert`).
3. **Branches:** criação, navegação (`switch` / `checkout`), mesclagem (`merge`) e limpeza de ramificações.
4. **Resolução de conflitos:** leitura de marcadores de conflito e boas práticas antes do _merge_ na `main`.
5. **Pull Request (PR):** repositórios remotos (`origin`), sincronização (`push`, `fetch`, `pull`) e fluxo de revisão de código.
6. **Fork, Fluxos de Trabalho, Git Tag e Semantic Release:** diferença entre _Fork_ e _Hard Fork_, fluxos local/próprio/open-source (`upstream`), _tags_ leves e anotadas (`git tag`), versionamento semântico (`SemVer`), simulação/publicação com `semantic-release` e `.releaserc.json`, e automação de CI/CD via GitHub Actions (YAML).
7. **Integração com VS Code:** uso da aba _Source Control_, inspeção de _diffs_ e resolução interativa de conflitos.
8. **Git Flow e Conventional Commits:** estrutura da mensagem de commit, tipos semânticos, convenção de _branches_ (_main_, _develop_, _feature/_, _release/_, _hotfix/_) e apoio de `Commitlint` e `Commitizen`.
9. **`.gitignore` e `.gitkeep`:** exclusão de arquivos locais/sensíveis e manutenção de diretórios vazios no histórico.

---

## Fluxo Prático: Padronização, Versionamento e CI/CD

Para exercitar a esteira de versionamento no laboratório (requer **Node.js/npm** onde aplicável):

### 1. Construção guiada de commits com Commitizen

Ajuda a montar mensagens no padrão **Conventional Commits** de forma interativa no terminal:

```bash
# Instalação global do CLI e do adaptador convencional
npm install -g commitizen cz-conventional-changelog

# Execução após preparar os arquivos com git add
git cz
```

### 2. Validação de mensagens com Commitlint

Verifica se a mensagem de commit atende às convenções antes de consolidar o registro:

```bash
# Instalação das dependências de validação
npm install -D @commitlint/cli @commitlint/config-conventional

# Teste rápido via linha de comando
echo "feat: adiciona nova funcionalidade" | npx commitlint
echo "mensagem fora do padrao" | npx commitlint
```

### 3. Simulação e release semântico com `semantic-release`

Avalia commits na `main` segundo o **SemVer** (`MAJOR.MINOR.PATCH`) usando `.releaserc.json` (sem `@semantic-release/npm` para releases focadas no GitHub), podendo ser automatizado via GitHub Actions:

```bash
# Simulação local sem criar tags nem alterar o remoto
npx semantic-release --dry-run
```

---

## Referências

- **Curso Base:** [The Linux command line for beginners](https://ubuntu.com/desktop/docs/en/latest/tutorial/the-linux-command-line-for-beginners/).
- ATLASSIAN. **Gitflow Workflow**. Atlassian Git Tutorials, [s. d.]. Disponível em: <https://www.atlassian.com/br/git/tutorials/comparing-workflows/gitflow-workflow>. Acesso em: 26 nov. 2026.
- CHACON, Scott; STRAUB, Ben. **Pro Git**. 2. ed. [S. l.]: Apress, 2014–2026. Seção 1.1: Sobre Controle de Versão. Disponível em: <https://git-scm.com/book/pt-br/v2/Come%C3%A7ando-Sobre-Controle-de-Vers%C3%A3o>. Acesso em: 26 nov. 2026.
- CHACON, Scott; STRAUB, Ben. **Pro Git**. 2. ed. [S. l.]: Apress, 2014–2026. Seção 1.5: Instalando o Git. Disponível em: <https://git-scm.com/book/pt-br/v2/Come%C3%A7ando-Instalando-o-Git>. Acesso em: 26 nov. 2026.
- CHACON, Scott; STRAUB, Ben. **Pro Git**. 2. ed. [S. l.]: Apress, 2014–2026. Section 2.2: Recording Changes to the Repository. Disponível em: <https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository>. Acesso em: 26 nov. 2026.
- CHACON, Scott; STRAUB, Ben. **Pro Git**. 2. ed. [S. l.]: Apress, 2014–2026. Seção 2.3: Visualizando o Histórico de Commits. Disponível em: <https://git-scm.com/book/pt-br/v2/Fundamentos-de-Git-Visualizando-o-Hist%C3%B3rico-de-Commits>. Acesso em: 26 nov. 2026.
- CHACON, Scott; STRAUB, Ben. **Pro Git**. 2. ed. [S. l.]: Apress, 2014–2026. Section 2.5: Working with Remotes. Disponível em: <https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes>. Acesso em: 26 nov. 2026.
- CHACON, Scott; STRAUB, Ben. **Pro Git**. 2. ed. [S. l.]: Apress, 2014–2026. Section 3.1: Branches in a Nutshell. Disponível em: <https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell>. Acesso em: 26 nov. 2026.
- CHACON, Scott; STRAUB, Ben. **Pro Git**. 2. ed. [S. l.]: Apress, 2014–2026. Section 3.2: Basic Branching and Merging. Disponível em: <https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging>. Acesso em: 26 nov. 2026.
- COMMITIZEN. **cz-cli**: The commitizen command line utility. [S. l.]: GitHub, [s. d.]. Disponível em: <https://github.com/commitizen/cz-cli>. Acesso em: 26 nov. 2026.
- COMMITLINT. **Commitlint**: Lint commit messages. [S. l.]: GitHub, [s. d.]. Disponível em: <https://github.com/conventional-changelog/commitlint>. Acesso em: 26 nov. 2026.
- COMMITLINT. **Local setup**. Commitlint Documentation, [s. d.]. Disponível em: <https://commitlint.js.org/guides/local-setup.html>. Acesso em: 26 nov. 2026.
- CONVENTIONAL COMMITS. **Conventional Commits 1.0.0**. [S. l.], [s. d.]. Disponível em: <https://www.conventionalcommits.org/pt-br/v1.0.0/>. Acesso em: 26 nov. 2026.
- GITHUB. **Git Cheat Sheet**. [S. l.]: GitHub Training, [s. d.]. Disponível em: <https://training.github.com/downloads/pt_BR/github-git-cheat-sheet/>. Acesso em: 26 nov. 2026.
- GITHUB. **gitignore**: A collection of useful `.gitignore` templates. [S. l.]: GitHub, [s. d.]. Disponível em: <https://github.com/github/gitignore>. Acesso em: 26 nov. 2026.
- GITHUB DOCS. **Fazer fork de um repositório**. [S. l.]: GitHub, [s. d.]. Disponível em: <https://docs.github.com/pt/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo>. Acesso em: 26 nov. 2026.
- GITHUB DOCS. **Ignorando arquivos**. [S. l.]: GitHub, [s. d.]. Disponível em: <https://docs.github.com/pt/get-started/getting-started-with-git/ignoring-files>. Acesso em: 26 nov. 2026.
- GITHUB DOCS. **Sincronizar um fork**. [S. l.]: GitHub, [s. d.]. Disponível em: <https://docs.github.com/pt/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork>. Acesso em: 26 nov. 2026.
- GITHUB DOCS. **Sobre conflitos de merge**. [S. l.]: GitHub, [s. d.]. Disponível em: <https://docs.github.com/pt/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts/about-merge-conflicts>. Acesso em: 26 nov. 2026.
- GITHUB DOCS. **Sobre pull requests**. [S. l.]: GitHub, [s. d.]. Disponível em: <https://docs.github.com/pt/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests>. Acesso em: 26 nov. 2026.
- HUBSPOT. **Git and GitHub Tutorial for Beginners**. HubSpot Blog, [s. d.]. Disponível em: <https://product.hubspot.com/blog/git-and-github-tutorial-for-beginners>. Acesso em: 26 nov. 2026.
- MICROSOFT / VISUAL STUDIO CODE. **Using Git source control in VS Code**. Visual Studio Code Documentation, [s. d.]. Disponível em: <https://code.visualstudio.com/docs/sourcecontrol/overview>. Acesso em: 26 nov. 2026.
- PRESTON-WERNER, Tom. **Semantic Versioning 2.0.0**. [S. l.], [s. d.]. Disponível em: <https://semver.org/>. Acesso em: 26 nov. 2026.
- TEOMEWHY. **Introdução ao Git e GitHub**. YouTube, [s. d.]. Playlist. Disponível em: <https://www.youtube.com/watch?v=Y_fFZjzw-D4&list=PLvlkVRRKOYFQyKmdrassLNxkzSMM6tcSL>. Acesso em: 26 nov. 2026.

---

## Licença

Este projeto está licenciado sob a **Licença MIT** — consulte o arquivo [LICENSE](./LICENSE) para mais detalhes.
