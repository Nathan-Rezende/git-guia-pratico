
# 07 - Issues e Organizacao de Tarefas

## 1. Introdução

GitHub Issues é um recurso utilizado para registrar, organizar e acompanhar tarefas relacionadas a um repositório.

As Issues permitem documentar problemas, melhorias, sugestões e novas funcionalidades, facilitando o planejamento do trabalho.

## 2. O que são Issues?

Uma Issue representa uma tarefa ou discussão registrada dentro de um repositório GitHub.

Ela pode ser utilizada para:

- Registrar problemas encontrados;
- Planejar melhorias;
- Solicitar novas funcionalidades;
- Organizar atividades de desenvolvimento;
- Acompanhar o andamento de tarefas.

## 3. Estrutura de uma Issue

Uma Issue normalmente possui os seguintes elementos:

- **Título:** resumo da tarefa ou problema.
- **Descrição:** explicação detalhada do que precisa ser realizado.
- **Responsável:** pessoa encarregada da atividade, quando definida.
- **Labels:** categorias utilizadas para organizar as tarefas.
- **Status:** indicação de que a tarefa está aberta ou concluída.

## 4. Criando uma Issue

Para criar uma Issue utilizando o GitHub:

1. Acesse o repositório desejado.
2. Abra a aba Issues.
3. Clique em New issue.
4. Escolha Open a blank issue, caso exista uma seleção de modelos.
5. Informe um título descritivo.
6. Escreva a descrição da tarefa.
7. Clique em Submit new issue.

Após a criação, o GitHub disponibiliza um número de identificação e um endereço próprio para a Issue.

## 5. Labels

Labels são etiquetas utilizadas para categorizar Issues e facilitar sua organização.

Alguns exemplos de categorias:

- `documentation`: alterações na documentação;
- `bug`: problemas que precisam ser corrigidos;
- `enhancement`: melhorias ou funcionalidades;
- `question`: dúvidas relacionadas ao projeto.

As labels podem ser personalizadas conforme as necessidades do repositório.

## 6. Vinculando Issues a Pull Requests

As Issues podem ser relacionadas a Pull Requests para manter uma ligação entre a tarefa planejada e sua implementação.

Uma maneira de realizar essa associação é utilizar palavras-chave na descrição da Pull Request.

Exemplo:

```text
Closes #1
```

A palavra-chave `Closes`, acompanhada do número da Issue, permite que ela seja fechada automaticamente quando a Pull Request for integrada à branch padrão.

Outras palavras-chave incluem:

- `Fixes`
- `Resolves`

## 7. Boas práticas

- Utilizar títulos objetivos;
- Descrever claramente o problema ou a melhoria;
- Dividir tarefas grandes em atividades menores;
- Utilizar labels para organizar as atividades;
- Evitar criar Issues duplicadas;
- Vincular as alterações às Issues correspondentes;
- Atualizar o andamento das tarefas.

## 8. Benefícios das Issues

- Melhor organização do projeto;
- Acompanhamento das atividades;
- Comunicação entre colaboradores;
- Registro de melhorias e problemas;
- Integração com Pull Requests;
- Maior transparência durante o desenvolvimento.

## 9. Conclusão

GitHub Issues é uma ferramenta importante para organizar tarefas e acompanhar a evolução de projetos.

Quando utilizadas em conjunto com branches e Pull Requests, permitem estabelecer um fluxo de trabalho mais organizado e colaborativo.

## Referências

- [GitHub Docs - Sobre Issues](https://docs.github.com/pt/issues/tracking-your-work-with-issues/learning-about-issues/about-issues)
- [GitHub Docs - Criando uma Issue](https://docs.github.com/pt/issues/tracking-your-work-with-issues/using-issues/creating-an-issue)
- [GitHub Docs - Vinculando uma Pull Request a uma Issue](https://docs.github.com/pt/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue)
