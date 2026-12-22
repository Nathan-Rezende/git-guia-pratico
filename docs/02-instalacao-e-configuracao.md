
# 02 - Instalação e Configuração do Git

## 1. Introdução

Antes de utilizar o Git em um projeto, é necessário instalar a ferramenta e realizar algumas configurações iniciais.

Essas configurações permitem identificar o autor dos commits e definir preferências para o funcionamento do Git.

## 2. Instalação do Git

O Git está disponível para diferentes sistemas operacionais, como Linux, Windows e macOS.

### 2.1 Linux (Ubuntu, Debian e Linux Mint)

Em distribuições baseadas em Debian, a instalação pode ser realizada utilizando o gerenciador de pacotes APT.

Atualize a lista de pacotes:

```bash
sudo apt update
```

Instale o Git:

```bash
sudo apt install git
```

### 2.2 Windows

No Windows, a instalação pode ser realizada por meio do instalador oficial disponibilizado no site do Git:

https://git-scm.com/install/

O Git para Windows também disponibiliza o Git Bash, um terminal que permite executar comandos Git.

### 2.3 macOS

No macOS, uma das opções é instalar as ferramentas de linha de comando do Xcode:

```bash
xcode-select --install
```

Outra alternativa é utilizar um gerenciador de pacotes, como o Homebrew.

## 3. Verificando a instalação

Após instalar o Git, é importante verificar se ele está disponível no terminal.

Execute:

```bash
git --version
```

O comando deverá apresentar a versão instalada do Git.

Exemplo de saída:

```text
git version 2.x.x
```

## 4. Configuração inicial

Após a instalação, é necessário configurar a identidade do desenvolvedor.

O Git utiliza o nome e o endereço de e-mail configurados para identificar o autor e o responsável pelos commits.

### 4.1 Configurando o nome

```bash
git config --global user.name "Seu Nome"
```

### 4.2 Configurando o e-mail

```bash
git config --global user.email "seu-email@example.com"
```

A opção `--global` faz com que essas configurações sejam utilizadas em todos os repositórios do usuário naquele computador.

É possível configurar identidades diferentes para projetos específicos utilizando configurações locais.

## 5. Configurando a branch padrão

Também é possível definir o nome padrão da branch inicial dos novos repositórios.

Para utilizar `main`, execute:

```bash
git config --global init.defaultBranch main
```

Essa configuração será aplicada aos próximos repositórios inicializados com `git init`.

## 6. Verificando as configurações

Para visualizar as configurações registradas, utilize:

```bash
git config --list
```

Também é possível consultar informações específicas:

```bash
git config user.name
git config user.email
```

Para identificar a origem das configurações:

```bash
git config --list --show-origin
```

## 7. Níveis de configuração

O Git possui três níveis principais de configuração:

- **System:** configurações aplicadas a todos os usuários do sistema.
- **Global:** configurações aplicadas ao usuário atual, em seus diferentes repositórios.
- **Local:** configurações específicas de um único repositório.

Quando existem configurações conflitantes, os valores locais prevalecem sobre os globais, que prevalecem sobre os valores do sistema.

## 8. Resolução de problemas comuns

### Git não encontrado no terminal

Caso o terminal apresente uma mensagem indicando que o comando Git não foi encontrado, verifique se a ferramenta está instalada corretamente.

No Linux Mint, tente:

```bash
sudo apt install git
```

### Identidade do usuário não configurada

Se o Git apresentar um erro solicitando nome ou e-mail durante a criação de um commit, configure os dados utilizando:

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu-email@example.com"
```

### Verificar configurações incorretas

Para consultar os valores registrados:

```bash
git config --list
```

Caso necessário, execute novamente os comandos de configuração com os valores corretos.

## 9. Conclusão

A instalação e configuração inicial são etapas fundamentais para começar a utilizar o Git.

Com a ferramenta instalada e a identidade configurada, o desenvolvedor está preparado para criar repositórios, acompanhar alterações e registrar commits.

## Referências

- [Documentação oficial do Git](https://git-scm.com/doc)
- [Pro Git - Configuração inicial](https://git-scm.com/book/pt-br/v2/Primeiros-Passos-Configuração-inicial-do-Git)
