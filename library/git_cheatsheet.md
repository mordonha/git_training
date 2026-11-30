# Cheatsheet: Comandos de Terminal, Git, Commitizen e Semantic Release

Referência rápida organizada com base nas notas de estudo [(`notas_de_estudo_git_e_github_teomewhy_2025.md`)](notas_de_estudo_git_e_github_teomewhy_2025.md)

---

## Sumário

1. [Comandos de Terminal Básicos](#1-comandos-de-terminal-básicos)
2. [Git](#2-git)
3. [Commitizen](#3-commitizen)
4. [Semantic Release](#4-semantic-release)

---

## 1. Comandos de Terminal Básicos

- `ls`: lista os arquivos e pastas do diretório atual (`dir` no Windows CMD).
  - `ls -a`: exibe também arquivos e pastas ocultos (ex.: `.git`, `.gitignore`, `.gitkeep`).
  - `ls <dir>`: lista o conteúdo de um diretório sem entrar nele.
- `cd <diretorio>`: navega para o diretório informado (`cd ..` sobe um nível).
- `pwd`: exibe o caminho absoluto do diretório atual.
- `clear` (ou `Ctrl + L`): limpa a tela do terminal (`cls` no Windows CMD).
- `mkdir <nome>`: cria um novo diretório.
- `touch <arquivo>`: cria um arquivo vazio.
- `echo '<texto>' >> <arquivo>`: cria o arquivo (se não existir) e anexa o texto ao final (`>` único sobrescreve o conteúdo).
- `mv "<arquivo>" <dir>`: move ou renomeia arquivos e diretórios.
- `cat <arquivo>`: exibe o conteúdo de um arquivo no terminal (`type` no Windows CMD).
- `rm -rf <dir>`: remove recursivamente e de forma forçada um diretório e seu conteúdo (ação irreversível).

---

## 2. Git

> **Observação geral (Ajuda no terminal):** Para abrir a documentação geral do Git no terminal, use `git help` (ou `git --help`). Para consultar a documentação e as opções de um comando específico, use `git help <comando>` (ex.: `git help commit`, `git help branch`) ou `git <comando> --help`.

### Instalação, Versão e Configuração

- `git -v`: exibe a versão do Git instalada
- `git update`: atualiza o Git
- `git config --global user.name "<Nome>"`: define o nome do autor nos commits
- `git config --global user.email "<email>"`: define o e-mail do autor nos commits
- `git config --global init.defaultBranch main`: define `main` como branch inicial padrão
- `git config --get core.editor` / `git var GIT_EDITOR`: consulta o editor padrão configurado
- `git config --global core.editor "<comando>"`: define o editor padrão (ex.: `"code --wait"`, `"nano"`, `"vim"`, `"subl -n -w"`)

### Inicialização, Staging e Histórico

- `git init` / `git init .`: inicializa um repositório Git no diretório atual criando a pasta `.git/`
- `git init <dir>`: inicializa um repositório dentro da subpasta indicada
- `git status`: mostra a branch atual, arquivos rastreados, não rastreados e o que está no _staging_
- `git status -s`: exibe o status de forma resumida (`A`, `M`, `MM`, `??`)
- `git diff` / `git diff <file>`: mostra alterações ainda não enviadas para o _staging_
- `git diff --staged`: mostra alterações já preparadas no _staging_ em relação ao último commit
- `git add <file>`: envia um arquivo específico para a área de _staging_
- `git add .`: envia todos os arquivos modificados ou novos do diretório atual para o _staging_
- `git add *.txt` (ou `file*`): envia arquivos para o _staging_ por padrão de extensão ou prefixo
- `git ls-files --stage`: lista os arquivos atualmente indexados no _staging_
- `git reset <file>`: remove o arquivo do _staging_ mantendo as alterações locais
- `git rm <file>`: remove o arquivo do rastreamento do Git e do diretório (`-f` força caso esteja no _stage_)
- `git rm --cached <file>`: remove o arquivo do rastreamento do Git mantendo-o no disco local
- `git commit -m "<mensagem>"`: registra as alterações do _staging_ no histórico com mensagem direta
- `git commit -v`: abre o editor exibindo o _diff_ completo para escrever a mensagem de commit
- `git log`: exibe o histórico de commits da branch atual (`q` para sair)
- `git log -1`: exibe apenas o último commit
- `git revert <hash>`: cria um novo commit desfazendo as alterações de um commit anterior

### Branches e Merge

- `git branch`: lista as branches locais e destaca a branch ativa
- `git branch <nome>`: cria uma nova branch sem alternar para ela
- `git checkout -b <nome>`: cria uma nova branch e muda imediatamente para ela
- `git checkout <nome>` / `git switch <nome>`: alterna para a branch especificada
- `git branch -m main`: renomeia a branch atual para `main`
- `git merge <branch>`: mescla a `<branch>` indicada na branch atual
- `git branch -d <nome>`: remove uma branch local já mesclada (`-D` força a remoção mesmo sem merge)

### Remotos, Pull Request e Fork

- `git clone <url-repo> [pasta-destino]`: clona um repositório remoto para a máquina local
- `git remote add origin <url-repo>`: vincula o repositório local ao remoto `origin`
- `git remote add upstream <url-repo-original>`: adiciona o repositório original como remoto `upstream`
- `git remote -v`: lista os remotos configurados e suas URLs
- `git remote show <nome>`: exibe detalhes do remoto informado
- `git remote rename <antigo> <novo>`: renomeia um remoto
- `git remote remove <nome>`: remove o vínculo com o remoto
- `git push -u origin main`: envia a `main` para o `origin` e configura o rastreamento (_upstream_)
- `git push origin <branch>`: envia a branch local para o repositório remoto
- `git fetch <remote>`: baixa atualizações e branches remotas sem mesclar automaticamente
- `git pull origin <branch>`: baixa as alterações remotas e faz o merge automático na branch local

### Git Tag

- `git tag`: lista as tags existentes
- `git tag v0.1.0`: cria uma tag leve no commit atual
- `git tag -a v1.0.0 -m "<mensagem>"`: cria uma tag anotada (com autor, data e mensagem) no commit atual
- `git tag -a v0.2.0 <hash-do-commit> -m "<mensagem>"`: cria uma tag anotada em um commit específico
- `git show v1.0.0`: exibe os detalhes de uma tag anotada
- `git push origin v1.0.0`: envia uma tag específica para o remoto
- `git push origin --tags`: envia todas as tags locais para o remoto
- `git tag -d v1.0.0`: apaga uma tag local
- `git push origin --delete v1.0.0`: apaga uma tag no repositório remoto

---

## 3. Commitizen

- `npm install -g commitizen` / `npm install -g commitizen cz-conventional-changelog`: instala o Commitizen e o adaptador de _Conventional Commits_
- `git cz`: abre a interface interativa para montar e confirmar a mensagem de commit após o `git add`

---

## 4. Semantic Release

- `npx semantic-release --dry-run`: simula o cálculo da próxima versão SemVer (`MAJOR.MINOR.PATCH`) com base nos commits e na configuração (ex.: `.releaserc.json`) sem criar tags nem alterar o remoto
- `npx semantic-release`: executa o release, cria/envia a `git tag` e publica a _Release_ quando há commits elegíveis na `main`
