# Terminal, Shell e Linha de Comando | Shell Prompting

> **Curso Base:** [The Linux command line for beginners](https://ubuntu.com/desktop/docs/en/latest/tutorial/the-linux-command-line-for-beginners/)

---

## Summary

1. Overview
2. Opening a Terminal
3. Creating folders and files
4. Moving and manipulating files
5. A bit of plumbing
6. The command line and the superuser
7. Hidden files
8. Conclusion
9. **Command Line Shortcuts**

---

## 1. Overview

### Terminal, Shell, Bash, PowerShell e CLI

- **Uso do terminal e sistema de arquivos:** operar a linha de comando para controlar o próprio ambiente de terminal e manipular arquivos e diretórios no _filesystem_ do sistema operacional (navegar, criar, mover, ler, excluir e ajustar permissões).
- **Terminal:** aplicativo ou janela que exibe a saída textual e envia o que você digita para o processo em execução (ex.: Windows Terminal, terminal do Linux/macOS).
- **Shell:** programa interpretador que lê o comando digitado no terminal, interpreta sintaxe, variáveis, redirecionamentos e _pipes_, e solicita a execução ao SO.
  - **Exemplos de shells:** `Bash` (padrão no Linux e no Git Bash) e `PowerShell` (shell e ambiente de automação nativo do Windows; também multiplataforma). _(O `CMD` tradicional é um interpretador de linha de comando clássico do Windows, e não um terminal em si)._
- **CLI (_Command-Line Interface_):** interface baseada em comandos de texto (em oposição à GUI, interface gráfica) e também o executável/ferramenta de linha de comando de um software.
- **CLIs de softwares, SO e SDKs:** comandos de diversas ferramentas e interações com o SO são digitados no terminal e interpretados pelo shell. Softwares e plataformas frequentemente oferecem pacotes/ferramentas de CLI (muitas vezes distribuídos junto ou apoiados por SDKs/ferramentas oficiais, como Git, CLIs de nuvem e utilitários de desenvolvimento) como alternativa ou complemento às GUIs — facilitando automação, scripts e reprodutibilidade.

### Comparativo: CMD, PowerShell e Bash

- **CMD (`cmd.exe`):** interpretador de linha de comando clássico do Windows, voltado a comandos diretos, scripts `.bat`/`.cmd` e compatibilidade legada. Opera essencialmente sobre **texto** (_strings_).
- **PowerShell:** shell interativo e linguagem de automação nativa do Windows (também disponível de forma multiplataforma). Opera sobre **objetos** (.NET) com comandos no padrão `Verbo-Substantivo` (e suporte a _aliases_), facilitando automação, administração do sistema, filtragem estruturada e scripts `.ps1`.
- **Bash:** _Bourne Again Shell_, padrão em ambientes Unix/Linux (incluindo WSL e Git Bash no Windows), muito usado para navegação e manipulação de arquivos no sistema de arquivos Linux, _pipes_ de texto e scripts `.sh`.

#### Quando usar cada um

- **CMD:** manter compatibilidade com rotinas/scripts antigos (`.bat`/`.cmd`) ou executar comandos pontuais rápidos no Windows.
- **PowerShell:** automatizar tarefas no Windows, manipular propriedades de objetos/dados estruturados e integrar ferramentas/APIs no ecossistema Microsoft.
- **Bash:** trabalhar no WSL/Linux, escrever scripts de shell Unix/Linux e usar ferramentas de linha de comando e desenvolvimento no ambiente Linux.

#### Comandos equivalentes na prática

| Ação                        | CMD             | PowerShell                                           | Bash (WSL / Linux / Git Bash) |
| :-------------------------- | :-------------- | :--------------------------------------------------- | :---------------------------- |
| **Diretório atual**         | `cd`            | `pwd` / `Get-Location`                               | `pwd`                         |
| **Listar itens**            | `dir`           | `Get-ChildItem` / `ls`                               | `ls -la`                      |
| **Entrar em pasta**         | `cd <dir>`      | `Set-Location <dir>` / `cd <dir>`                    | `cd <dir>`                    |
| **Criar pasta**             | `mkdir <dir>`   | `New-Item -ItemType Directory <dir>` / `mkdir <dir>` | `mkdir <dir>`                 |
| **Ver conteúdo de arquivo** | `type <arq>`    | `Get-Content <arq>` / `cat <arq>`                    | `cat <arq>`                   |
| **Limpar tela**             | `cls`           | `Clear-Host` / `clear`                               | `clear`                       |
| **Variável de ambiente**    | `%VARIAVEL%`    | `$env:VARIAVEL` \vert{} `$VARIAVEL`                  |
| **Extensão de script**      | `.bat` / `.cmd` | `.ps1`                                               | `.sh`                         |

---

## 2. Opening a terminal

### CMD

- `cd` — exibe o caminho absoluto do diretório atual (também funciona `echo %cd%`).
- `cd \<diretório>` — troca para um diretório na raiz da unidade atual do Windows (ou `cd <diretório>` para caminho relativo à pasta atual).
- `cd \` — vai para a raiz da unidade atual (equivalente prático ao `cd /` no contexto da unidade ativa do Windows).
- `cd ..` — sobe um nível para o diretório pai.
- `cd ..\..` (ou `cd ../..`) — sobe múltiplos níveis na hierarquia de diretórios.
- `whoami` — exibe o nome do usuário/domínio atual autenticado no sistema (também existe `echo %USERNAME%`).
- `cd %USERPROFILE%` — vai para o diretório _home_ do usuário atual no Windows (equivalente ao `cd ~`).
- `dir` - exibe lista de items do diretório atual

### PowerShell

> No PowerShell, vários comandos do Bash funcionam por meio de _aliases_ (atalhos) nativos ou executáveis disponíveis no ambiente, mas o padrão idiomático da linguagem usa _cmdlets_ (`Verbo-Substantivo`) e variáveis automáticas/`$env:`. - **Diretório atual:** - Compatível/alias: `pwd` - Nativo PowerShell: `Get-Location` (ou `$PWD.Path` para o caminho em texto)

- **Trocar para diretório na raiz:**
  - Compatível/alias: `cd /<diretório>` ou `cd \<diretório>`
  - Nativo PowerShell: `Set-Location \<diretório>` (ou `Set-Location /<diretório>`)
- **Ir para a raiz do sistema / unidade:**
  - Compatível/alias: `cd /` ou `cd \`
  - Nativo PowerShell: `Set-Location \` (na unidade atual) ou `Set-Location C:\`
- **Subir um nível de diretório:**
  - Compatível/alias: `cd ..`
  - Nativo PowerShell: `Set-Location ..`
- **Subir múltiplos níveis de diretório:**
  - Compatível/alias: `cd ../..` ou `cd ..\..`
  - Nativo PowerShell: `Set-Location ..\..`
- **Identificar usuário atual:**
  - Compatível/executável: `whoami` (no Windows, executa `whoami.exe`)
  - Nativo PowerShell: `$env:USERNAME` (ou `[System.Security.Principal.WindowsIdentity]::GetCurrent().Name` para domínio\usuário) - **Ir para o diretório _home_ do usuário:** - Compatível/alias: `cd ~` - Nativo PowerShell: `Set-Location ~` (ou `Set-Location $HOME`)
- **Listar items do diretório atual**
  - Compatível: `ls`
  - Nativo: `Get-ChildItem`

### Bash

- `pwd` — exibe o caminho absoluto do diretório atual.
- `cd /<diretório>` — troca para o diretório especificado a partir da raiz (`/`) do sistema de arquivos (sem a barra inicial, `cd <diretório>`, navega a partir do diretório atual).
- `cd /` — troca para o diretório raiz do sistema.
- `cd ..` — sobe um nível para o diretório pai.
- `cd ../..` — sobe múltiplos níveis na hierarquia de diretórios.
- `whoami` — exibe o nome do usuário atual autenticado na sessão.
- `cd ~` — vai para o diretório _home_ do usuário atual no shell/sistema (no WSL, por exemplo, `/home/<usuario>` ou `/root` quando logado como `root`).
- `ls` - lista items do diretório atual

---

## 3. Creating folders and files

### CMD

- `mkdir <diretório>` — cria um diretório no caminho especificado (também funciona `md <diretório>`).
- `mkdir <dir1> <dir2> <dir3>` — cria múltiplos diretórios separados por espaço.
- `mkdir a\b\c` — no CMD, o `mkdir` já cria diretórios aninhados intermediários automaticamente sem precisar de flag `-p`.
- `mkdir "nome com espaco"` — usa aspas para nomes com espaços (ou escape com `^` em alguns caracteres especiais do CMD).
- `<comando> > <arquivo>` — redireciona a saída padrão para um arquivo, sobrescrevendo o conteúdo existente (use `>>` para anexar ao final).
- `type <arquivo>` — exibe o conteúdo de um arquivo de texto no terminal.
- `echo <texto>` — exibe o texto no terminal (no CMD, aspas não são obrigatórias e costumam aparecer na saída se incluídas).
- `echo <texto> > <arquivo>` — cria ou sobrescreve um arquivo com o texto informado (atenção: no CMD, o redirecionamento fica fora das aspas, ex.: `echo ola > arquivo.txt`).
- `type <arq1> <arq2>` — exibe e concatena o conteúdo de múltiplos arquivos de texto na saída.
- `Ctrl + C` — interrompe/cancela o comando ou processo em execução.
- `Ctrl + Shift + C` / `Ctrl + Shift + V` — atalhos comuns em terminais modernos (como o Windows Terminal) para copiar e colar; no console clássico do CMD, copiar/colar padrão costuma usar clique direito, seleção com mouse ou `Ctrl + C` / `Ctrl + V` quando habilitado.

### PowerShell

> No PowerShell, muitos comandos clássicos funcionam via _aliases_ ou _cmdlets_ (`Verbo-Substantivo`).

- `mkdir <diretório>` (ou `New-Item -ItemType Directory -Path <diretório>`) — cria um diretório; no PowerShell, a criação de subpastas aninhadas intermediárias já ocorre por padrão sem exigir `-p`.
- `mkdir <dir1>, <dir2>, <dir3>` (ou `New-Item -ItemType Directory -Path dir1, dir2, dir3`) — cria múltiplos diretórios passando uma lista separada por vírgulas.
- `mkdir "nome com espaco"` — cria diretórios com espaços ou caracteres especiais usando aspas (ou caractere de escape `` ` `` quando necessário).
- `<comando> > <arquivo>` (ou `Out-File <arquivo>`) — redireciona a saída para um arquivo, sobrescrevendo o conteúdo existente (use `>>` ou `Add-Content` para anexar).
- `Get-Content <arquivo>` (alias: `cat`, `type`) — exibe o conteúdo de um arquivo no terminal.
- `Write-Output "<texto>"` (ou `"<texto>"` / `echo "<texto>"`) — exibe o texto na saída.
- `"<texto>" | Set-Content <arquivo>` (ou `Out-File <arquivo>`) — cria ou sobrescreve um arquivo com o texto informado.
- `Get-Content <arq1>, <arq2>` — lê múltiplos arquivos na sequência; para juntar em um único arquivo de texto, prefira `Get-Content <arq1>, <arq2> | Set-Content <saida>` (a passagem múltipla via _alias_ `cat` no estilo Unix pode se comportar de forma diferente do Bash).
- `Ctrl + C` — interrompe o comando em execução.
- `Ctrl + Shift + C` / `Ctrl + Shift + V` — copiar e colar em terminais como o Windows Terminal (no console padrão do PowerShell, `Ctrl + C` interrompe comandos e a seleção/cópia depende das opções da janela).

### Bash

- `mkdir <diretório>` — cria um diretório.
- `mkdir <dir1> <dir2> <dir3> ...` — cria múltiplos diretórios passados como argumentos.
- `mkdir -p <dir1>/<dir2>/<dir3>` — cria diretórios aninhados e todos os diretórios pais ausentes ao longo do caminho; a flag `-p` traz segurança (evita erro se o diretório já existir), embora não seja necessária quando os diretórios pais já existem. _(Nota: sem barra inicial, cria relativo ao diretório atual; com barra inicial `/...`, cria a partir da raiz do sistema)._
- `mkdir "dir name"` — cria diretórios com espaços ou caracteres especiais usando aspas (ou barra invertida `\` para escapar caracteres especiais, como `mkdir dir\ name`).
- `<comando> > <arquivo>` — redireciona a saída padrão (`stdout`) de um comando para um arquivo, sobrescrevendo o arquivo se já existir (ex.: `ls > output.txt`; use `>>` para anexar sem sobrescrever).
- `cat <arquivo>` — exibe no terminal o conteúdo do arquivo.
- `echo "<texto>"` — exibe no terminal o texto digitado.
- `echo "<texto>" > <arquivo>` — cria ou sobrescreve um arquivo com o texto informado _(atenção: o `>` fica **fora** das aspas, senão o símbolo `>` vira parte do texto exibido/gravado)_.
- `cat <arquivo1> <arquivo2>` — exibe e concatena o conteúdo de múltiplos arquivos de texto na saída padrão (ex.: `cat arq1.txt arq2.txt > combinado.txt`).
- **Wildcards / _globs_ em caminhos:** `*` corresponde a zero ou mais caracteres (ex.: `*.txt`) e `?` corresponde a exatamente um caractere (ex.: `nota?.md`) — são expandidos pelo shell antes de passar os nomes ao comando.
- `Ctrl + C` — envia sinal de interrupção (`SIGINT`) para cancelar o comando atual ou sair de um loop/interação em execução.
- `Ctrl + Shift + C` — copia o conteúdo selecionado no terminal.
- `Ctrl + Shift + V` — cola o conteúdo da área de transferência no terminal.

---

4. Moving and manipulating files
5. A bit of plumbing
6. The command line and the superuser
7. Hidden files
8. Conclusion

---

9. Command Line Shortcuts

command line keys and wildcards

- wsl: altera para Ububuntu shell
- pwd: print working directory
- . : sign (dot) to refer to current working directory
- cd : change directory command (absolute and relative paths)
- $env:USERPROFILE: equivalente a ~/ de Linux (PS C:\> cd $env:USERPROFILE)
- $env : acesso a variáveis de ambiente do powershell
- echo: echo the follow text
- cat: concatenar arquivos para a saída de texto
- ls: list the files and directories
- rmdir: delete files and dir
- mkdir: create dir
- `>` : sing to change the output text to a file; redirection
- `> >` : sign to appended output text to a file
- - : mark to zero to more chacacters after
- ? : mark to one to more diferentes singles chacaters
- mv: move files and dir command (name, path to dir path)
- cp: copy the file path to the destination dir path (or other file to be create in the stallment)

---
