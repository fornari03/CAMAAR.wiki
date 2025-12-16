Este documento detalha as atividades realizadas na Sprint 3, cujo foco principal foi a **Garantia da Qualidade de Software**. Diferente da sprint anterior, voltada para a implementação de funcionalidades, esta etapa concentrou-se na refatoração massiva do código, documentação técnica e ampliação da cobertura de testes unitários e de integração.

## Integrantes

- Guilherme Fornari - 221017023
- João Magno - 232038077
- Pedro Conti - 221039245
- Rodrigo Rafik - 232009502

## Papéis no Scrum

### Scrum Master
Responsável: Guilherme Fornari

### Product Owner
Responsável: João Magno

## Metodologia e Impacto da Sprint 2

O sucesso e a fluidez desta Sprint 3 foram diretamente impulsionados pelas decisões arquiteturais e metodológicas adotadas na Sprint 2.

A adesão rigorosa ao **TDD (Test Driven Development)** e ao ciclo **Red-Green-Refactor** durante o desenvolvimento das features garantiu que, ao iniciarmos a refatoração pesada nesta sprint, tivéssemos uma rede de segurança confiável. Pudemos alterar a estrutura interna do código com a certeza de que as regras de negócio permaneceriam intactas. Além disso, a aplicação prévia do princípio **DRY** facilitou a localização de "code smells". Como a lógica já estava razoavelmente centralizada, a refatoração focou mais na melhoria da legibilidade do que na correção de duplicações estruturais graves.


---

## Estado Final do Kanban na Sprint 3

<img width="733" height="936" alt="image" src="https://github.com/user-attachments/assets/cd1ec842-fdd0-41bf-95d9-b73588c536cd" />

[Link público para o kanban](https://github.com/users/fornari03/projects/1)

O grupo implementou todas as features obrigatórias e mais uma bônus (`redefinir senha`).

---

# Tabela Resumitiva da Refatoração em Relação à Sprint 2

Métrica | Sprint-2 | sprint-3 | Variação / Ganho
-- | -- | -- | --
Cobertura de Código (SimpleCov) | 84.18% | 100% | +16% (Maior segurança)
Quantidade de Testes (Rspec) | 75 | 140 | +65 testes
ABC Score Médio (Flog) | 13.4 | 9.5 | -29% (Código mais simples)
Pior ABC Score em `app/` | 207.4 | 17.5 | Meta Atingida (<20)
Total de Cenários Cucumber | 66/76 (Passing) | 76/76 (Passing) | +10 cenários (total possível)

#### OBS: para os testes na `Sprint-2`, fizemos um `checkout` para a branch e fizemos dois `cherry-picks` de commits de configuração que adicionavam as gems necessárias para os testes:

```bash
# commit que configura a gem `SimpleCov`
git cherry-pick 5ec5c7b5f00f85fc26ba2b07c97c0eecf0d4bb0f
# commit que configura as gems `RubyCritic` e `Flog`
git cherry-pick 652840e6e45a495c4f9bb591d9ee59ea4f19bfed
```

---

# 1. Refatoração e Qualidade de Código (ABC Score)

Um dos principais objetivos desta sprint foi reduzir a complexidade do código fonte, utilizando métricas estáticas de análise.

### Abordagem em `app/` e `features/`
Realizamos uma varredura completa nos diretórios `app/` (Controllers, Models, Services) e `features/`.
- **Meta:** Manter o **ABC Score < 20**.
- **Ação:** Métodos longos foram quebrados em métodos auxiliares privados e lógicas condicionais complexas foram simplificadas ou extraídas.
- **Resultado:** O código tornou-se mais modular, legível e fácil de manter.

### A Exceção da pasta `spec/`
Optamos deliberadamente por **não aplicar a restrição rigorosa de ABC Score < 20 na pasta `spec/`**.

**Justificativa:**
A natureza de um teste automatizado é ser descritivo e linear. Um teste deve contar uma história clara: *Setup (Contexto) -> Action (Ação) -> Assertion (Verificação)*.
Tentar reduzir artificialmente o ABC Score em arquivos de teste frequentemente leva a uma abstração excessiva (ex: criar dezenas de `let` ou métodos auxiliares obscuros apenas para diminuir o tamanho do bloco `it`). Isso prejudica a "Cognitive Load" de quem lê o teste, obrigando o desenvolvedor a saltar entre várias definições para entender o que está sendo testado.
Portanto, priorizamos a **clareza e a completude do cenário de teste** em detrimento de métricas sintéticas de complexidade nessa camada específica.


### RubyCritic
O relatório do RubyCritic demonstra a eficácia da nossa refatoração, com a maioria dos arquivos classificados com notas altas (A/B) e baixa complexidade (exceto arquivos de configuração ou specs, conforme justificado).

Abaixo, uma imagem do dashboard do RubyCritic para a pasta `app/`:

<img width="1400" height="700" alt="image" src="https://github.com/user-attachments/assets/8f229597-f65b-40a7-871d-99176c281b9d" />

A seguir, os 5 métodos com maior complexidade ABC de `app/` e `features/` nas sprints 3 e 2, respectivamente:

Sprint 3:

<img width="400" height="150" alt="image" src="https://github.com/user-attachments/assets/725b4655-439f-4a3c-bae9-7d4ab29ae323" />


<img width="400" height="206" alt="image" src="https://github.com/user-attachments/assets/196bce89-5c87-4231-8fab-4958b74b3ffd" />

Sprint 2:

<img width="400" height="150" alt="image" src="https://github.com/user-attachments/assets/db106b4a-da09-45e8-a291-a94ef5ef242b" />


<img width="400" height="223" alt="image" src="https://github.com/user-attachments/assets/53dd3d0a-8d42-4658-bed5-49da61918276" />


Percebemos que, apesar de aumentar um pouco a complexidade geral das pastas e arquivos, as complexidades dos métodos em si reduziram drasticamente, de acordo com o que foi proposto nas orientações do trabalho.

---

# 2. Estratégias de Testes e Cobertura

Nesta sprint, solidificamos a confiabilidade da aplicação através de testes em múltiplas camadas.

### Adaptações nos Arquivos `.feature`
Sabemos da restrição das orientaçẽos de não tocar mais nos `.feature`. No entanto, realizamos duas alterações pontuais em arquivos `.feature` (Cucumber) preexistentes.

- **Padronização de Mensagens:** Ajuste em `criar_formulario.feature` para esperar as mesmas mensagens de feedback já definidas em `distribuicao_avaliacoes.feature`, resolvendo um conflito lógico impossível de ser resolvido se não fosse alterado o arquivo.
- **Nome de Arquivo:** Atualização em `gerar_relatorio.feature` para validar o nome sanitizado do arquivo CSV gerado pelo sistema.


### Request Specs sobre Controller Specs
Na camada de testes de unidade/integração do RSpec, priorizamos a escrita de **Request Specs** ao invés de Controller Specs.
**Justificativa:** Segundo as diretrizes modernas da comunidade Rails (e da própria equipe do RSpec), Controller Specs são considerados obsoletos (soft deprecated). Request Specs testam a pilha completa da requisição (incluindo rotas e middlewares), oferecendo uma simulação mais fiel da interação real da API/Aplicação, garantindo maior confiança na integração entre as camadas.

### Resultados Gerais

Abaixo apresentamos os relatórios finais de qualidade e cobertura gerados pelas ferramentas.

#### A. Cucumber
Todos os cenários descritos nas features **implementadas** estão passando, garantindo que o comportamento do sistema sob a ótica do usuário está preservado.

<img width="299" height="81" alt="image" src="https://github.com/user-attachments/assets/41e62dc6-1b7a-4995-9a36-9bab16743f17" />

```
bundle exec cucumber features/form_template_creation.feature features/criar_template.feature features/painel_pendencias.feature features/editar_templates.feature features/edit_and_delete_templates.feature features/visualiza_templates.feature features/atualizar_dados_sigaa.feature features/importar_dados_sigaa.feature features/cadastrar_usuarios.feature features/responder_formulario.feature features/visualizar_result.feature features/definir_senha_usuario.feature features/redefinir_senha_usuario.feature features/autenticacao.feature features/criar_formulario.feature features/distribuicao_avaliacoes.feature features/visualizar_form.feature features/gerar_relatorio.feature
```

Mesmo teste rodado na `Sprint-2`:

<img width="628" height="72" alt="image" src="https://github.com/user-attachments/assets/e6e72f88-c1ab-40f0-b5c9-9cffd266ccc3" />


#### B. RSpec
Expandimos significativamente a cobertura de testes unitários, focando em models, services, requests e controllers.

Abaixo, vemos que todos os 140 testes implementados passaram com sucesso.

<img width="453" height="175" alt="image" src="https://github.com/user-attachments/assets/6dd1de86-ae54-42e8-80ce-d20ce40d589e" />

O comando `rspec` rodando na `Sprint-2`:

<img width="230" height="60" alt="image" src="https://github.com/user-attachments/assets/c6e0aec2-144e-40c2-802f-dfc7ea0d40cc" />


#### C. SimpleCov
Como podemos ver na imagem da sub-seção anterior de `RSpec`, alcançamos uma taxa perfeita de cobertura de código, assegurando que a totalidade das linhas lógicas da aplicação é exercitada pelos testes.

<img width="1376" height="962" alt="image" src="https://github.com/user-attachments/assets/a950baf1-f477-4ebf-ad2c-d912bf893cea" />

O resultado na `Sprint2`:

<img width="1358" height="963" alt="image" src="https://github.com/user-attachments/assets/893deb01-2f0d-4b1a-b45b-9cbf28d375c5" />


---

# 3. Documentação Técnica

Paralelamente à refatoração e testes, fizemos documentação do código fonte.
- **Comentários Explicativos:** Adicionados em métodos complexos ou regras de negócio críticas, explicando o *porquê* da decisão lógica, e não apenas *o que* o código faz.
- **Padronização:** Revisão dos nomes de métodos e variáveis para garantir que o código seja auto-documentável (Self-documenting code).

### Padrão Utilizado (RDoc)

Adotamos o padrão **RDoc** para documentar classes, módulos, métodos e testes. A escolha do RDoc foi orientação do trabalho, e se deve à sua integração nativa com o ecossistema Ruby e à capacidade de gerar a documentação em HTML navegável.

### Estratégia de Documentação

#### Padronização Semântica

Adoção rigorosa do formato RDoc:
- Descrição: O que o método/teste faz.
- Argumentos: Tipos e significados dos parâmetros (para helpers).
- Retorno: Tipo de dado retornado (para helpers).
- Efeitos Colaterais: Alterações de estado ou IO.

Abaixo, detalhamos a cobertura e as especificidades de cada diretório:

#### 1. Código de Produção (`app/`) - **100% de Cobertura**
Todo o núcleo da aplicação — incluindo *Controllers*, *Models*, *Services* e *Mailers* — foi inteiramente documentado.
- **Padrão:** Cada método e classe possui comentários RDoc descrevendo:
    - **Propósito:** O que o método faz.
    - **Parâmetros:** Tipos esperados e seus significados.
    - **Retorno:** O tipo de dado devolvido e comportamento em casos de borda.
    - **Exceções:** Erros que podem ser levantados.

#### 2. Cucumber Support (`features/`) - **97% de Cobertura**
Na camada de testes de aceitação, documentamos tecnicamente os arquivos de suporte e definições de passos (*step definitions* e *helpers*).
- **Justificativa dos 3% não cobertos:** A cobertura não é 100% apenas devido a dois arquivos de configuração gerados automaticamente pelo framework e que não contêm lógica de negócio ou suporte implementada por nós: `features/support/env.rb` e `features/support/rspec_mocks.rb`.
- **Qualidade:** Todos os *helpers* criados para reduzir a complexidade dos steps foram documentados com o mesmo rigor do código de produção (descrição, args, retornos e efeitos colaterais no banco/sessão).

#### 3. Specs (`spec/`) - **0% (Técnico) / Documentado (Manual)**
Aqui existe uma distinção importante entre a métrica da ferramenta e a realidade do código.
- **Métrica (0%):** Ferramentas de análise estática de RDoc não reconhecem blocos da DSL do RSpec (como `describe`, `context`, `it`, `let`) como entidades "documentáveis" (classes ou métodos tradicionais). Por isso, o relatório automático aponta 0%.
- **Realidade:** Aplicamos manualmente o padrão de documentação em todos os arquivos de teste onde houve implementação. Qualquer desenvolvedor que abrir um arquivo em `spec/` encontrará comentários explicativos sobre o contexto do teste, as pré-condições (`before`/`let`) e o objetivo de cada cenário, garantindo a legibilidade e manutenção futura, mesmo que a ferramenta não contabilize isso estatisticamente.


#### Para verificar a geração de documentação (RDoc):
Gere a documentação localmente para visualizar o resultado e verificar a cobertura.


```
# Para verificar cobertura de app (100% esperado)
rdoc app

# Para verificar cobertura de features (esperado ~97%+)
rdoc features

# Para verificar cobertura de specs (esperado 0% pois são scripts, mas os comentários estão lá para leitura humana)
rdoc spec
```


Inspeção Visual:
Abra qualquer arquivo em spec/models/ ou features/support/ para validar a clareza e padronização dos comentários adicionados.

---

# 4. Detalhes da Aplicação

- Logout

Foi implementado um logout simples para facilitar o teste manual ao trocar de um usuário admin para um usuário comum. Basta clicar no ícone do usuário no canto superior direito da tela, que aparece a opção de deslogar:

<img width="332" height="201" alt="image" src="https://github.com/user-attachments/assets/422c49b0-17a9-4998-a733-f368f9efc203" />

- Email simulado

O email na aplicação é simulado, de forma que abre uma aba no navegador com o conteúdo HTML do email:

<img width="802" height="358" alt="image" src="https://github.com/user-attachments/assets/3c5cbd3d-a363-4fa3-bb17-ea206a5b4353" />

- Mais detalhes de como rodar a aplicação e testar seu funcionamento, ver o README na root do projeto.

### Algumas Snapshots

<img width="1849" height="906" alt="image" src="https://github.com/user-attachments/assets/f5034552-907e-4197-8f7f-3185433df5cb" />

<img width="1849" height="906" alt="image" src="https://github.com/user-attachments/assets/7f9f1278-2428-4175-98e2-11d2912c2c66" />

<img width="1849" height="906" alt="image" src="https://github.com/user-attachments/assets/b236cddb-64ff-4dfb-8dac-a3c214d7837c" />

<img width="1849" height="906" alt="image" src="https://github.com/user-attachments/assets/1010410d-d5b7-4d31-b068-3297a87675e5" />
