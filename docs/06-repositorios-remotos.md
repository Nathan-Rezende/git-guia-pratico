
# 06 - Repositorios Remotos

## 1. Introdução

Os repositórios remotos permitem compartilhar projetos Git e sincronizar alterações entre diferentes computadores e desenvolvedores.

Uma das plataformas mais utilizadas para hospedar repositórios Git é o GitHub.

Enquanto o repositório local armazena os dados na máquina do desenvolvedor, o remoto disponibiliza uma versão hospedada em um servidor.

## 2. O que é um repositório remoto?

Um repositório remoto é uma referência a outro repositório Git, geralmente hospedado em uma plataforma como GitHub, GitLab ou Bitbucket.

Ele permite:

- Compartilhar projetos;
- Enviar alterações;
- Obter atualizações de outros desenvolvedores;
- Trabalhar colaborativamente;
- Manter uma cópia do projeto hospedada remotamente.

## 3. Configurando um repositório remoto

Para conectar um repositório local a um repositório remoto, utilizamos o comando `git remote add`.

Sua estrutura é:

```bash
git remote add nome URL
```

Um exemplo utilizando o GitHub:

```bash
git remote add origin https://github.com/usuario/guia-pratico-git.git
```

O nome `origin` é uma convenção bastante utilizada para identificar o repositório remoto principal.

### 3.1 Verificando os repositórios remotos

Para visualizar os endereços configurados:

```bash
git remote -v
```

O comando apresenta os endereços utilizados para operações de busca e envio.

## 4. Clonando repositórios

O comando `git clone` cria uma cópia local de um repositório remoto.

Exemplo:

```bash
git clone https://github.com/usuario/repositorio.git
```

Durante a clonagem, o Git baixa os arquivos e o histórico do projeto.

O repositório remoto de origem também é configurado automaticamente com o nome `origin`.

## 5. Enviando alterações com git push

O comando `git push` envia commits do repositório local para o remoto.

Exemplo:

```bash
git push origin main
```

Nesse comando:

- `origin` identifica o repositório remoto;
- `main` identifica a branch que será enviada.

### 5.1 Configurando o upstream

Para configurar a branch local para acompanhar a branch remota, utilizamos:

```bash
git push -u origin main
```

Após essa configuração, em operações futuras na mesma branch, geralmente será possível utilizar apenas:

```bash
git push
```

## 6. Buscando atualizações com git fetch

O comando `git fetch` busca informações e alterações disponíveis no repositório remoto.

```bash
git fetch origin
```

Esse comando atualiza as referências das branches remotas sem integrar automaticamente as alterações à branch local atual.

É útil para verificar o que outros desenvolvedores enviaram antes de decidir como integrar as modificações.

Para visualizar as branches remotas:

```bash
git branch -r
```

## 7. Sincronizando alterações com git pull

O comando `git pull` busca alterações do repositório remoto e as integra à branch local atual.

```bash
git pull origin main
```

Quando a branch local está configurada para acompanhar sua correspondente remota, também podemos utilizar:

```bash
git pull
```

Normalmente, a integração ocorre por meio de merge, mas o comportamento pode ser configurado para utilizar rebase.

## 8. Diferença entre fetch e pull

Embora sejam comandos relacionados, eles possuem comportamentos diferentes.

| Característica | git fetch | git pull |
|---|---|---|
| Busca atualizações | Sim | Sim |
| Atualiza referências remotas | Sim | Sim |
| Integra alterações à branch atual | Não | Sim |
| Permite revisar antes da integração | Sim | Não necessariamente |

Uma prática interessante é utilizar `git fetch` para verificar as atualizações disponíveis antes de decidir pela integração.

## 9. Protocolos de conexão

Existem diferentes formas de conectar um repositório local ao GitHub.

### HTTPS

Exemplo:

```text
https://github.com/usuario/repositorio.git
```

A autenticação é realizada por meio dos mecanismos de autenticação disponíveis para o GitHub, como gerenciadores de credenciais ou tokens.

### SSH

Exemplo:

```text
git@github.com:usuario/repositorio.git
```

O protocolo SSH utiliza chaves criptográficas para autenticar o desenvolvedor.

É necessário configurar uma chave SSH e adicionar sua chave pública à conta do GitHub.

## 10. Boas práticas

- Verificar o estado do repositório antes de enviar alterações;
- Sincronizar o projeto regularmente;
- Utilizar `git fetch` para analisar atualizações remotas;
- Evitar sobrescrever alterações de outros desenvolvedores;
- Manter as branches locais e remotas organizadas;
- Não compartilhar tokens ou chaves privadas.

## 11. Conclusão

Os repositórios remotos são fundamentais para o desenvolvimento colaborativo utilizando Git.

Comandos como push, pull e fetch permitem compartilhar e sincronizar alterações entre diferentes ambientes de desenvolvimento.

Compreender suas diferenças ajuda a manter o histórico organizado e reduz problemas durante a colaboração.

## Referências

- [GitHub Docs - Gerenciando repositórios remotos](https://docs.github.com/pt/get-started/git-basics/managing-remote-repositories)
- [Pro Git - Trabalhando com Remotos](https://git-scm.com/book/pt-br/v2/Fundamentos-de-Git-Trabalhando-com-Remotos)
- [Git Documentation - git push](https://git-scm.com/docs/git-push)
- [Git Documentation - git fetch](https://git-scm.com/docs/git-fetch)
- [Git Documentation - git pull](https://git-scm.com/docs/git-pull)



## 12. Exemplo prático de sincronização

Imagine que outro colaborador realizou uma alteração no repositório remoto e enviou um novo commit para a branch `main`.

Para atualizar o repositório local, podemos seguir estas etapas.

### 12.1 Buscando atualizações

```bash
git fetch origin
```

O comando consulta o repositório remoto e atualiza as referências das branches remotas.

### 12.2 Verificando alterações disponíveis

```bash
git branch -r
```

Para visualizar commits presentes no remoto, mas ainda ausentes na branch local:

```bash
git log --oneline main..origin/main
```

Também podemos comparar os arquivos:

```bash
git diff main origin/main
```

### 12.3 Integrando as alterações

Após analisar as modificações, podemos integrá-las:

```bash
git merge origin/main
```

Esse comando integra as alterações da referência remota à branch local atual.

### 12.4 Utilizando git pull

Uma alternativa para buscar e integrar as alterações em uma única operação é:

```bash
git pull origin main
```

Esse comando combina a busca de atualizações com a integração à branch atual.

### 12.5 Resumo do processo

```text
git fetch origin
       |
       v
Verificar alterações remotas
       |
       v
Analisar diferenças
       |
       v
Integrar com git merge
```

Outra possibilidade é utilizar diretamente o git pull, que realiza a busca e a integração.

Esse fluxo permite acompanhar as atualizações remotas antes de incorporá-las ao desenvolvimento local.
