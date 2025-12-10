# Documentação Sprint 2

Este documento detalha as decisões de engenharia, estratégias de testes e modelagem de dados adotadas para resolver os problemas da Sprint 2. Essa Sprint focou na implementaçãp das funcionalidades desejadas para a aplicação, bem como nos testes `Cucumber` e `rspec`, por meio de um desenvolvimento orientado a testes - **TDD**.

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
<img width="666" height="75" alt="image" src="https://github.com/user-attachments/assets/70900799-c25a-4d8f-99fc-9275208d1c23" />


<img width="546" height="67" alt="image" src="https://github.com/user-attachments/assets/5e3cd05c-59ab-479b-b0bd-512e2ff1b5a0" />

Nos testes acima também estão inclusos os cenários bônus, que passaram.

## Desenvolvimento

Para organizar o desenvolvimento, tivemos como objetivos a adoção de alguns métodos e paradigmas para seguir melhores práticas e alcançar um resultado mais desejável.

Primeiramente, tentamos adotar a estratégia de **Vertical Slicing**. Em vez de construir o sistema por camadas técnicas isoladas, tentamos implementar cada funcionalidade de ponta a ponta — do banco de dados até a interface visual. Isso permitiu que fossem entregues fatias completas e utilizáveis do sistema a cada etapa, facilitando a validação contínua do que estava sendo construído.

Na garantia da qualidade, seguimos o ciclo **Red-Green-Refactor**. Começamos sempre escrevendo testes que falhavam (Red), implementávamos apenas o código necessário para fazê-los passar (Green) e, em seguida, melhorávamos a estrutura do código (Refactor). Essa disciplina guiou nosso design e garantiu que as funcionalidades já nascessem testadas. No entanto, ainda há muito a se melhorar no aspecto de cobertura de refacoring.

Também aplicamos internamente o princípio **DRY**. Buscamos centralizar lógicas repetidas e reutilizar componentes, tanto no código da aplicação quanto nos passos dos testes automatizados. Isso manteve nossa base de código mais limpa, reduziu a complexidade e facilitou a manutenção do projeto ao evitar duplicações desnecessárias no meio dos PRs.

## Estado Final do Kanban do Projeto na Sprint 2
<img width="1237" height="1008" alt="image" src="https://github.com/user-attachments/assets/37282570-954c-40ac-b438-e6d598953466" />

Definimos os owners de cada issue, como pode ser visto na imagem.
O conteúdo de cada PR foi dividido por feature em grande parte dos casos. No entanto, em outros casos foi adotada uma estratégia de uma branch aglutinar mais de uma issue. Isso se deve ao fato de, por algumas issues serem muito próximas - e devido ao curto prazo de entrega -, a implementação ser facilitada ao se trabalhar nelas em conjunto.

Nossa ideia para o uso do kanban nas 4 colunas (Backlog, Doing, Done, Accepted) foi a seguinte:
- **Backlog:** Issues que ainda não foram iniciadas.
- **Doing:** Issues que estão em desenvolvimento ativo.
- **Done:** Issues que foram implementadas e estão aguardando revisão ou testes finais.
- **Accepted:** Issues que foram revisadas, testadas e aprovadas para integração ao código principal.

# Análise das Features Desenvolvidas

## 1. Gestão de estado do usuário e autenticação (Feature: Login)
<img width="251" height="80" alt="image" src="https://github.com/user-attachments/assets/b71011af-3221-478f-992a-e891464fba1e" />


**Issues envolvidas:** #104 #105 #107
**Branches Envolvidas:** `feature/login`, `feature-login`, `refatorando-login`

### Desafio Técnico
O sistema precisava garantir que operações críticas (como criar usuários) fossem restritas a administradores, mas testar isso em testes de unidade de controller (`Controller Specs`) é difícil pois não há um navegador real mantendo o cookie de sessão.
### Estratégia de Resolução e Testes
*   **Natureza principal dos testes:** Testes BDD e testes Unitários de Controller (`RSpec`).
*   **Workaround:** Utilização de **Stubs** para isolamento de dependência.
    *   Em `spec/controllers/usuarios_controller_spec.rb`, contornamos o filtro `authenticate_admin` usando:
        `allow_any_instance_of(described_class).to receive(:authenticate_admin).and_return(true)`.
    *   Isso permite testar a lógica interna das _actions_ (`create`, `update`) sem a complexidade de criar uma sessão real a cada teste.
*   **Relacionamento entre Entidades:**
    *   `Usuario` é a entidade central. Possui um campo `password_digest` gerido pelo `has_secure_password` (Bcrypt).
    *   `Usuario` (Docente) **1..N** `Turma` (via `foreign_key: id_docente`).


## 2. Implementando templates com padrões (Feature: Templates)
<img width="213" height="76" alt="image" src="https://github.com/user-attachments/assets/b10d27fe-bade-4058-b866-d64b9c2445fe" />


**Issues envolvidas:** #102 #111 #112
**Branches Envolvidas:** `feature/templates`, `feat/cadastrar-usuarios`
### Desafio Técnico
A edição de templates de questionário envolve adicionar alternativas dinamicamente (para perguntas `Radio`/`Checkbox`). O ciclo tradicional de Request/Response do Rails não lida bem com campos que "aparecem" apenas no frontend sem persistência intermediária ou manipulação complexa de parâmetros.
### Estratégia de Resolução e Testes
*   **Natureza principal dos testes:** Testes de Aceitação/Sistema BDD (`Cucumber`) e TDD (´RSpec´);
*   **Implementação:** O controller `TemplateQuestionsController` intercepta o parâmetro de `commit` (botão clicado). Se for "Adicionar Alternativa", ele adiciona uma string vazia ao array de conteúdo e salva sem validação (`save(validate: false)`), forçando um reload da página que renderiza o novo input.
*   **Workaround nos Testes:**
    *   Em `editar_templates_steps.rb`, tivemos que lidar com o estado assíncrono do DOM. O teste verifica se o input existe; se não, clica no botão de adicionar e **aguarda o reload** implícito antes de tentar preencher o campo. Isso evita `ElementNotFound` errors comuns em SPAs ou forms dinâmicos.
*   **Relacionamento entre Entidades:**
    *   `Template` **1..N** `TemplateQuestion` (Questão).
    *   `TemplateQuestion` armazena as alternativas como um array serializado ou JSON (campo `content`), simplificando a necessidade de uma tabela extra `Alternativas` para casos simples.


## 3. Distribuição de Avaliações e Modelagem (Feature: Distribuição)
<img width="213" height="76" alt="image" src="https://github.com/user-attachments/assets/306f66ff-91ff-4103-8711-8f1db5388844" />


<img width="286" height="68" alt="image" src="https://github.com/user-attachments/assets/55c742a3-227e-472f-86cc-c5cb864b57fc" />


**Issues envolvidas:** #103 #109
**Branches Envolvidas:** `feat/distribuicao-avaliacoes`

### Desafio Técnico
Determinar quais usuários devem responder quais questionários baseando-se em suas matrículas em turmas, sem criar redundância de dados excessiva.
### Estratégia de Resolução e Testes
*   **Natureza principal dos testes:** BDD (`Cucumber`) focado em Regras de Negócio e TDD (´RSpec´);
*   **Modelagem de Dados (Entidades):**
    *   Adotou-se o relacionamento **Many-to-Many** via tabela associativa entre `Usuario` e `Turma`:
        *   `Usuario` **1..N** `Matricula`
        *   `Turma` **1..N** `Matricula`
        *   Logo, `Usuario` has_many `Turmas` `through: :matriculas`.
    *   Foi explicitamente comentado no código ("JEITO ESCOLHIDO") para evitar o uso de `has_and_belongs_to_many`, permitindo que a tabela de junção (`matriculas`) tenha atributos próprios futuramente (como status da matrícula).


## 4. Importação e validação de dados do SIGAA (branch que foi, em partes, um refactoring geral)
<img width="382" height="67" alt="image" src="https://github.com/user-attachments/assets/02aeaf57-d5e0-469a-a2ac-46d662aca478" />


**Issues envolvidas:** #98 #108
**Branches Envolvidas:** `feat/importar-dados-sigaa`, `feature-login`, `feat/atualizar-dados-sigaa`
### Desafio Técnico
Garantir que os templates de teste criados em cenários BDD fossem encontrados na interface do usuário, onde os seletores CSS muitas vezes mudam ou são ambíguos.
### Estratégia de Resolução e Testes
*   **Natureza principal dos testes:** Testes de Interface BDD (`Capybara`) e TDD (´RSpec´);
*   **Workaround:** Refinamento de Seletores (`Scoping`).
    *   Em `visualiza_templates_steps.rb`, ao invés de buscar texto solto na página, os testes foram refatorados para buscar dentro de cartões específicos (`.card` ou similar).
    *   Strings de teste foram concatenadas (ex: "Nome - Semestre - Prof") para garantir unicidade na validação visual, contornando a limitação de verificar múltiplos campos separadamente em layouts densos.


## 5. Features em ajuste (Branches que não sofreram o merge)
Esta seção cobre iniciativas que passaram por desenvolvimento mas foram simplificadas, refatoradas ou tiveram sua abordagem inicial revista.
### A. Fluxo de Definição de Senha (`feat/definir-senha`)
*   **Objetivo Inicial:** Implementar um fluxo rigoroso onde usuários importados (sem senha) seriam obrigados a definir uma senha no primeiro acesso (status "pendente").
*   **Evolução/Pivot:** A complexidade de gerenciar estados "Pendente" vs "Ativo" em validações de model (`validates :password`) causava atritos na importação em massa.
*   **Solução Técnica Adotada:**
    *   Relaxamento das validações no model `Usuario` (`chore: retira obrigatoriedades do campo de senha`), permitindo a criação de usuários via script de importação sem falhas de validação.
    *   A lógica de "Login Pendente" foi mapeada em cenários BDD (`bdd-login-pendente`) mas a implementação estrita foi flexibilizada para priorizar a usabilidade da importação SIGAA.
### B. Sincronização de Dados SIGAA (`feat/atualizar-dados-sigaa`)
*   **Objetivo:** Manter dados de turmas e usuários sincronizados com fonte externa.
*   **Status Técnica:**
    *   Observou-se a remoção de arquivos de steps específicos (`deleted: src/features/step_definitions/atualizar_dados_sigaa_steps.rb`).
    *   Isso indica que a estratégia de "atualização granular" via passos de cucumber foi substituída por uma abordagem de importação totalmente (provavelmente via Service Objects como `SigaaImporter`), centralizando a lógica e removendo a necessidade de testes de interface complexos para cada campo atualizado.
