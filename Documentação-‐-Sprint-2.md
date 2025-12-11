# Documentação Sprint 2

Este documento detalha as decisões de engenharia, estratégias de testes e modelagem de dados adotadas para resolver os problemas da Sprint 2. Essa Sprint focou na implementação das funcionalidades desejadas para a aplicação, bem como nos testes `Cucumber` e `rspec`, por meio de um desenvolvimento orientado a testes - **TDD**.

## Integrantes

- Guilherme Fornari - 221017023
- João Magno - 232038077
- Pedro Conti - 221039245 
- Rodrigo Rafik - 232009502 

## Papéis no Scrum

### Scrum Master
Responsável: João Magno

### Product Owner
Responsável: Rodrigo Rafik

## Resultados Gerais dos Testes
Todos os testes `Cucumber` (incluindo as issues bônus e features não implementadas pelo grupo):

<img width="639" height="66" alt="image" src="https://github.com/user-attachments/assets/caecffa2-7782-47ee-9a53-100b4a16027b" />

Todos os testes `Cucumber` de branches `Approved`:

<img width="234" height="77" alt="image" src="https://github.com/user-attachments/assets/eb609b17-3b61-439f-ace5-bede5543fbe9" />

Todos os testes `rspec`:

<img width="689" height="77" alt="image" src="https://github.com/user-attachments/assets/80fec9c7-e6f8-42c7-83d7-554d3ddbfe3c" />

## Desenvolvimento

Para organizar o desenvolvimento, tivemos como objetivos a adoção de alguns métodos e paradigmas para seguir melhores práticas e alcançar um resultado mais desejável.

Primeiramente, tentamos adotar a estratégia de **Vertical Slicing**. Em vez de construir o sistema por camadas técnicas isoladas, tentamos implementar cada funcionalidade de ponta a ponta — do banco de dados até a interface visual. Isso permitiu que fossem entregues fatias completas e utilizáveis do sistema a cada etapa, facilitando a validação contínua do que estava sendo construído.

Na garantia da qualidade, seguimos o ciclo **Red-Green-Refactor**. Começamos sempre escrevendo testes que falhavam (Red), implementávamos apenas o código necessário para fazê-los passar (Green) e, em seguida, melhorávamos a estrutura do código (Refactor). Essa disciplina guiou nosso design e garantiu que as funcionalidades já nascessem testadas. No entanto, ainda há muito a se melhorar no aspecto de cobertura de refacoring.

Também aplicamos internamente o princípio **DRY**. Buscamos centralizar lógicas repetidas e reutilizar componentes, tanto no código da aplicação quanto nos passos dos testes automatizados. Isso manteve nossa base de código mais limpa, reduziu a complexidade e facilitou a manutenção do projeto ao evitar duplicações desnecessárias no meio dos PRs.

## Estado Final do Kanban do Projeto na Sprint 2
<img width="870" height="961" alt="image" src="https://github.com/user-attachments/assets/a363d48f-a9fb-4465-a44e-54aaf2ecb6a5" />

[Link público para o kanban](https://github.com/users/fornari03/projects/1)

Definimos os owners de cada issue, como pode ser visto na imagem.
O conteúdo de cada PR foi dividido por feature em grande parte dos casos. No entanto, em outros casos foi adotada uma estratégia de uma branch aglutinar mais de uma issue. Isso se deve ao fato de, por algumas issues serem muito próximas - e devido ao curto prazo de entrega -, a implementação ser facilitada ao se trabalhar nelas em conjunto.

Nossa ideia para o uso do kanban nas 4 colunas (Backlog, Doing, Done, Accepted) foi a seguinte:
- **Backlog:** Issues que ainda não foram iniciadas.
- **Doing:** Issues que estão em desenvolvimento ativo.
- **Done:** Issues que foram implementadas e estão aguardando revisão ou testes finais.
- **Accepted:** Issues que foram revisadas, testadas e aprovadas para integração ao código principal.

Por exemplo, as features em `Done` foram implementadas, mas não foram rigorosamente testadas na aplicação pelo PO e/ou não contam com total cobertura de testes. Dessa forma, não configuram como `Accepted`.

# Análise das Funcionalidades Desenvolvidas

## Importação e Atualização de Dados do SIGAA (JSONs)

### **Owner:** Guilherme Fornari

### **Features Implementadas**
- [#98](https://github.com/EngSwCIC/CAMAAR/issues/98)
- [#108](https://github.com/EngSwCIC/CAMAAR/issues/108)

### **Descrição**
Aqui foi seguido o princípio de uma branch por feature. Implementação de funcionalidades para importar e atualizar dados de usuários, turmas e matérias a partir de arquivos JSON que simulam a API do SIGAA. Foi desenvolvido um serviço que lê os arquivos JSON, processa os dados e atualiza o banco de dados da aplicação conforme necessário, atualizando inclusive registros existentes. Na primeira vez que é clicado o botão de importação, todos os dados são inseridos. Em importações subsequentes, apenas os dados que foram alterados ou novos registros são adicionados ou atualizados, e os demais botões da tela de Gerenciamento são habilitados.

### **Cobertura de Testes:**

Cucumber:

<img width="229" height="72" alt="image" src="https://github.com/user-attachments/assets/21b2a777-8a33-4c26-b59f-0b1cff2c90eb" />

```shell
bundle exec cucumber features/importar_dados_sigaa.feature features/atualizar_dados_sigaa.feature
```

Rspec:

<img width="254" height="72" alt="image" src="https://github.com/user-attachments/assets/d2a116fd-7873-4f10-98f4-b1a4ea54c38d" />

```shell
bundle exec rspec spec/services/sigaa_importer_spec.rb
```

---

## Cadastro de Usuários

### **Owner:** Guilherme Fornari

### **Features Implementadas**
- [#100](https://github.com/EngSwCIC/CAMAAR/issues/100)

### **Descrição**
Implementação da funcionalidade de "cadastro" de usuários novos. O administrador, ao importar os dados do SIGAA, pré-cadastra os usuários novos no sistema. É enviado um email com um link de definição de senha para o e-mail do usuário, permitindo que ele defina sua própria senha e ative sua conta. O email é visualizado de forma simulada no navegador, utilizando o `letter_opener`.

### **Cobertura de Testes:**

Cucumber:

<img width="227" height="72" alt="image" src="https://github.com/user-attachments/assets/87b473e1-4bb7-402a-bd84-0b31a11be26c" />

```shell
bundle exec cucumber features/cadastrar_usuarios.feature
```

Rspec: mesmo da anterior.

```shell
bundle exec rspec spec/services/sigaa_importer_spec.rb
```

---

## Sistemas de Definição e Redefinição de Senha

### **Owner:** Guilherme Fornari

### **Features Implementadas**
- [#105](https://github.com/EngSwCIC/CAMAAR/issues/105)
- [#107](https://github.com/EngSwCIC/CAMAAR/issues/107)

### **Descrição**
- Implementação do sistema de definição de senha para novos usuários. Após o pré-cadastro via importação do SIGAA, os usuários recebem um email com um link para definir sua senha. O usuário será redirecionado para uma página onde poderá criar uma nova senha. Após a definição da senha, o usuário poderá acessar o sistema normalmente, depois de fazer login.
- Implementação do sistema de redefinição de senha, onde o usuário pode clicar num botão na tela de login de "Esqueci minha senha". Ele receberá um email simulado com o link para a página de redefinição de senha. Após redefini-la, sua senha é atualizada no banco de dados e o usuário é redirecionado para a página de login.

### **Cobertura de Testes:**
Cucumber:

<img width="225" height="71" alt="image" src="https://github.com/user-attachments/assets/38196c5a-61e0-4dd2-b993-c00555ca89be" />

```shell
bundle exec cucumber features/definir_senha_usuario.feature features/redefinir_senha_usuario.feature
```

Rspec:

<img width="250" height="71" alt="image" src="https://github.com/user-attachments/assets/6768f8a8-8376-4cab-81ba-ce928e0ec672" />

```shell
bundle exec rspec spec/requests/definir_senha_spec.rb spec/requests/redefinicao_senha_spec.rb
```

---

## Sistema de Login

### **Owner:** Pedro Conti

### **Features Implementadas**
- [#104](https://github.com/EngSwCIC/CAMAAR/issues/104)

### **Descrição**
Implementação do sistema de login básico para usuários autenticados. Usuários podem acessar o sistema utilizando suas credenciais.

### **Cobertura de Testes:**
Cucumber:

<img width="214" height="71" alt="image" src="https://github.com/user-attachments/assets/89f560e0-261d-49c7-9cc1-0ff49d2e9607" />

```shell
bundle exec cucumber features/autenticacao.feature
```
## Sistema de Templates e Avaliações (Formulários)

### **Owner:** João Magno Lourenço Soares

### **Features Implementadas**
- [#102](https://github.com/EngSwCIC/CAMAAR/issues/102)
- [#111](https://github.com/EngSwCIC/CAMAAR/issues/111)
- [#112](https://github.com/EngSwCIC/CAMAAR/issues/112)

### **Descrição**
Implementação de templates de questionários com suporte a padrões dinâmicos. O principal desafio técnico envolveu a edição de alternativas para perguntas do tipo Radio/Checkbox, uma vez que o ciclo tradicional Request/Response do Rails não lida nativamente com campos inseridos dinamicamente no front-end sem persistência intermediária.

Para resolver isso, o TemplateQuestionsController foi configurado para interceptar o parâmetro de commit ("Adicionar Alternativa"). Ele adiciona uma string vazia ao array de conteúdo e utiliza save(validate: false) para forçar um reload da página que renderiza o novo input, contornando erros de validação prematuros. A modelagem definiu que Template possui 1..N TemplateQuestion, onde as alternativas são armazenadas como um array serializado (campo content), simplificando a estrutura do banco.

### **Cobertura de Testes:**

A estratégia de testes focou em BDD (Cucumber) para aceitação do sistema e TDD (RSpec) para lógica unitária. Houve um cuidado especial no passo editar_templates_steps.rb para lidar com o estado assíncrono do DOM, aguardando o reload implícito da página antes de preencher novos campos, evitando erros de ElementNotFound.

Cucumber:

```shell
bundle exec cucumber features/form_template_creation.feature features/criar_template.feature features/editar_templates.feature features/edit_and_delete_templates.feature features/visualiza_templates.feature
```
<img width="250" height="82" alt="image" src="https://github.com/user-attachments/assets/ba2a8d40-18a0-4c34-a8e1-202997a6affd" />


Rspec:

```shell
bundle exec rspec spec/controllers/template_questions_controller_spec.rb --format documentation
```
<img width="636" height="82" alt="image" src="https://github.com/user-attachments/assets/f72f54ef-0bbb-48c1-90df-b4cfaf657bf4" />


---

## Distribuição de Avaliações e Modelagem

### **Owner:** João Magno Lourenço Soares

### **Features Implementadas**
- [#99](https://github.com/EngSwCIC/CAMAAR/issues/99)
- [#101](https://github.com/EngSwCIC/CAMAAR/issues/101)
- [#103](https://github.com/EngSwCIC/CAMAAR/issues/103)
- [#109](https://github.com/EngSwCIC/CAMAAR/issues/109)
- [#111](https://github.com/EngSwCIC/CAMAAR/issues/111)

### **Descrição**
Desenvolvimento da lógica de distribuição, determinando quais usuários devem responder a quais questionários com base em suas matrículas. O desafio técnico foi modelar essa relação sem criar redundância excessiva de dados.

Adotou-se um relacionamento Many-to-Many através de uma tabela associativa entre Usuario e Turma, utilizando o conceito de Matricula. Dessa forma:

- `Usuario has_many :turmas, through: :matriculas`
- `Turma has_many :usuarios, through: :matriculas`

Optou-se explicitamente por não usar has_and_belongs_to_many para permitir que a tabela de junção (matriculas) possa ter atributos próprios no futuro, como o status da matrícula.

### **Cobertura de Testes:**

Testes focados nas Regras de Negócio (BDD) para garantir que a distribuição respeite as matrículas, e TDD para a integridade das associações dos modelos.

Cucumber:

```shell
bundle exec cucumber features/responder_formulario.feature features/visualizar_result.feature features/painel_pendencias.feature features/distribuicao_avaliacoes.feature
```
<img width="636" height="82" alt="image" src="https://github.com/user-attachments/assets/29d01ff7-3561-42e4-8aac-71c3143ef4a8" />

Rspec:

```shell
bundle exec rspec spec/controllers/respostas_controller_spec.rb spec/controllers/resultados_controller_spec.rb spec/models/resposta_spec.rb spec/models/resposta_item_spec.rb spec/models/matricula_spec.rb --format documentation
```
<img width="636" height="82" alt="image" src="https://github.com/user-attachments/assets/e02b2cda-35f6-4771-bc41-7b9bbd6e4a09" />

---

## GUI

<img width="800" height="416" alt="image" src="https://github.com/user-attachments/assets/63d10a66-796b-4f85-a04e-6aadee47b99e" />

<img width="800" height="416" alt="image" src="https://github.com/user-attachments/assets/52c6155b-03fe-49f9-9b0c-f89a79f67f13" />

<img width="800" height="416" alt="image" src="https://github.com/user-attachments/assets/4b704c5c-42c2-4c92-8007-d0d4d063086a" />

<img width="800" height="416" alt="image" src="https://github.com/user-attachments/assets/897c06fe-028b-42be-9909-deedab5c2d4c" />

