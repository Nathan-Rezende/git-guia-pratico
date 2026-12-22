
# 09 - Problemas Comuns no Git

## 1. Introdução
Status do documento: Revisado na branch de documentação.

Status do documento: Revisado diretamente na branch principal

Durante a utilização do Git, alguns problemas podem ocorrer devido a configurações incorretas, conflitos de integração ou dificuldades durante a sincronização dos repositórios.

Esta documentação apresenta situações comuns e possíveis soluções.

## 2. Git não reconhecido pelo terminal

### Problema

O terminal apresenta uma mensagem informando que o comando Git não foi encontrado.

### Solução

Verifique se o Git está instalado:

```bash
git --version
```

No Linux Mint, caso não esteja instalado:

```bash
sudo apt update
sudo apt install git
```

## 3. Erro de identidade não configurada

### Problema

O Git não consegue identificar o autor de um commit.

### Solução

Configure o nome e o e-mail:

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu-email@example.com"
```

## 4. Erro ao realizar push

### Problema

O Git apresenta uma mensagem indicando que algumas referências não puderam ser enviadas.

Isso pode ocorrer quando o repositório remoto possui commits que ainda não estão presentes na branch local.

### Solução

Busque as atualizações:

```bash
git fetch origin
```

Verifique as diferenças e integre as alterações:

```bash
git pull
```

Depois, tente enviar novamente:

```bash
git push
```

A integração deve ser realizada somente depois de verificar que as alterações remotas podem ser incorporadas com segurança.

## 5. Arquivos não aparecem no commit

### Problema

Um arquivo modificado não aparece no próximo commit.

### Solução

Verifique o estado do repositório:

```bash
git status
```

Adicione o arquivo à Staging Area:

```bash
git add nome-do-arquivo
```

Confira as alterações preparadas:

```bash
git diff --staged
```

## 6. Conflitos de Merge

### Problema

O Git não consegue integrar automaticamente alterações realizadas em duas branches.

Isso pode acontecer quando diferentes branches modificam a mesma região de um arquivo.

### Identificando o conflito

Durante uma tentativa de merge, o Git informa quais arquivos apresentam conflitos.

Para consultar:

```bash
git status
```

### Marcadores de conflito

O arquivo pode apresentar uma estrutura semelhante a:

```text
<<<<<<< HEAD
Alteração da branch atual
=======
Alteração da outra branch
>>>>>>> nome-da-branch
```

### Resolvendo o conflito

1. Abra o arquivo com conflito.
2. Analise as duas versões.
3. Escolha ou combine as alterações.
4. Remova os marcadores de conflito.
5. Adicione o arquivo resolvido à Staging Area.
6. Finalize o merge.

Comandos:

```bash
git add nome-do-arquivo
git commit
```

## 7. Cancelando uma tentativa de merge

Caso seja necessário desistir de uma integração que ainda não foi concluída:

```bash
git merge --abort
```

Esse comando tenta retornar ao estado anterior ao início do merge.

Deve ser utilizado enquanto o merge ainda estiver em andamento.

## 8. Boas práticas

- Verificar o estado do repositório antes de realizar operações;
- Sincronizar alterações regularmente;
- Revisar arquivos antes dos commits;
- Evitar sobrescrever alterações de outros desenvolvedores;
- Manter mensagens de commit descritivas;
- Resolver conflitos analisando as modificações envolvidas.

## 9. Conclusão

Conhecer os problemas comuns do Git facilita a manutenção e a organização de projetos.

A identificação e resolução de conflitos são especialmente importantes para o trabalho colaborativo, pois permitem integrar alterações realizadas em diferentes branches.

## Referências

- [Documentação oficial do Git](https://git-scm.com/docs)
- [Pro Git - Resolvendo conflitos](https://git-scm.com/book/pt-br/v2)
- [GitHub Docs - Sobre conflitos de merge](https://docs.github.com/pt/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts/about-merge-conflicts)

