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
- `echo <texto> > <arquivo>` — cria ou sobrescreve um arquivo com o texto informado (o redirecionamento fica fora das aspas, ex.: `echo ola > arquivo.txt`).
- `echo <texto> >> <arquivo>` — anexa (_append_) o texto ao final de um arquivo existente, ou cria o arquivo se ainda não existir.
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
- `"<texto>" | Add-Content <arquivo>` (ou `"<texto>" >> <arquivo>`) — anexa (_append_) o texto ao final de um arquivo existente, ou cria o arquivo se não existir.
- `Get-Content <arq1>, <arq2>` — lê múltiplos arquivos na sequência; para juntar em um único arquivo de texto, prefira `Get-Content <arq1>, <arq2> | Set-Content <saida>` (a passagem múltipla via _alias_ `cat` no estilo Unix pode se comportar de forma diferente do Bash).
- `Ctrl + C` — interrompe o comando em execução.
- `Ctrl + Shift + C` / `Ctrl + Shift + V` — copiar e colar em terminais como o Windows Terminal (no console padrão do PowerShell, `Ctrl + C` interrompe comandos e a seleção/cópia depende das opções da janela).

### Bash

- `mkdir <diretório>` — cria um diretório.
- `mkdir <dir1> <dir2> <dir3> ...` — cria múltiplos diretórios passados como argumentos.
- `mkdir -p <dir1>/<dir2>/<dir3>` — cria diretórios aninhados e todos os diretórios pais ausentes ao longo do caminho; a flag `-p` traz segurança (evita erro se o diretório já existir), embora não seja necessária quando os diretórios pais já existem. _(Sem barra inicial, cria relativo ao diretório atual; com barra inicial `/...`, cria a partir da raiz do sistema)._
- `mkdir "dir name"` — cria diretórios com espaços ou caracteres especiais usando aspas (ou barra invertida `\` para escapar caracteres especiais, como `mkdir dir\ name`).
- `<comando> > <arquivo>` — redireciona a saída padrão (`stdout`) de um comando para um arquivo, sobrescrevendo o arquivo se já existir (ex.: `ls > output.txt`).
- `<comando> >> <arquivo>` (ex.: `cat arq1.txt >> arq2.txt` ou `echo "linha" >> arquivo.txt`) — não sobrescreve o arquivo original e realiza _append_ ao final do arquivo de destino, criando-o se ainda não existir.
- `cat <arquivo>` — exibe no terminal o conteúdo do arquivo.
- `echo "<texto>"` — exibe no terminal o texto digitado.
- `echo "<texto>" > <arquivo>` — cria ou sobrescreve um arquivo com o texto informado _(o `>` fica **fora** das aspas, senão o símbolo `>` vira parte do texto exibido/gravado)_.
- `cat <arquivo1> <arquivo2>` — exibe e concatena o conteúdo de múltiplos arquivos de texto na saída padrão (ex.: `cat arq1.txt arq2.txt > combinado.txt`).
- **Wildcards / _globs_ em caminhos:** `*` corresponde a zero ou mais caracteres (ex.: `*.txt`) e `?` corresponde a exatamente um caractere (ex.: `nota?.md`) — são expandidos pelo shell antes de passar os nomes ao comando.
- `Ctrl + C` — envia sinal de interrupção (`SIGINT`) para cancelar o comando atual ou sair de um loop/interação em execução.
- `q` — sai de visualizadores/paginadores interativos (como `less`, `man` ou saídas paginadas do `git`), e não interrompe qualquer comando em execução geral.
- `Ctrl + Shift + C` — copia o conteúdo selecionado no terminal.
- `Ctrl + Shift + V` — cola o conteúdo da área de transferência no terminal.

---

## 4. Moving and manipulating files - move, rename or delete

### CMD

- `move <item1> <item2> <destino>` — move um ou mais arquivos ou diretórios para o diretório de destino.
- `move dir\* .` — move todo o conteúdo de `dir` para o diretório atual (`.`), respeitando _wildcards_ (`*` e `?`).
- `copy <arquivo> <destino>` — copia um arquivo para um diretório ou cria uma cópia com outro nome (para copiar diretórios e subpastas, use `xcopy` ou `robocopy`).
- `ren <arquivo_antigo> <novo_nome>` (ou `rename`) — renomeia um arquivo (ou diretório) no mesmo local; para mover e renomear ao mesmo tempo, use `move <caminho_antigo> <novo_caminho>`.
- `del <arq1> <arq2>` (ou `erase`) — exclui um ou mais arquivos (não exclui diretórios vazios nem árvores de pastas).
- `rmdir <dir>` (ou `rd <dir>`) — exclui um diretório vazio.
- `rmdir /s /q <dir>` — exclui um diretório e todo o seu conteúdo aninhado recursivamente (`/s` inclui subpastas e arquivos; `/q` omite a confirmação).

### PowerShell

> No PowerShell, `mv`, `cp` e `rm` existem como _aliases_ para _cmdlets_ (`Move-Item`, `Copy-Item`, `Remove-Item`). O comportamento ao passar vários itens ou mover/copiar diretórios costuma ser mais previsível usando os _cmdlets_ explícitos ou listas separadas por vírgula.

- `Move-Item -Path <item1>, <item2> -Destination <destino>` (ou `mv <item1>, <item2> <destino>`) — move um ou mais arquivos ou diretórios para o destino informado.
- `Move-Item -Path dir\* -Destination .` (ou `mv dir\* .`) — move todo o conteúdo de `dir` para o diretório atual (`.`) usando _wildcard_.
- `Copy-Item -Path <arquivo> -Destination <destino>` (ou `cp <arquivo> <destino>`) — copia um arquivo para um diretório ou cria uma cópia com outro nome (para diretórios com conteúdo, use `-Recurse`).
- `Rename-Item -Path <arquivo_antigo> -NewName <novo_nome>` — renomeia um arquivo ou diretório no local atual; para mover e renomear juntos, use `Move-Item`.
- `Remove-Item -Path <arq1>, <arq2>` (ou `rm <arq1>, <arq2>`) — exclui um ou mais arquivos.
- `Remove-Item -Path <dir>` — exclui um diretório vazio (ou pasta sem itens que exijam recursão).
- `Remove-Item -Path <dir> -Recurse` (ou `rm -r <dir>`) — exclui um diretório e todo o seu conteúdo aninhado recursivamente.

### Bash

- `mv <arg1> <arg2> ... <destino>` — move arquivos e diretórios passados como argumentos para o diretório de destino final (quando há múltiplos argumentos, o último deve ser um diretório).
- **Wildcards / _globs_:** `mv dir/* .` — move todo o conteúdo visível de `dir` para o diretório atual (`.`); aplicável a outros padrões como `*.txt` ou `nota?.md` (arquivos ocultos começando com `.` exigem atenção extra).
- `cp <arquivo> <dir>` — cria uma cópia do arquivo dentro do diretório especificado.
- `cp <arquivo> <novo_arquivo>` — cria uma cópia do arquivo com outro nome (no mesmo diretório ou em outro caminho).
- `mv <arquivo_original> <novo_nome>` — renomeia um arquivo (ou move e renomeia se indicar outro caminho de destino).
- `mv <dir> <dir_rename>` — renomeia um diretório (ou move para outro caminho se o destino já existir).
- `rm <arq1> <arq2> ...` — exclui um ou mais arquivos passados como argumentos.
- `rm <dir>` — **correção:** no GNU `rm` padrão, `rm <dir>` sem flag falha em diretórios (`cannot remove '...': Is a directory`); para remover diretório vazio, usa-se `rmdir <dir>` (ou `rm -d <dir>`).
- `rm -r <dir>` — exclui um diretório e todo o seu conteúdo aninhado recursivamente (use `rm -rf <dir>` com cautela, pois força remoção sem confirmação e não pode ser desfeito).

---

## 5. A bit of plumbing

### CMD

- **Contagem de linhas / palavras / caracteres:** o CMD não tem um comando nativo equivalente ao `wc`; uma alternativa prática sem instalar ferramentas externas é usar o `find /c /v "" <arq>` para contar linhas não vazias ou `findstr /R /N "^" <arq> | find /C ":"` para contar todas as linhas (para palavras e caracteres, costuma-se chamar PowerShell ou utilitários externos).
- `dir <diretório> > <arquivo>` — cria ou sobrescreve um arquivo com a listagem de itens do diretório especificado (use `>>` para anexar).
- `<comando1> | <comando2>` — _pipe_: envia o fluxo de texto da saída padrão de `<comando1>` como entrada de `<comando2>` sem precisar de arquivo intermediário (ex.: `dir | findstr ".txt"`).
- `<comando> /?` — exibe a ajuda/descrição rápida do comando interno ou utilitário do Windows (não existe comando `man` nativo no CMD).

### PowerShell

> No PowerShell, o _pipeline_ (`|`) passa **objetos** por padrão entre _cmdlets_, e a documentação oficial fica acessível via `Get-Help`.

- `(Get-Content <arquivo> | Measure-Object -Line -Word -Character)` — conta linhas, palavras e caracteres do arquivo a partir de objetos de texto.
- `(Get-Content <arquivo> | Measure-Object -Line).Lines` — conta o número de linhas do arquivo (equivalente prático ao `wc -l`).
- `(Get-Content <arquivo> -Raw).Length` (ou `(Get-Content <arquivo> | Measure-Object -Character).Characters`) — conta caracteres do arquivo (atenção: `-Raw` lê o arquivo como uma única _string_, incluindo quebras de linha, diferente de somar caracteres por linha).
- `Get-ChildItem <diretório> > <arquivo>` (ou `Get-ChildItem <diretório> | Out-File <arquivo>`) — salva a listagem de itens do diretório em um arquivo (use `>>` ou `Add-Content` para anexar).
- `<comando1> | <comando2>` — _pipeline_: passa os objetos ou saídas de `<comando1>` diretamente para `<comando2>` sem arquivo intermediário (ex.: `Get-ChildItem | Where-Object { $_.Extension -eq ".md" }`).
- `Get-Help <comando>` (ou `help <comando>`, além de `Get-Help <comando> -Examples` / `-Online`) — exibe a documentação e descrição do _cmdlet_ ou comando no PowerShell.

### Bash

- `wc <arquivo>` — exibe na sequência o número de linhas, palavras e bytes/caracteres do arquivo.
- `wc -l <arquivo>` — exibe apenas o número de linhas (`lines`) do arquivo.
- `wc -c <arquivo>` — exibe o número de bytes (`-c`; para contagem de caracteres multibyte/UTF-8, usa-se `wc -m <arquivo>`).
- `ls <diretório> > <arquivo>` — cria ou sobrescreve um arquivo com a listagem de itens do diretório especificado (use `>>` para anexar sem sobrescrever).
- `<comando1> | <comando2>` — _piping_: envia a saída padrão (`stdout`) de `<comando1>` diretamente como entrada padrão (`stdin`) de `<comando2>`, sem necessidade de arquivos ou diretórios intermediários (ex.: `ls -la | grep ".md"`).
- `man <comando>` — abre a página de manual (_manual page_) com a descrição, sintaxe e opções do comando (saia pressionando `q`; para comandos internos do próprio Bash como `cd` ou `echo`, use também `help <comando>`).

---

## 6. The command line and the superuser

### CMD

> No Windows, não existe o conceito de _superuser_ (`root`) do Unix/Linux; em vez disso, há contas com privilégios de **Administrador** (via UAC — _User Account Control_).

- **Abrir sessão elevada (Administrador):** no CMD, não há comando `su` ou `sudo` nativo equivalente; para rodar como Administrador, abra o terminal com **Executar como administrador** ou use `runas /user:Administrador <comando>` (exige senha da conta e abre/executa sob contexto administrativo, sem a mesma semântica de elevação temporária de sessão do `sudo`).
- `exit` (ou `Ctrl + Z` + `Enter` em alguns contextos de entrada) — encerra a sessão atual do CMD e retorna à janela/processo anterior ou fecha o terminal.
- **Executar um comando específico com privilégios elevados:** não há `sudo` nativo no CMD padrão; costuma-se abrir um prompt elevado ou usar ferramentas externas/PowerShell (`Start-Process cmd -Verb RunAs` a partir do PowerShell).
- **Sessão administrativa contínua:** equivale a abrir uma nova janela do `cmd.exe` **como Administrador** — exige cautela, pois qualquer comando altera configurações do sistema ou arquivos protegidos.

### PowerShell

> No Windows, a elevação de privilégios também passa pelo **Administrador** e pelo UAC, em vez de `root`.

- **Sessão elevada (Administrador):** não há `su` nativo; para abrir uma nova janela do PowerShell elevada a partir da sessão atual, usa-se `Start-Process pwsh -Verb RunAs` (ou `powershell` no Windows PowerShell clássico), que dispara o prompt do UAC.
- `exit` — encerra a sessão atual do PowerShell (ou fecha o subshell/janela).
- **Executar um comando específico com privilégios elevados:** não existe `sudo` nativo no PowerShell padrão do Windows; o equivalente prático para disparar uma ação elevada é `Start-Process <comando> -Verb RunAs` (ou abrir um terminal elevado).
- **Sessão administrativa contínua:** abrir uma sessão elevada dá privilégios amplos no sistema; use com atenção para evitar alterações indesejadas no SO ou em serviços.

### Bash

- `su` — troca para outro usuário (por padrão, o _superuser_ / `root`) abrindo uma sessão com privilégios totais sobre o sistema (exige a senha do usuário alvo; em muitas distros como Ubuntu, `root` vem bloqueado por padrão).
- `exit` ou `Ctrl + D` — encerra o shell ou a sessão elevada atual e retorna ao usuário anterior/local (o `Ctrl + D` envia _End-Of-File_ / `EOF` em uma linha vazia).
- `sudo <comando>` — executa apenas `<comando>` com privilégios de _superuser_ usando a senha do seu próprio usuário (se autorizado no `sudoers`), mantendo um cache de autenticação temporário (com _timeout_ configurável) antes de pedir a senha novamente.
- `sudo su` — inicia uma sessão interativa como _superuser_ (`root`) para rodar múltiplos comandos sem repetir `sudo`; exige cautela máxima, pois erros em sessão `root` afetam todo o sistema sem barreiras de permissão do usuário comum.

---

## 7. Hidden files

### CMD

> No Windows, arquivos ocultos são controlados pelo atributo de arquivo **Hidden** (`H`) do sistema de arquivos, e não pelo prefixo `.` no nome (embora arquivos começando com `.` também possam existir e serem tratados como nomes comuns pelo `dir`).

- `attrib +h <arq/dir>` — marca um arquivo ou diretório como oculto (`+h` adiciona o atributo _Hidden_; `-h` remove o atributo).
- `dir /a:h` — lista apenas os itens com o atributo oculto ativo na pasta atual.
- `dir /a` — exibe todos os itens, incluindo arquivos ocultos e de sistema (sem `/a`, `dir` oculta itens marcados com `H` ou `S`).

### PowerShell

> No PowerShell, o comportamento depende do provedor do sistema de arquivos (como `FileSystem` no Windows), combinando o atributo `Hidden` do Windows e a filtragem de itens.

- `(Get-Item <arq/dir>).Attributes += 'Hidden'` (ou `attrib +h <arq/dir>`) — define o atributo `Hidden` em um arquivo ou pasta (para remover, use `-= 'Hidden'` ou `attrib -h`).
- `Get-ChildItem -Force` (ou `ls -Force` / `gci -Force`) — lista todos os itens, incluindo arquivos e pastas ocultos (`Hidden`) e itens de sistema (sem `-Force`, itens com atributo `Hidden` não aparecem na listagem padrão).
- `Get-ChildItem -Hidden` — lista especificamente apenas os itens marcados com o atributo `Hidden`.

### Bash

- `.<arq/dir>` — em sistemas Unix/Linux, arquivos ou diretórios cujo nome começa com `.` (_dotfiles_, como `.git`, `.env`, `.bashrc`) ficam ocultos por convenção nas listagens padrão e não são casados por _globs_ simples como `*`.
- `<comando> -a` (ex.: `ls -a`) — inclui arquivos e diretórios ocultos (começados com `.`, além das entradas especiais `.` e `..` no `ls -a`) na operação ou listagem do comando.
