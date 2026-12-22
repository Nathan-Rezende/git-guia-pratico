
# 04 - Commits e Conventional Commits

## 1. Introdução

Os commits são registros das alterações realizadas em um repositório Git.

Eles permitem acompanhar a evolução de um projeto, identificar modificações e recuperar versões anteriores dos arquivos.

Para manter um histórico organizado e compreensível, é importante utilizar mensagens de commit claras e padronizadas.

## 2. O que é Conventional Commits?

Conventional Commits é uma convenção que estabelece um padrão para escrever mensagens de commit.

Seu objetivo é tornar o histórico de alterações mais organizado e facilitar a identificação da finalidade de cada modificação.

A estrutura básica é:

```text
<tipo>[escopo opcional]: <descrição>

[corpo opcional]

[rodapé opcional]
```

### Elementos da mensagem

- Tipo: identifica a natureza da alteração.
- Escopo: indica a parte do projeto afetada pela modificação. É opcional.
- Descrição: apresenta um resumo da alteração.
- Corpo: fornece informações adicionais sobre a modificação. É opcional.
- Rodapé: pode apresentar informações complementares, como referências a Issues ou alterações incompatíveis. É opcional.

## 3. Principais tipos de commit

A especificação permite diferentes tipos de commit. Alguns dos mais utilizados são:

| Tipo | Finalidade |
|---|---|
| feat | Adicionar uma funcionalidade |
| fix | Corrigir um problema |
| docs | Modificar documentação |
| style | Alterar formatação sem modificar o comportamento |
| refactor | Reestruturar código sem alterar seu comportamento externo |
| test | Adicionar ou modificar testes |
| chore | Realizar tarefas de manutenção |
| build | Modificar processos de build ou dependências |
| ci | Modificar configurações de integração contínua |
| perf | Melhorar o desempenho |

É importante destacar que `feat` e `fix` possuem significados específicos na especificação oficial. Os demais são convenções adicionais amplamente utilizadas pelas equipes.

## 4. Exemplos de mensagens

### Adição de uma funcionalidade

```bash
git commit -m "feat: adiciona sistema de autenticacao"
```

### Correção de um problema

```bash
git commit -m "fix: corrige validacao de usuario"
```

### Alteração na documentação

```bash
git commit -m "docs: adiciona guia de comandos Git"
```

### Refatoração

```bash
git commit -m "refactor: simplifica estrutura do projeto"
```

### Adição de testes

```bash
git commit -m "test: adiciona testes de autenticacao"
```

## 5. Utilizando escopos

O escopo é um elemento opcional utilizado para identificar a parte do projeto afetada pela alteração.

Exemplo:

```bash
git commit -m "docs(readme): atualiza instrucoes do projeto"
```

Nesse exemplo:

- docs: identifica uma alteração na documentação.
- readme: indica o arquivo ou área afetada.
- atualiza instrucoes do projeto: descreve a alteração.

## 6. Corpo e rodapé do commit

Mensagens maiores podem utilizar um corpo para explicar o contexto e os motivos da alteração.

Exemplo:

```text
docs: atualiza guia de instalacao

Adiciona instrucoes para instalacao do Git
em diferentes sistemas operacionais.

Refs: #2
```

O corpo deve ser separado da descrição por uma linha em branco.

Os rodapés também podem ser utilizados para registrar referências a tarefas ou alterações importantes.

## 7. Breaking Changes

Uma Breaking Change representa uma alteração que quebra a compatibilidade com versões anteriores de uma API ou interface.

A especificação permite indicar esse tipo de mudança de duas maneiras.

Utilizando o símbolo `!`:

```text
feat!: remove suporte ao formato antigo
```

Ou utilizando o rodapé:

```text
feat: atualiza formato de configuracao

BREAKING CHANGE: o formato anterior deixou
de ser aceito.
```

Uma alteração incompatível pode acompanhar qualquer tipo de commit.

## 8. Boas práticas

- Utilizar mensagens curtas e objetivas;
- Descrever a finalidade da alteração;
- Manter um padrão consistente;
- Evitar reunir alterações sem relação no mesmo commit;
- Revisar as modificações antes de registrá-las;
- Utilizar escopos quando ajudarem a identificar a área modificada.

## 9. Benefícios do Conventional Commits

A utilização dessa convenção oferece algumas vantagens:

- Facilita a leitura do histórico;
- Melhora a comunicação entre desenvolvedores;
- Permite identificar rapidamente o tipo de alteração;
- Facilita a geração automatizada de changelogs;
- Pode auxiliar na automação do versionamento semântico.

## 10. Conclusão

Os commits são fundamentais para registrar a evolução de um projeto utilizando Git.

A convenção Conventional Commits complementa esse processo ao estabelecer uma estrutura padronizada para as mensagens, tornando o histórico mais organizado e compreensível.

## Referências

- [Conventional Commits - Especificação oficial](https://www.conventionalcommits.org/pt-br/v1.0.0/)
- [Pro Git - Noções básicas sobre Git](https://git-scm.com/book/pt-br/v2/Fundamentos-de-Git)
