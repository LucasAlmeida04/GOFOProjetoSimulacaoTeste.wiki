|  **Cenário 1** | Fluxo principal | - |
|-------------|-------------|-------------|
|**Cenário 2**  | Fluxo principal  | Fluxo exceção  |

# Fluxo Principal

| **Count** | 001 |
---- | ----
| **Criticidade** | Alta |
| **Objetos de Teste:** | Aplicação |
| **Casos de Teste:** | Buscar playground |
| **Pré-Condição:** | Estar logado e conta criada com a role "Player" |
| **Procedimento:** | 1. Acessar a tela "View Playground" > 2. Digitar o playground na busca. > 3. Clicar no botão "Search". |
| **Resultado Esperado:** | O sistema irá retornar os playground disponíveis com os critérios inseridos na busca próximos aos usuário e os seus horários disponíveis para agendamento. |

# Fluxo Exceção

| **Count** | 001 |
---- | ----
| **Criticidade** | Alta |
| **Objetos de Teste:** | Aplicação |
| **Casos de Teste:** | Buscar playground quando não há nenhum próximo |
| **Pré-Condição:** | Estar logado e conta criada com a role "Player" |
| **Procedimento:** | 1. Acessar a tela "View Playground" > 2. Digitar o playground na busca. > 3. Clicar no botão "Search". |
| **Resultado Esperado:** | O sistema irá retornar todos os playgrounds disponíveis com os critérios inseridos na busca, não importando a proximidade aos usuário e os seus horários disponíveis para agendamento. |