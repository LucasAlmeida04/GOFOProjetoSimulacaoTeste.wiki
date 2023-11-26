|  **Cenário 1** | Fluxo principal | - |
|-------------|-------------|-------------|
|**Cenário 2**  | Fluxo principal  | Fluxo exceção  |
|**Cenário 3**  | Fluxo principal  | Fluxo exceção  |

# Tabela de decisão

| **ID** | 1 | 2 | 3 |
|-------------|-------------|-------------|-------------|
| **Playground Name**  | Disponivel    | Disponivel  | Indisponivel  |
| **Time slot**  | Disponivel    | Disponivel      | Indisponivel  |
| **E-mail**  | Valido  | Invalido    | Invalido    |
| **Book**  | Submit  | Submit    | Submit    |
| **Pós Condição**  | Playground seja reservado com sucesso na data escolhida e usuário informado via email que a reserva foi efetuada com sucesso| Playground não seja reservado.|  O sistema recusa o agendamento e recomenda outro playground para agendamento.|


# Fluxo Principal

| **Count** | 001 |
---- | ----
| **Criticidade** | Alta |
| **Objetos de Teste:** | Aplicação |
| **Casos de Teste:** | Reserva de playground |
| **Pré-Condição:** | Estar logado e conta criada com a role "Player" |
| **Procedimento:** | 1. Entrar na tela de "View Playground" de um playground que esteja disponivel > 2. Escolher uma data disponivel > 3.  Preencher os emails dos integrantes da sua equipe > 4. Clica no botão "Book". |
| **Resultado Esperado:** | Playground seja reservado com sucesso na data escolhida e usuário informado via email que a reserva foi efetuada com sucesso. |

# Fluxo de exceção

| **Count** | 002 |
---- | ----
| **Criticidade** | Alta |
| **Localizacao:** | Aplicação |
| **Objetos de Teste:** |  Reserva de playground |
| **Casos de Teste:** | Reserva de playground com emails dos integrantes da equipe incorretos |
| **Pré-Condição:** | Estar logado e conta criada com a role "Player" |
| **Procedimento:** | 1. Entrar na tela de "View Playground" de um playground que esteja disponivel > 2. Escolher uma data disponivel > 3.  Preencher os emails dos integrantes da sua equipe incorretamente > 4. Clica no botão "Book". |
| **Resultado Esperado:** | Playground não seja reservado. |

# Fluxo de exceção

| **Count** | 003 |
---- | ----
| **Criticidade** | Media |
| **Localizacao:** | Aplicação |
| **Objetos de Teste:** | Reserva de playground |
| **Casos de Teste:** | Reserva de playground indisponivel |
| **Pré-Condição:** | Estar logado e conta criada com a role "Player" |
| **Procedimento:** | 1. Entrar na tela de "View Playground" de um playground indisponível > 
| **Resultado Esperado:** | O sistema recusa o agendamento e recomenda outro playground para agendamento. |