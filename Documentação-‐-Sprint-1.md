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

- Coloca pelo menos um revisor (outro membro) para avaliar o que foi feito e possivelmente sugerir mudanças ou melhorias.

Após todos os PRs serem mergeados na `sprint-1`, um membro abre o PR final para o repositório principal:

- De: fornari03/CAMAAR:sprint-1

- Para: EngSwCIC/CAMAAR:main

**OBS**: Fizemos mais algumas padronizações para facilitar e melhorar o processo de desenvolvimento. Para mais informações, como nomenclatura de commits, template de pull request, entre outros, acesse o arquivo [CONTRIBUTING.md](https://github.com/fornari03/CAMAAR/blob/main/CONTRIBUTING.md).


## Histórias de Usuário e BDDs
| História (Issue)       | Pontos | Responsável pelas escritas dos BDDs | Regras de Negócio (Extraídas dos BDDs) |
|------------------------|--------|--------------------------------------|-----------------------------------------|
Importar dados do SIGAA (#98) | 3 | Guilherme | R1: Se a turma/usuário não existe, deve ser criado no banco. R2: Ao criar um novo usuário, seu status deve ser "pendente". R3: Se a fonte de dados (SIGAA) falhar, nada deve ser criado.
Atualizar base da dados com os dados do SIGAA (#108) | 5 | Guilherme | R1: Se o dado (ex: e-mail) mudou, deve ser atualizado. R2: Se usuário for matriculado em nova turma, criar relacionamento. R3: Usuários/turmas não devem ser duplicados (Idempotência).
Cadastrar usuários do sistema (#100) | 3 | Guilherme | R1: Enviar e-mail de "Definição de Senha" ao criar usuário "pendente". R2: Usuário sem e-mail ou com e-mail inválido deve gerar erro. R3: Não enviar e-mail para usuários já "ativos".
Sistema de definição de senha (#105) | 2 | Guilherme | R1: Link válido leva à página de senha. R2: Senhas devem ser idênticas. R3: Status do usuário muda de "pendente" para "ativo" após sucesso.
| Redefinição de senha (#107) | 2 | Guilherme | R1: Usuário ativo solicita link. R2: Link é enviado ao e-mail cadastrado. R3: Link leva ao sistema em página que permite cadastrar nova senha. |
Autenticação e Ativação de Contas (#104) | 2 | João Magno | R1: Login pode ser feito por email OU matrícula. R2: Usuário "pendente" não pode logar, devendo ser instruído a ativar a conta (via "Esqueci senha"). R3: Admin vê menu "Gerenciamento".
Criar Template de Avaliação (#103) | 8 | João Magno | R1: Formulário deve ser associado a um Template existente. R2: Formulário deve ser associado a pelo menos uma Turma. R3: Formulário deve ter uma data de encerramento.
Criar Formulário de Avaliação (#102) | 8 | João Magno | R1: Formulário deve ser associado a um Template existente. R2: Formulário deve ser associado a pelo menos uma Turma. R3: Formulário deve ter uma data de encerramento.
Responder Formulário (#99) | 3 | João Magno | R1: Participante só pode responder formulários de turmas onde está matriculado. R2: Não é permitido responder o mesmo formulário duas vezes. R3: Não é permitido responder após a data de encerramento.
Gerar Relatório (CSV) (#101) | 3 | João Magno | R1: A exportação de relatório (CSV) só é permitida se o formulário tiver pelo menos uma resposta.
Restringir Gestão por Dept. (#106) | 5 | João Magno | R1: Admin (Coordenador) só deve ver/gerenciar turmas do seu próprio departamento. R2: Tentativa de acesso direto a turmas de outros departamentos deve ser bloqueada.
Visualização de templates (#111) | 2 | Pedro Conti | R1: Usuário logado deve ver os templates que tem. R2: Usuário logado deve ser capaz de editar os templates e deletá-los se quiser.
Edição e deleção de templates (#112) | 8 | Pedro Conti | R1: Usuário logado deve conseguir editar os templates que tem. R2: Usuário logado deve ser capaz de editar (e de deletá-los se quiser).
Visualizar formulários a serem preenchidos (#109) | 3 | Rodrigo Rafik | R1: Cada tipo de usuário deve ser capaz de ver formulários para serem preenchidos.
Visualizar resposta dos formulários (#110) | 3 | Rodrigo Rafik | R1: Garantir que o administrador seja capaz de ver as respostas dos formulários.
Distinção entre formulários de docentes e discentes (#113) | 5 | Rodrigo Rafik | R1: Garantir que os formulários sejam diferentes para docente e discente. R2: Cada tipo de usuário (docente ou discente) só deve ser capaz de ver o tipo de formulário para seu tipo de usuário.
Total de Pontos | 52 |   |  



Os pontos de esforço foram definidos por meio de votação entre todos os membros do grupo.

## Quais funcionalidades serão desenvolvidas e suas regras de negócio

### Gestão de dados do SIGAA

#### O que é:
Admin importa a carga inicial (Turmas, Alunos, etc.) via JSON e sincroniza atualizações futuras (nomes, e-mails) ou desativações.

#### Regra de negócio:
- Apenas Admins podem importar/atualizar dados.
- Matrícula é o identificador único. Dados existentes são atualizados (não duplicados) para garantir idempotência.
- Usuários ou turmas ausentes na fonte de dados são marcados como "desativados".
- Falha na API (SIGAA indisponível) deve ser tratada sem alterar a base de dados.

### Autenticação e Ativação de Contas

#### O que é:
Login para todos os usuários (Admin, Participante) e fluxo de ativação de conta (primeiro acesso) para usuários pré-cadastrados.

#### Regra de negócio:
- Login é feito por email OU matrícula.
- Admins veem o menu "Gerenciamento"; Participantes não.
- Usuários com status "pendente" (pré-cadastrados) não podem logar. Eles devem usar o fluxo de "Esqueci minha senha" para ativar a conta e definir sua senha.

### Gestão de Avaliações (Admin)

#### O que é:
Admin cria Templates (modelos de formulários) e usa-os para gerar Formulários reais, que são associados a turmas e datas de encerramento.

#### Regra de negócio:
- Templates devem ter um nome e ao menos uma pergunta.
- Formulários devem ser associados a um Template, a pelo menos uma Turma, e ter uma data de encerramento.

### Participação em Avaliações (Participante)

#### O que é:
Participante (aluno) responde aos formulários das turmas em que está matriculado.

#### Regra de negócio:
- Participantes só podem responder formulários de suas próprias turmas.
- Não é permitido responder o mesmo formulário duas vezes.
- Não é permitido responder formulários após a data de encerramento.
- O dashboard deve diferenciar formulários "Pendentes" de "Respondidos".

### Análise de Resultados (Admin)

#### O que é:
Admin exporta os resultados de um formulário como um arquivo CSV.

#### Regra de negócio:
- A exportação de relatório (CSV) só é permitida se o formulário tiver pelo menos uma resposta.

## Quem ficou responsável por cada funcionalidade?
### Sprint 1a - cenários BDD
- Guilherme Fornari - 221017023 : Issues 100, 108, 98, 107, 105;
- João Magno - 232038077 : Issues 106, 101, 103, 99, 102, 104;
- Pedro Conti - 221039245 : Issues 112, 111;
- Rodrigo Rafik - 232009502 : Issues 109, 113, 110.