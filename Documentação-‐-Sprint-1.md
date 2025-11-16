# Projeto CAMAAR

**Escopo**: Implementar um sistema web para importação de dados acadêmicos (turmas, participantes), criação e envio de formulários de avaliação e coleta/exportação de resultados.

# Sprint 1
**Escopo**: O foco desta sprint é o planejamento e a especificação, não a implementação. O objetivo é entregar a modelagem ER do sistema (na entrega 2 da Sprint), as políticas de trabalho (Wiki) e o backlog completo com todas as funcionalidades especificadas como cenários BDD, incluindo a atribuição de pontos de esforço.

## Integrantes

- Guilherme Fornari - 221017023
- João Magno - 232038077
- Pedro Conti - 221039245 
- Rodrigo Rafik - 232009502 

## Papéis no Scrum

### Scrum Master
Responsável: Guilherme Fornari

### Product Owner
Responsável: Pedro Conti

## Política de Branching

Para esta Sprint (e as próximas), seguiremos o fluxo "Branch per Feature":

1. **Branch Principal (Base)**: `main` (no fork do grupo). Ela deve ser mantida limpa e funcional.

2. **Branch de Entrega**: `sprint-1`. Esta branch acumula todas as BDDs da equipe para o PR final.

3. **Branches de Trabalho (individuais)**: Todo trabalho (BDD, feature, fix) deve ser feito em uma branch própria, criada a partir da `main`.

- **Nomenclatura**: tipo/nome-da-tarefa (ex: bdd/login-usuario ou feature/importar-dados).


## Fluxo de PR (Sprint 1):

1. Membro cria `bdd/login-usuario` (a partir da `main`).

2. Membro faz o commit do `.feature`.

3. Membro abre um PR interno (dentro do fork do grupo):

- De: `bdd/login-usuario`

- Para: `sprint-1`

Após todos os PRs serem mergeados na `sprint-1`, um membro abre o PR final para o repositório principal:

De: fornari03/CAMAAR:sprint-1

Para: EngSwCIC/CAMAAR:main

**OBS**: Fizemos mais algumas padronizações para facilitar e melhorar o processo de desenvolvimento. Para mais informações, como nomenclatura de commits, template de pull request, entre outros, acesse o arquivo [CONTRIBUTING.md](https://github.com/fornari03/CAMAAR/blob/main/CONTRIBUTING.md).



# FALTA COLOCAR
- Quais funcionalidades serão desenvolvidas? Quais serão as regras de
negócio para cada funcionalidade?

- Quem ficou responsável por cada funcionalidade?

- Lembre-se de atribuir os pontos para as histórias de usuário para o cálculo da
métrica velocity.