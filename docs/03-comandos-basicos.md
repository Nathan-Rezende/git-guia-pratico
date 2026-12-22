
# 03 - Comandos Básicos do Git

## 1. Introdução

O Git disponibiliza diversos comandos para controlar as alterações realizadas em um projeto.

Conhecer os comandos fundamentais é essencial para organizar o histórico de desenvolvimento e acompanhar as modificações dos arquivos.

## 2. git init

O comando `git init` inicializa um novo repositório Git no diretório atual.

```bash
git init
```

Após sua execução, o Git cria um diretório oculto chamado `.git`, responsável por armazenar os dados e o histórico do repositório.

**Quando utilizar:** ao iniciar o versionamento de um projeto que ainda não possui um repositório Git.

## 3. git status

O comando `git status` apresenta o estado atual do repositório.

```bash
git status
```

Ele permite identificar:

- Arquivos modificados;
- Arquivos ainda não rastreados;
- Alterações preparadas para commit;
- Situação da branch atual.

**Quando utilizar:** durante o desenvolvimento, para verificar quais alterações precisam ser registradas.

## 4. git add

O comando `git add` adiciona alterações à Staging Area, preparando-as para o próximo commit.

Para adicionar um arquivo específico:

```bash
git add README.md
```

Para adicionar todos os arquivos modificados e não rastreados do diretório atual:

```bash
git add .
```

**Quando utilizar:** depois de modificar ou criar arquivos que deverão fazer parte do próximo commit.

## 5. git commit

O comando `git commit` registra as alterações que foram preparadas na Staging Area.

```bash
git commit -m "docs: atualiza documentação"
```

A opção `-m` permite informar uma mensagem para identificar a alteração realizada.

Boas mensagens de commit devem ser claras e representar o objetivo da modificação.

**Quando utilizar:** após adicionar à Staging Area as alterações que devem ser registradas no histórico.

## 6. git log

O comando `git log` apresenta o histórico de commits do repositório.

```bash
git log
```

Para visualizar o histórico em formato resumido:

```bash
git log --oneline
```

Esse formato apresenta cada commit em uma única linha, mostrando seu identificador e sua mensagem.

**Quando utilizar:** para consultar alterações anteriores e acompanhar a evolução do projeto.

## 7. git diff

O comando `git diff` permite comparar alterações realizadas nos arquivos.

Para visualizar modificações que ainda não foram adicionadas à Staging Area:

```bash
git diff
```

Para visualizar alterações que já foram adicionadas à Staging Area, mas ainda não foram registradas em um commit:

```bash
git diff --staged
```

O comando permite verificar exatamente o que foi alterado antes de registrar um commit.

**Quando utilizar:** durante a revisão das modificações, antes de preparar ou registrar alterações.

## 8. Entendendo o fluxo básico

O desenvolvimento utilizando Git normalmente envolve três áreas principais:

1. Working Directory: local onde os arquivos são criados e modificados.
2. Staging Area: área que recebe as alterações selecionadas para o próximo commit.
3. Repository: local onde o histórico de commits é armazenado.

Um fluxo básico pode ser representado pelos seguintes comandos:

```bash
git status
git add .
git diff --staged
git commit -m "docs: atualiza documentação"
git log --oneline
```

Cada comando possui uma responsabilidade específica dentro do processo de versionamento.

## 9. Boas práticas

- Verificar o estado do repositório antes de realizar commits;
- Adicionar somente as alterações que devem ser registradas;
- Revisar as modificações antes de criar um commit;
- Utilizar mensagens claras e descritivas;
- Realizar commits pequenos e organizados.

## 10. Conclusão

Os comandos básicos do Git formam a base do controle de versão.

Com eles, é possível inicializar repositórios, acompanhar modificações, preparar arquivos, registrar commits e consultar o histórico de desenvolvimento.

O domínio desses comandos facilita a utilização de recursos mais avançados, como branches, merges e repositórios remotos.

## Referências

- [Documentação oficial do Git](https://git-scm.com/docs)
- [Pro Git - Fundamentos do Git](https://git-scm.com/book/pt-br/v2/Fundamentos-de-Git)
