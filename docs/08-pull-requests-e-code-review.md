
# 08 - Pull Requests e Code Review

## 1. Introdução

Pull Requests e Code Reviews são recursos importantes para o desenvolvimento colaborativo utilizando Git e GitHub.

Eles permitem propor alterações, revisar modificações e discutir melhorias antes de integrar o trabalho à branch principal.

## 2. O que é uma Pull Request?

Uma Pull Request (PR) é uma solicitação para integrar alterações de uma branch em outra.

Por meio dela, os colaboradores podem analisar as modificações propostas antes que elas sejam incorporadas ao projeto.

## 3. Principais elementos de uma Pull Request

Uma Pull Request normalmente possui:

- **Título:** identifica resumidamente a alteração.
- **Descrição:** apresenta o contexto e os objetivos da mudança.
- **Branch base:** branch que receberá as alterações.
- **Branch de comparação:** branch que contém as alterações propostas.
- **Commits:** registros das modificações realizadas.
- **Arquivos alterados:** comparação entre os arquivos das branches.
- **Comentários:** espaço para discussões e sugestões.

## 4. Criando uma Pull Request

Para criar uma Pull Request pelo GitHub:

1. Acesse o repositório.
2. Entre na seção Pull requests.
3. Clique em New pull request.
4. Selecione a branch base que receberá as alterações.
5. Selecione a branch de comparação que contém os novos commits.
6. Confira as diferenças entre as branches.
7. Informe o título e a descrição.
8. Clique em Create pull request.

A branch base normalmente é `main`, enquanto a branch de comparação é aquela utilizada durante o desenvolvimento da alteração.

## 5. Descrevendo uma Pull Request

Uma boa descrição deve explicar o motivo da alteração e o que foi modificado.

Exemplo:

```text
Título:
docs: adiciona exemplos de sincronizacao remota

Descrição:

## Contexto
A documentação sobre repositórios remotos precisava
de exemplos práticos para facilitar o entendimento.

## Alterações realizadas
- Adicionados exemplos de git fetch;
- Adicionados exemplos de git pull;
- Explicada a diferença entre os comandos.

## Issue relacionada
Closes #1
```

A palavra-chave `Closes`, acompanhada do número de uma Issue, permite que ela seja fechada automaticamente quando a Pull Request for integrada à branch padrão.

## 6. O que é Code Review?

Code Review é o processo de revisão das alterações propostas por um desenvolvedor.

O objetivo é verificar a qualidade, a clareza e a adequação das modificações antes da integração.

Embora seja frequentemente associado à revisão de código-fonte, também pode ser utilizado na revisão de documentação técnica.

## 7. O que analisar durante uma revisão?

Uma revisão pode considerar:

- Clareza das alterações;
- Organização dos arquivos;
- Qualidade das mensagens de commit;
- Possíveis problemas;
- Consistência da documentação;
- Adequação das alterações aos objetivos da tarefa.

## 8. Como realizar um Code Review no GitHub?

Para revisar uma Pull Request:

1. Acesse a Pull Request.
2. Abra a aba Files changed.
3. Examine os arquivos modificados.
4. Verifique as diferenças apresentadas.
5. Adicione comentários ou sugestões nos trechos relevantes.
6. Envie sua revisão.

O GitHub disponibiliza três decisões principais para uma revisão:

- **Comment:** registra comentários sem aprovar ou solicitar alterações.
- **Approve:** aprova as alterações propostas.
- **Request changes:** solicita modificações antes da aprovação.

## 9. Comentários e sugestões

Os comentários permitem apontar melhorias em trechos específicos de uma alteração.

Exemplo:

```text
Sugestão: adicionar um exemplo de execução
do comando git fetch para facilitar a compreensão
do fluxo de sincronização.
```

Esse tipo de comentário ajuda o autor a identificar oportunidades de melhoria.

## 10. Integrando uma Pull Request

Depois da revisão e das modificações necessárias, a Pull Request poderá ser integrada.

O GitHub disponibiliza diferentes estratégias de merge, como:

- Create a merge commit;
- Squash and merge;
- Rebase and merge.

A estratégia escolhida depende das necessidades e das convenções do projeto.

## 11. Boas práticas

- Criar Pull Requests com objetivos bem definidos;
- Utilizar títulos claros;
- Descrever o contexto das alterações;
- Vincular Issues relacionadas;
- Revisar todos os arquivos modificados;
- Registrar comentários construtivos;
- Resolver os apontamentos antes da integração;
- Evitar Pull Requests com alterações desnecessárias.

## 12. Conclusão

Pull Requests e Code Reviews ajudam a manter a qualidade e a organização de projetos colaborativos.

As Pull Requests permitem propor alterações de maneira controlada, enquanto os Code Reviews possibilitam analisar e discutir as modificações antes de sua integração.

Essas práticas melhoram a comunicação entre desenvolvedores e tornam o processo de desenvolvimento mais organizado.

## Referências

- [GitHub Docs - Criando uma Pull Request](https://docs.github.com/pt/pull-requests/how-tos/create-pull-requests/creating-a-pull-request)
- [GitHub Docs - Revisando Pull Requests](https://docs.github.com/pt/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request)
- [GitHub Docs - Revisões de Pull Request](https://docs.github.com/pt/pull-requests/reference/pull-request-reviews)

