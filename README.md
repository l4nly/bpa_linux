# Instalação do Firebird e BPA Magnético via Bottles

Tutorial para instalar e executar o **Firebird 1.5** e o **BPA
Magnético** em distribuições Linux usando o
[Bottles](https://flathub.org/apps/com.usebottles.bottles).

> **Compatibilidade:** os comandos de instalação do Flatpak deste
> tutorial utilizam `apt` e são destinados a sistemas baseados em
> Debian, como Debian, Ubuntu e Pop!\_OS. Em outras distribuições,
> utilize o gerenciador de pacotes correspondente.
>
> **Atenção:** os nomes e endereços dos instaladores podem mudar quando
> o DATASUS publica novas versões. Confira sempre as páginas oficiais
> antes de baixar ou atualizar os arquivos.

## Sumário

-   [1. Baixar os arquivos](#1-baixar-os-arquivos)
    -   [1.1. Criar a pasta de
        downloads](#11-criar-a-pasta-de-downloads)
    -   [1.2. Firebird](#12-firebird)
    -   [1.3. BPA Magnético](#13-bpa-magnético)
    -   [1.4. Tabelas do SIA](#14-tabelas-do-sia)
-   [2. Instalar o Flatpak](#2-instalar-o-flatpak)
-   [3. Instalar o Bottles](#3-instalar-o-bottles)
-   [4. Criar uma garrafa](#4-criar-uma-garrafa)
-   [5. Instalar o Firebird](#5-instalar-o-firebird)
-   [6. Instalar o BPA Magnético](#6-instalar-o-bpa-magnético)
-   [7. Executar as tabelas do SIA](#7-executar-as-tabelas-do-sia)
-   [8. Executar o BPA Magnético](#8-executar-o-bpa-magnético)
-   [9. Solução de problemas](#9-solução-de-problemas)
-   [10. Checklist](#10-checklist)

## 1. Baixar os arquivos

Reúna os instaladores em uma pasta. Os arquivos utilizados como
referência nesta versão do tutorial são:

  Componente       Arquivo de referência
  ---------------- -----------------------------------
  Firebird         `Firebird-1.5.5.4926-3-Win32.exe`
  BPA Magnético    `BPAMAG0501.exe`
  Tabelas do SIA   `BDSIA202611a.exe`

As versões acima correspondem às informações consultadas em
**11/12/2026**. Verifique se continuam disponíveis antes de prosseguir.

### 1.1. Criar a pasta de downloads

Abra o Terminal e execute:

``` bash
mkdir -p ~/Downloads/BPA
cd ~/Downloads/BPA
```

### 1.2. Firebird

Acesse a página oficial de versões do SIA/DATASUS e localize o
instalador do Firebird:

-   [SIA/DATASUS --- página de
    versões](https://sia.datasus.gov.br/versao/versao.php)

Baixe o arquivo `Firebird-1.5.5.4926-3-Win32.exe` e salve-o em
`~/Downloads/BPA`.

O endereço FTP direto deve ser obtido na página oficial. Não utilize um
endereço presumido ou desatualizado.

### 1.3. BPA Magnético

Consulte a página oficial para identificar a versão disponível:

-   [BPA --- arquivos
    disponíveis](https://sia.datasus.gov.br/versao/listar_ftp_bpa.php)

Na data de referência deste tutorial, o arquivo indicado era
`BPAMAG0501.exe`.

Se o nome e o endereço FTP ainda corresponderem à versão disponível,
baixe-o com:

``` bash
curl --fail --show-error --location --ftp-pasv \
  --output BPAMAG0501.exe \
  'ftp://arpoador.datasus.gov.br/siasus/BPA/BPAMAG0501.exe'
```

### 1.4. Tabelas do SIA

Consulte a página do SIA/DATASUS e confirme a competência e a revisão
das tabelas:

-   [SIA/DATASUS ---
    tabelas](http://w3.datasus.gov.br/sia/index.php?area=0305)

Na data de referência deste tutorial, o arquivo indicado era
`BDSIA202611a.exe`.

Se o nome e o endereço FTP ainda corresponderem à versão disponível,
execute:

``` bash
curl --fail --show-error --location --ftp-pasv \
  --output BDSIA202611a.exe \
  'ftp://arpoador.datasus.gov.br/siasus/SIA/BDSIA202611a.exe'
```

### 1.5. Conferir os downloads

Verifique se os arquivos foram salvos:

``` bash
ls -lh ~/Downloads/BPA
```

> **Importante:** antes de atualizar uma instalação existente, leia o
> arquivo `LEIAME` correspondente e faça backup do banco de dados do
> BPA. A competência e a revisão das tabelas podem mudar.

## 2. Instalar o Flatpak

Abra o Terminal e execute:

``` bash
sudo apt install flatpak
```

Informe a senha da conta quando solicitado. Os caracteres digitados não
aparecem no Terminal; isso é normal.

Adicione o Flathub como origem de aplicativos:

``` bash
flatpak remote-add --if-not-exists flathub \
  https://dl.flathub.org/repo/flathub.flatpakrepo
```

Se houver erro de permissão, repita o comando com `sudo`:

``` bash
sudo flatpak remote-add --if-not-exists flathub \
  https://dl.flathub.org/repo/flathub.flatpakrepo
```

Se o Flathub ou o aplicativo não aparecer no menu, encerre e inicie
novamente a sessão do sistema.

## 3. Instalar o Bottles

Execute no Terminal:

``` bash
flatpak install flathub com.usebottles.bottles
```

Confirme a instalação quando solicitado.

Para abrir o Bottles pelo Terminal:

``` bash
flatpak run com.usebottles.bottles
```

Também é possível iniciar o aplicativo pelo menu do sistema.

## 4. Criar uma garrafa

Com o Bottles aberto:

1.  Clique em **+** ou em **Create Bottle**.
2.  Informe um nome para a garrafa. Neste tutorial, será utilizado
    `Firebird-BPA`.
3.  Selecione o ambiente **Aplicativo** (*Application*).
4.  Mantenha as demais opções padrão.
5.  Crie a garrafa.

> O nome da garrafa é utilizado no caminho dos arquivos. Se escolher
> outro nome, substitua `Firebird-BPA` nos caminhos apresentados neste
> tutorial.

## 5. Instalar o Firebird

1.  Abra a garrafa criada.
2.  Clique em **Iniciar executável** (*Run Executable*).
3.  Localize e selecione `Firebird-1.5.5.4926-3-Win32.exe` na pasta de
    downloads.
4.  Siga as etapas do instalador e mantenha as opções padrão, salvo
    orientação diferente na documentação oficial.
5.  Aguarde a conclusão.

## 6. Instalar o BPA Magnético

Instale o BPA na **mesma garrafa** utilizada para o Firebird:

1.  Abra a garrafa `Firebird-BPA`.
2.  Clique em **Iniciar executável**.
3.  Selecione `BPAMAG0501.exe`.
4.  Siga as etapas de instalação ou extração até concluir.

## 7. Executar as tabelas do SIA

O arquivo de tabelas do SIA deve ser executado dentro do ambiente do
Bottles.

### 7.1. Copiar o arquivo para a pasta do BPA

O caminho padrão da garrafa no Linux é:

``` text
~/.var/app/com.usebottles.bottles/data/bottles/bottles/Firebird-BPA/drive_c/Program Files (x86)/Datasus/BPA/
```

Para abrir a pasta:

1.  Abra o gerenciador de arquivos.
2.  Pressione `Ctrl + L`.
3.  Cole o caminho acima e pressione `Enter`.
4.  Se não visualizar a pasta `.var`, pressione `Ctrl + H` para exibir
    arquivos ocultos.
5.  Copie `BDSIA202611a.exe` de `~/Downloads/BPA` para a pasta
    `Datasus/BPA`.

Se o nome da garrafa ou o diretório de instalação for diferente, ajuste
o caminho.

### 7.2. Executar o arquivo

1.  Abra o Bottles e entre na garrafa do BPA.
2.  Clique em **Iniciar executável**.
3.  Selecione `BDSIA202611a.exe` na pasta `Datasus/BPA`.
4.  Siga as instruções apresentadas.
5.  Consulte o `LEIAME` do pacote para concluir a importação ou
    atualização das tabelas.

> Faça backup do banco BPA antes de atualizar as tabelas. Confirme
> também se o arquivo corresponde à competência desejada.

## 8. Executar o BPA Magnético

Abra a garrafa no Bottles e procure o BPA Magnético na lista de
programas.

Se o programa não estiver listado:

1.  Clique em **Iniciar executável**.
2.  Localize `bpamag.exe` na pasta de instalação do BPA.
3.  Selecione o arquivo para iniciar o sistema.

O caminho Windows padrão dentro da garrafa é:

``` text
C:\Program Files (x86)\Datasus\BPA\bpamag.exe
```

O caminho pode variar conforme as opções escolhidas durante a
instalação.

## 9. Solução de problemas

### Janela de seleção de idioma em branco ou congelamento

Foi observado um travamento nessa etapa durante uma tentativa de
instalação. A causa não foi confirmada e, portanto, não há uma correção
garantida.

Se o problema ocorrer:

1.  Evite pressionar `Enter` repetidamente enquanto a janela estiver em
    branco ou congelada.
2.  Encerre a execução e verifique se o instalador foi baixado
    corretamente.
3.  Como tentativa de diagnóstico, crie uma nova garrafa do tipo
    **Aplicativo**.
4.  Selecione o runner Soda (por exemplo, `soda-11.0-10`), caso esteja
    disponível.
5.  Execute o instalador a partir de uma pasta local, como
    `~/Downloads`, em vez de executá-lo diretamente de uma janela de
    seleção de arquivos do sistema.
6.  Se o problema persistir, registre a versão do Bottles, o runner
    utilizado e o log da execução.

**Observação:** a tentativa com o runner Soda foi sugerida como
diagnóstico, mas não foi confirmada como solução. Não há garantia de que
resolva o travamento.

Avisos visuais do GTK, isoladamente, não comprovam a causa do
congelamento. Dê preferência à análise das mensagens de erro
relacionadas à execução do instalador.

## 10. Checklist

Antes de considerar a instalação concluída, confira:

-   [ ] Flatpak instalado.
-   [ ] Bottles instalado e abrindo normalmente.
-   [ ] Garrafa do tipo **Aplicativo** criada.
-   [ ] Firebird instalado na garrafa.
-   [ ] BPA Magnético instalado na mesma garrafa.
-   [ ] Arquivo de tabelas do SIA conferido e executado conforme o
    `LEIAME`.
-   [ ] BPA Magnético iniciando corretamente.
-   [ ] Backup do banco realizado antes de atualizações.

## Referências

-   [SIA/DATASUS ---
    versões](https://sia.datasus.gov.br/versao/versao.php)
-   [BPA --- arquivos
    disponíveis](https://sia.datasus.gov.br/versao/listar_ftp_bpa.php)
-   [SIA/DATASUS ---
    tabelas](http://w3.datasus.gov.br/sia/index.php?area=0305)
-   [Bottles ---
    Flathub](https://flathub.org/apps/com.usebottles.bottles)

------------------------------------------------------------------------

**Última revisão:** 11/12/2026

Este é um guia comunitário. Consulte as páginas e os arquivos oficiais
do DATASUS para confirmar versões, requisitos e procedimentos
atualizados.
