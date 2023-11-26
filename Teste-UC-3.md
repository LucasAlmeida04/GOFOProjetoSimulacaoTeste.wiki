|  **Cenário 1** | Fluxo principal | - |
|-------------|-------------|-------------|
|**Cenário 2**  | Fluxo principal  | Fluxo exceção  |

# Tabela de decisão

| **ID** | 1 | 2 |
|-------------|-------------|-------------|
|**Playground Name**  | Válido  | Válido  |
|**Cancellation Period**  | Válido    | Inválido  |
|**Cancel booking**  | Submit  | Submit    |
|**Pós condição**  |  Reserva de playground seja cancelada com sucesso e disponibiliza a data do playground para outros agendamentos  | Erro fora do prazo de cancelamento  |

# Fluxo Principal

| **Count** | 001 |
---- | ----
| **Criticidade** | Alta |
| **Localizacao:** | Aplicação |
| **Objetos de Teste:** | Cancelar agendamento |
| **Casos de Teste:** | Cancelar agendamento dentro do prazo de cancelamento |
| **Pré-Condição:** | Estar logado no sistema e ter um agendamento de playground ativo |
| **Procedimento:** | 1. Entrar na tela de cancel booking da reserva ativa > 2. Clicar no botão de "Cancel booking" >  |
| **Resultado Esperado:** | Reserva de playground seja cancelada com sucesso e disponibiliza a data do playground para outros agendamentos |

# Fluxo Exceção

| **Count** | 002 |
---- | ----
| **Criticidade** | Alta |
| **Localizacao:** | Aplicação |
| **Objetos de Teste:** | Cancelar agendamento |
| **Casos de Teste:** | Cancelar agendamento fora do prazo de cancelamento |
| **Pré-Condição:** | Estar logado no sistema e ter um agendamento de playground ativo |
| **Procedimento:** | 1. Entrar na tela de cancel booking da reserva ativa > 2. Clicar no botão de "Cancel booking" >  |
| **Resultado Esperado:** | Reserva do playground não seja cancelada por estar fora do prazo de cancelamento |