
# 05 - Branches e Merges

## 1. Introdução

Branches e merges são recursos fundamentais do Git que permitem organizar o desenvolvimento de projetos e integrar alterações realizadas em diferentes linhas de trabalho.

Esses recursos são especialmente importantes em equipes de desenvolvimento, nas quais diferentes funcionalidades podem ser implementadas simultaneamente.

## 2. O que são Branches?

Uma branch, também conhecida como ramificação, representa uma linha independente de desenvolvimento dentro de um repositório Git.

A branch principal costuma ser chamada de `main`.

Ao criar uma nova branch, o desenvolvedor pode trabalhar em alterações específicas sem modificar diretamente a linha principal do projeto.

### 2.1 Benefícios das Branches

- Permitem desenvolver funcionalidades separadamente;
- Facilitam a organização do trabalho;
- Reduzem alterações diretas na branch principal;
- Permitem que diferentes desenvolvedores trabalhem simultaneamente;
- Facilitam revisões antes da integração das alterações.

## 3. Principais comandos de Branch

### 3.1 Listar branches

O comando `git branch` apresenta as branches locais existentes.

```bash
git branch
```

A branch atual é identificada pelo símbolo `*`.

### 3.2 Criar uma branch

Para criar uma nova branch sem mudar de contexto:

```bash
git branch nome-da-branch
```

### 3.3 Alternar entre branches

O comando `git switch` permite mudar para outra branch.

```bash
git switch nome-da-branch
```

### 3.4 Criar e alternar para uma branch

É possível realizar as duas operações utilizando um único comando:

```bash
git switch -c nome-da-branch
```

### 3.5 Excluir uma branch

Para excluir uma branch local que já foi integrada:

```bash
git branch -d nome-da-branch
```

## 4. Boas práticas de nomenclatura

É recomendável utilizar nomes que indiquem o objetivo da branch.

Exemplos:

- `feature/autenticacao`
- `fix/validacao-email`
- `docs/atualizacao-readme`
- `refactor/estrutura-projeto`

Uma nomenclatura consistente facilita a identificação das tarefas realizadas no repositório.

## 5. O que é Merge?

Merge é o processo utilizado para integrar alterações de uma branch em outra.

Por exemplo, após concluir uma documentação em uma branch separada, podemos integrar suas alterações à branch principal.

### 5.1 Realizando um Merge

Primeiro, devemos acessar a branch que receberá as alterações:

```bash
git switch main
```

Depois, executamos o merge:

```bash
git merge nome-da-branch
```

Nesse exemplo, as alterações da branch indicada serão integradas à `main`.

### 5.2 Tipos de integração

O Git pode realizar a integração de diferentes maneiras.

**Fast-forward:** ocorre quando a branch de destino não possui novos commits divergentes desde a criação da outra branch. O Git simplesmente avança a referência da branch de destino.

**Three-way merge:** ocorre quando as duas linhas de desenvolvimento possuem históricos divergentes. O Git utiliza um ancestral comum e os commits das duas branches para integrar as alterações.

## 6. Conflitos de Merge

Um conflito acontece quando o Git não consegue combinar automaticamente determinadas alterações.

Isso pode ocorrer, por exemplo, quando duas branches modificam a mesma região de um arquivo de maneiras incompatíveis.

Durante a resolução, o Git pode apresentar marcadores como:

```text
<<<<<<< HEAD
Alteração presente na branch atual
=======
Alteração da outra branch
>>>>>>> nome-da-branch
```

Para resolver o conflito, é necessário:

1. Identificar as alterações envolvidas;
2. Editar o arquivo e definir o conteúdo correto;
3. Remover os marcadores de conflito;
4. Adicionar o arquivo resolvido à Staging Area;
5. Finalizar a integração.

Depois da correção:

```bash
git add nome-do-arquivo
git commit
```

A resolução de conflitos será demonstrada na prática em uma etapa específica deste projeto.

## 7. Fluxo de trabalho utilizando Branches

Um fluxo simples de desenvolvimento pode seguir estas etapas:

```bash
# Criar uma branch
git switch -c docs/nova-documentacao

# Realizar alterações nos arquivos

# Adicionar alterações
git add .

# Registrar um commit
git commit -m "docs: adiciona nova documentacao"

# Voltar para a branch principal
git switch main

# Integrar alterações
git merge docs/nova-documentacao
```

## 8. Boas práticas

- Evitar desenvolver funcionalidades diretamente na branch principal;
- Criar branches específicas para cada tarefa;
- Utilizar nomes claros e descritivos;
- Manter as branches atualizadas;
- Revisar as alterações antes da integração;
- Excluir branches locais que não são mais necessárias após a integração.

## 9. Conclusão

Branches permitem organizar o desenvolvimento independente de alterações, enquanto merges possibilitam integrar essas modificações em uma única linha de desenvolvimento.

O domínio desses recursos é essencial para utilizar Git em projetos colaborativos.

## Referências

- [Documentação oficial do Git - Branching](https://git-scm.com/book/pt-br/v2/Ramifica%C3%A7%C3%B5es-no-Git-Branches-em-poucas-palavras)
- [Documentação oficial do Git - git switch](https://git-scm.com/docs/git-switch)
- [Documentação oficial do Git - git merge](https://git-scm.com/docs/git-merge)

