Este documento detalha as atividades realizadas na Sprint 3, cujo foco principal foi a **Garantia da Qualidade de Software**. Diferente da sprint anterior, voltada para a implementação de funcionalidades, esta etapa concentrou-se na refatoração massiva do código, documentação técnica e ampliação da cobertura de testes unitários e de integração.

## Integrantes

- Guilherme Fornari - 221017023
- João Magno - 232038077
- Pedro Conti - 221039245
- Rodrigo Rafik - 232009502

## Papéis no Scrum

### Scrum Master
Responsável: João Magno

### Product Owner
Responsável: Guilherme Fornari

## Metodologia e Impacto da Sprint 2

O sucesso e a fluidez desta Sprint 3 foram diretamente impulsionados pelas decisões arquiteturais e metodológicas adotadas na Sprint 2.

A adesão rigorosa ao **TDD (Test Driven Development)** e ao ciclo **Red-Green-Refactor** durante o desenvolvimento das features garantiu que, ao iniciarmos a refatoração pesada nesta sprint, tivéssemos uma rede de segurança confiável. Pudemos alterar a estrutura interna do código com a certeza de que as regras de negócio permaneceriam intactas.

Além disso, a aplicação prévia do princípio **DRY (Don't Repeat Yourself)** facilitou a localização de "code smells". Como a lógica já estava razoavelmente centralizada, a refatoração focou mais na redução da complexidade ciclomática e na melhoria da legibilidade do que na correção de duplicações estruturais graves.


---

## Estado Final do Kanban na Sprint 3

<img width="733" height="936" alt="image" src="https://github.com/user-attachments/assets/cd1ec842-fdd0-41bf-95d9-b73588c536cd" />

[Link público para o kanban](https://github.com/users/fornari03/projects/1)

O grupo implementou todas as features obrigatórias e mais uma bônus (`redefinir senha`).

---

# 1. Refatoração e Qualidade de Código (ABC Score)

Um dos principais objetivos desta sprint foi reduzir a complexidade do código fonte, utilizando métricas estáticas de análise.

### Abordagem em `app/` e `features/`
Realizamos uma varredura completa nos diretórios `app/` (Controllers, Models, Services) e `features/step_definitions/`.
- **Meta:** Manter o **ABC Score < 20**.
- **Ação:** Métodos longos foram quebrados em métodos auxiliares privados e lógicas condicionais complexas foram simplificadas ou extraídas.
- **Resultado:** O código tornou-se mais modular, legível e fácil de manter.

### A Exceção da pasta `spec/`
Optamos deliberadamente por **não aplicar a restrição rigorosa de ABC Score < 20 na pasta `spec/`**.

**Justificativa:**
A natureza de um teste automatizado é ser descritivo e linear. Um teste deve contar uma história clara: *Setup (Contexto) -> Action (Ação) -> Assertion (Verificação)*.
Tentar reduzir artificialmente o ABC Score em arquivos de teste frequentemente leva a uma abstração excessiva (ex: criar dezenas de `let` ou métodos auxiliares obscuros apenas para diminuir o tamanho do bloco `it`). Isso prejudica a "Cognitive Load" de quem lê o teste, obrigando o desenvolvedor a saltar entre várias definições para entender o que está sendo testado.
Portanto, priorizamos a **clareza e a completude do cenário de teste** em detrimento de métricas sintéticas de complexidade nessa camada específica.

# TABELA COM COMPARAÇÕES DOS REFACS

---

# 2. Estratégias de Testes e Cobertura

Nesta sprint, solidificamos a confiabilidade da aplicação através de testes em múltiplas camadas.

### Adaptações nos Arquivos `.feature`
Realizamos duas alterações pontuais em arquivos `.feature` (Cucumber) preexistentes.
**Justificativa:** Essas mudanças foram estritamente necessárias para refletir refinamentos nas regras de negócio e correções de fluxo que foram identificadas durante a fase de refatoração. O comportamento esperado do sistema foi ajustado para melhor atender aos requisitos do usuário, exigindo a atualização dos cenários de aceitação.

### Request Specs vs. Controller Specs
Na camada de testes de unidade/integração do RSpec, priorizamos a escrita de **Request Specs** ao invés de Controller Specs.
**Justificativa:** Segundo as diretrizes modernas da comunidade Rails (e da própria equipe do RSpec), Controller Specs são considerados obsoletos (soft deprecated). Request Specs testam a pilha completa da requisição (incluindo rotas e middlewares), oferecendo uma simulação mais fiel da interação real da API/Aplicação, garantindo maior confiança na integração entre as camadas.

### Resultados Gerais

Abaixo apresentamos os relatórios finais de qualidade e cobertura gerados pelas ferramentas de CI/CD local.

#### A. Cucumber (Testes de Aceitação)
Todos os cenários descritos nas features estão passando, garantindo que o comportamento do sistema sob a ótica do usuário está preservado.

[INSIRA IMAGEM DOS RESULTADOS DO CUCUMBER AQUI]


```
bundle exec cucumber features/form_template_creation.feature features/criar_template.feature features/painel_pendencias.feature features/editar_templates.feature features/edit_and_delete_templates.feature features/visualiza_templates.feature features/atualizar_dados_sigaa.feature features/importar_dados_sigaa.feature features/cadastrar_usuarios.feature features/responder_formulario.feature features/visualizar_result.feature features/definir_senha_usuario.feature features/redefinir_senha_usuario.feature features/autenticacao.feature features/criar_formulario.feature features/distribuicao_avaliacoes.feature features/visualizar_form.feature features/gerar_relatorio.feature
```


<img width="299" height="81" alt="image" src="https://github.com/user-attachments/assets/41e62dc6-1b7a-4995-9a36-9bab16743f17" />



#### B. RSpec (Testes de Unidade e Integração)
Expandimos significativamente a cobertura de testes unitários, focando em models, services e requests.

[INSIRA IMAGEM DOS RESULTADOS DO RSPEC AQUI]


<img width="453" height="175" alt="image" src="https://github.com/user-attachments/assets/6dd1de86-ae54-42e8-80ce-d20ce40d589e" />


#### C. SimpleCov (Cobertura de Código)
Alcançamos uma alta taxa de cobertura de código, assegurando que a grande maioria das linhas lógicas da aplicação é exercitada pelos testes.

[INSIRA IMAGEM DO RELATÓRIO DO SIMPLECOV AQUI - EX: "98% Covered"]


<img width="453" height="175" alt="image" src="https://github.com/user-attachments/assets/6c275374-1dc7-485a-b52a-d1865091decd" />


#### D. RubyCritic (Qualidade e Complexidade)
O relatório do RubyCritic demonstra a eficácia da nossa refatoração, com a maioria dos arquivos classificados com notas altas (A/B) e baixa complexidade (exceto arquivos de configuração ou specs, conforme justificado).

[INSIRA IMAGEM DO DASHBOARD DO RUBYCRITIC AQUI]

---

# 3. Documentação Técnica

Paralelamente à refatoração, fizemos documentação do código fonte.
- **Comentários Explicativos:** Adicionados em métodos complexos ou regras de negócio críticas, explicando o *porquê* da decisão lógica, e não apenas *o que* o código faz.
- **Padronização:** Revisão dos nomes de métodos e variáveis para garantir que o código seja auto-documentável (Self-documenting code).
- **Wiki:** Atualização desta Wiki para refletir o estado atual do projeto e as decisões de engenharia tomadas.

### Padrão Utilizado (RDoc)

Adotamos o padrão **RDoc** para documentar classes, módulos, métodos e testes. A escolha do RDoc foi orientação do trabalho, e se deve à sua integração nativa com o ecossistema Ruby e à capacidade de gerar a documentação em HTML navegável.

### Estratégia de Documentação

#### Padronização Semântica

Adoção rigorosa do formato RDoc:
- Descrição: O que o método/teste faz.
- Argumentos: Tipos e significados dos parâmetros (para helpers).
- Retorno: Tipo de dado retornado (para helpers).
- Efeitos Colaterais: Alterações de estado ou IO.


A documentação foi dividida em duas grandes frentes:

#### 1. Specs (`spec/`)
Embora ferramentas de documentação estática (como o próprio RDoc) não processem blocos DSL do RSpec (como `describe`, `it`) como "códigos documentáveis" para fins de cálculo de cobertura, nós aplicamos manualmente o padrão de comentários RDoc em todos os arquivos onde houve implementação manual (excluindo os que tiveram geração automática de código por meio das ferramentas do rails e das gems).
- **Objetivo:** Garantir que qualquer desenvolvedor que abra um arquivo de teste entenda imediatamente:
    - O contexto do teste (`describe "GET #index"`).
    - O cenário específico (`it "retorna sucesso"`).
    - As pré-condições necessárias (`let`, `before`).

#### 2. Cucumber Features (`features/`)
Aqui a documentação é dupla:
- **Cenários (.feature):** Documentados na própria sintaxe Gherkin, servindo como documentação viva de requisitos.
- **Camada de Suporte (Ruby):** Documentamos tecnicamente os arquivos em `features/support/` e `features/step_definitions/`.
    - **Helpers:** Cada método auxiliar recebeu comentários detalhando:
        - **Descrição:** O propósito do helper.
        - **Args:** Tipos e significados dos parâmetros.
        - **Retorno:** O que é devolvido.
        - **Efeitos Colaterais:** Se altera banco de dados, sessão ou UI.
    - **Cobertura:** A cobertura de documentação verificável em `features/` ultrapassa **97%**, garantindo que a infraestrutura de testes seja tão bem compreendida quanto o código de produção.

Para verificar o resultado da documentação e garantir que nada foi quebrado:

Rodar a suíte de testes:
Certifique-se de que a documentação não interferiu na execução dos testes.

```
bundle exec rspec
bundle exec cucumber
```


Verificar a geração de documentação (RDoc):
Gere a documentação localmente para visualizar o resultado e verificar a cobertura (especialmente em features/).


```
# Para verificar cobertura de features (esperado ~97%+)
rdoc features

# Para verificar cobertura de specs (esperado 0% pois são scripts, mas os comentários estão lá para leitura humana)
rdoc spec

# Para verificar cobertura de app (100% esperado)
rdoc app
```


Inspeção Visual:
Abra qualquer arquivo em spec/models/ ou features/support/ para validar a clareza e padronização dos comentários adicionados.