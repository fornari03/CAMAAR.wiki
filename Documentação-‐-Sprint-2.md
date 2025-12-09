# Documentação Sprint 2

Este documento detalha as decisões de engenharia, estratégias de testes e modelagem de dados adotadas para resolver os problemas complexos da Sprint 2.


## 1. Gestão de Estado e Autenticação (Feature: Login)
### Desafio Técnico
O sistema precisava garantir que operações críticas (como criar usuários) fossem restritas a administradores, mas testar isso em testes de unidade de controller (`Controller Specs`) é difícil pois não há um navegador real mantendo o cookie de sessão.
### Estratégia de Resolução e Testes
*   **Natureza dos Testes:** Testes Unitários de Controller (`RSpec`).
*   **Workaround:** Utilização de **Stubs** para isolamento de dependência.
    *   Em `spec/controllers/usuarios_controller_spec.rb`, contornamos o filtro `authenticate_admin` usando:
        `allow_any_instance_of(described_class).to receive(:authenticate_admin).and_return(true)`.
    *   Isso permite testar a lógica interna das _actions_ (`create`, `update`) sem a complexidade de criar uma sessão real a cada teste.
*   **Relacionamento entre Entidades:**
    *   `Usuario` é a entidade central. Possui um campo `password_digest` gerido pelo `has_secure_password` (Bcrypt).
    *   `Usuario` (Docente) **1..N** `Turma` (via `foreign_key: id_docente`).



## 2. Dinamismo em Formulários Complexos (Feature: Templates)

### Desafio Técnico

A edição de templates de questionário envolve adicionar alternativas dinamicamente (para perguntas `Radio`/`Checkbox`). O ciclo tradicional de Request/Response do Rails não lida bem com campos que "aparecem" apenas no frontend sem persistência intermediária ou manipulação complexa de parâmetros.
### Estratégia de Resolução e Testes
*   **Natureza dos Testes:** Testes de Aceitação/Sistema (`Cucumber` + `Capybara`).
*   **Implementação:** O controller `TemplateQuestionsController` intercepta o parâmetro de `commit` (botão clicado). Se for "Adicionar Alternativa", ele adiciona uma string vazia ao array de conteúdo e salva sem validação (`save(validate: false)`), forçando um reload da página que renderiza o novo input.
*   **Workaround nos Testes:**
    *   Em `editar_templates_steps.rb`, tivemos que lidar com o estado assíncrono do DOM. O teste verifica se o input existe; se não, clica no botão de adicionar e **aguarda o reload** implícito antes de tentar preencher o campo. Isso evita `ElementNotFound` errors comuns em SPAs ou forms dinâmicos.
*   **Relacionamento entre Entidades:**
    *   `Template` **1..N** `TemplateQuestion` (Questão).
    *   `TemplateQuestion` armazena as alternativas como um array serializado ou JSON (campo `content`), simplificando a necessidade de uma tabela extra `Alternativas` para casos simples.


## 3. Distribuição de Avaliações e Modelagem (Feature: Distribuição)

### Desafio Técnico
Determinar quais usuários devem responder quais questionários baseando-se em suas matrículas em turmas, sem criar redundância de dados excessiva.
### Estratégia de Resolução e Testes
*   **Natureza dos Testes:** BDD (`Cucumber`) focado em Regras de Negócio.
*   **Modelagem de Dados (Entidades):**
    *   Adotou-se o relacionamento **Many-to-Many** via tabela associativa entre `Usuario` e `Turma`:
        *   `Usuario` **1..N** `Matricula`
        *   `Turma` **1..N** `Matricula`
        *   Logo, `Usuario` has_many `Turmas` `through: :matriculas`.
    *   Foi explicitamente comentado no código ("JEITO ESCOLHIDO") para evitar o uso de `has_and_belongs_to_many`, permitindo que a tabela de junção (`matriculas`) tenha atributos próprios futuramente (como status da matrícula).


## 4. Importação e Validação de Dados (Refactoring Geral)

### Desafio Técnico
Garantir que os templates de teste criados em cenários BDD fossem encontrados na UI, onde os seletores CSS muitas vezes mudam ou são ambíguos.
### Estratégia de Resolução e Testes
*   **Natureza dos Testes:** Testes de Interface (`Capybara`).
*   **Workaround:** Refinamento de Seletores (`Scoping`).
    *   Em `visualiza_templates_steps.rb`, ao invés de buscar texto solto na página, os testes foram refatorados para buscar dentro de cartões específicos (`.card` ou similar).
    *   Strings de teste foram concatenadas (ex: "Nome - Semestre - Prof") para garantir unicidade na validação visual, contornando a limitação de verificar múltiplos campos separadamente em layouts densos.
