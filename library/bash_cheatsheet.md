# Bash Cheatsheet — Referência Rápida

> Cheatsheet enxuto de **Bash** (Unix/Linux, WSL e Git Bash) baseado nas notas de estudo, com foco em fluxo de trabalho no terminal e eliminação de redundâncias.

> Para aprofundar navegação, manipulação de arquivos, redirecionamentos, permissões e comparativos entre CMD, PowerShell e Bash, consulte [terminal_shell.md](./terminal_shell.md).

---

## 1. Navegação e exploração

- `pwd` — exibe o caminho absoluto do diretório atual[cite: 1].
- `whoami` — exibe o usuário autenticado na sessão atual[cite: 1].
- `cd <dir>` — entra no diretório (caminho relativo ou absoluto a partir de `/`)[cite: 1].
- `cd /` — vai para a raiz do sistema de arquivos[cite: 1].
- `cd ~` — vai para o diretório _home_ do usuário atual[cite: 1].
- `cd ..` / `cd ../..` — sobe um ou múltiplos níveis na hierarquia de diretórios[cite: 1].
- `ls` — lista os itens visíveis do diretório atual[cite: 1].
- `<comando> -a` (ex.: `ls -a`) — inclui arquivos e diretórios ocultos (prefixo `.`, além de `.` e `..` no `ls -a`)[cite: 1].

---

## 2. Criação, leitura e escrita de arquivos/pastas

- `mkdir <dir> [<dir2> ...]` — cria um ou mais diretórios[cite: 1].
- `mkdir -p <a/b/c>` — cria diretórios aninhados e pais ausentes sem erro caso já existam[cite: 1].
- `mkdir "nome com espaco"` ou `mkdir nome\ com\ espaco` — trata espaços e caracteres especiais via aspas ou escape `\`[cite: 1].
- `cat <arq> [<arq2> ...]` — exibe e concatena o conteúdo de um ou mais arquivos no terminal[cite: 1].
- `echo "<texto>"` — exibe o texto na saída padrão[cite: 1].
- `<cmd> > <arq>` — grava a saída no arquivo, **sobrescrevendo** se já existir (ex.: `echo "olá" > arq.txt` ou `ls > out.txt`)[cite: 1].
- `<cmd> >> <arq>` — **anexa** (_append_) a saída ao final do arquivo, criando-o se não existir[cite: 1].

---

## 3. Movimentação, cópia e remoção

- `mv <origem> <destino>` — move itens para um diretório ou renomeia arquivo/diretório (com múltiplos itens, o último argumento deve ser um diretório)[cite: 1].
- `cp <arq> <destino>` — copia o arquivo para um diretório ou cria uma cópia com novo nome[cite: 1].
- `rm <arq> [<arq2> ...]` — remove um ou mais arquivos (não remove diretórios)[cite: 1].
- `rmdir <dir>` (ou `rm -d <dir>`) — remove diretório vazio[cite: 1].
- `rm -r <dir>` — remove diretório e todo o conteúdo aninhado recursivamente (`rm -rf <dir>` força sem confirmação; use com cautela)[cite: 1].

---

## 4. _Wildcards_, _pipes_, inspeção e ajuda

- **Wildcards (_globs_):** `*` (zero ou mais caracteres, ex.: `*.txt`) e `?` (exatamente um caractere, ex.: `nota?.md`) — expandidos pelo shell[cite: 1].
- `<cmd1> | <cmd2>` — _pipe_: envia a `stdout` de `<cmd1>` como `stdin` de `<cmd2>` sem arquivo intermediário (ex.: `ls -la | grep ".md"`)[cite: 1].
- `wc <arq>` — exibe contagem de linhas, palavras e bytes (`-l` para linhas; `-c` para bytes e `-m` para caracteres)[cite: 1].
- `man <comando>` — abre a página de manual do comando (`help <comando>` para _builtins_ do Bash)[cite: 1].

---

## 5. Privilégios e atalhos de terminal

- `sudo <comando>` — executa o comando com privilégios de _superuser_ usando a senha do usuário atual (com cache temporário)[cite: 1].
- `su` / `sudo su` — abre sessão como outro usuário ou _root_ (use com cautela)[cite: 1].
- `exit` ou `Ctrl + D` — encerra o shell/sessão atual ou envia _EOF_[cite: 1].
- `Ctrl + C` — envia `SIGINT` para cancelar/interromper o comando em execução[cite: 1].
- `q` — sai de paginadores/visualizadores interativos (como `less`, `man` ou `git`)[cite: 1].
- `Ctrl + Shift + C` / `Ctrl + Shift + V` — copia e cola seleção no terminal[cite: 1].
