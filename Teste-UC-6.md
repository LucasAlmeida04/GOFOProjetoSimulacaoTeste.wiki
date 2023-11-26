|  **Cenário 1** | Fluxo principal | - |
|-------------|-------------|-------------|
|**Cenário 2**  | Fluxo principal  | Fluxo exceção  |

# Tabela de decisão

| **ID** | 1 | 2 |
|-------------|-------------|-------------|
|**Playground Name**  | Válido  | Válido  |
|**Search**  | Submit  | Submit    |
|**Pós condição**  |   O sistema irá retornar os playground disponíveis por proximidade  |  O sistema irá retornar todos os playgrounds disponíveis, não importando a proximidade  |

# Fluxo Principal

| **Count** | 001 |
---- | ----
| **Criticidade** | Alta |
| **Localizacao:** | Aplicação |
| **Objetos de Teste:** | Buscar playgrounds |
| **Casos de Teste:** | Buscar playgrounds próximos |
| **Pré-Condição:** | Estar logado e conta criada com a role "Player" |
| **Procedimento:** | 1. Acessar a tela "View Playground" > 2. Digitar o playground na busca. > 3. Clicar no botão "Search". |
| **Resultado Esperado:** | O sistema irá retornar os playground disponíveis com os critérios inseridos na busca próximos aos usuário e os seus horários disponíveis para agendamento. |

# Fluxo Exceção

| **Count** | 002 |
---- | ----
| **Criticidade** | Alta |
| **Localizacao:** | Aplicação |
| **Objetos de Teste:** | Buscar playgrounds |
| **Casos de Teste:** | Buscar playground quando não há nenhum próximo |
| **Pré-Condição:** | Estar logado e conta criada com a role "Player" |
| **Procedimento:** | 1. Acessar a tela "View Playground" > 2. Digitar o playground na busca. > 3. Clicar no botão "Search". |
| **Resultado Esperado:** | O sistema irá retornar todos os playgrounds disponíveis com os critérios inseridos na busca, não importando a proximidade aos usuário e os seus horários disponíveis para agendamento. |