|  **Cenário 1** | Fluxo principal | - |
|-------------|-------------|-------------|
|**Cenário 2**  | Fluxo principal  | Fluxo exceção  |


# Fluxo Principal

| **Count** | 001 |
---- | ----
| **Criticidade** | Alta |
| **Objetos de Teste:** | Aplicação |
| **Casos de Teste:** | Cancelar agendamento dentro do prazo de cancelamento |
| **Pré-Condição:** | Estar logado no sistema e ter um agendamento de playground ativo |
| **Procedimento:** | 1. Entrar na tela de cancel booking da reserva ativa > 2. Clicar no botão de "Cancel booking" >  |
| **Resultado Esperado:** | Reserva de playground seja cancelada com sucesso e disponibiliza a data do playground para outros agendamentos |

# Fluxo Exceção

| **Count** | 002 |
---- | ----
| **Criticidade** | Alta |
| **Objetos de Teste:** | Aplicação |
| **Casos de Teste:** | Cancelar agendamento fora do prazo de cancelamento |
| **Pré-Condição:** | Estar logado no sistema e ter um agendamento de playground ativo |
| **Procedimento:** | 1. Entrar na tela de cancel booking da reserva ativa > 2. Clicar no botão de "Cancel booking" >  |
| **Resultado Esperado:** | Reserva do playground não seja cancelada e usuário notificado em tela que a operação não pode ser concluída por estar fora do prazo de cancelamento |