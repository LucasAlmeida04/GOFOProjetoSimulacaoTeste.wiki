|  **Cenário 1** | Fluxo principal | - |
|-------------|-------------|-------------|
|**Cenário 2**  | Fluxo principal  | Fluxo exceção  |
|**Cenário 3**  | Fluxo principal  | Fluxo exceção  |

# Tabela de decisão

| **ID** | 1 | 2 | 3 |
|-------------|-------------|-------------|-------------|
| **User id**  | Válido    | Válido | Válido    |
| **Password**  | Válido    | Inválido | Válido    |
| **Saldo**  | Suficiente    | Desconhecido      | Insuficiente  |
| **Transfer Money**  | Submit  | Submit    | Submit    |
| **Pós Condição**  | Reserva confirmado, dinheiro transferido do Player para o Playground Owner.|  O sistema apresenta erro e pede para que o ID e senha senha sejam inseridos novamente.| O sistema recusa o agendamento e informa que o usuário não possui saldo o suficiente para agendar o playground


# Fluxo Principal

| **Count** | 001 |
---- | ----
| **Criticidade** | Alta |
| **Localizacao:** | Aplicação |
| **Objetos de Teste:** | Pagamento de reserva |
| **Casos de Teste:** | Pagamento de reserva do playground |
| **Pré-Condição:** | Estar logado e conta criada com a role "Player", ter uma reserva de playground e possuir saldo maior ou igual valor da reserva do playground |
| **Procedimento:** | 1. Acessar a tela "eWallet" > 2. Preencher o ID válido > 3. Preencher a senha correta > 4. Clicar no botão "Transfer Money". |
| **Resultado Esperado:** | O dinheiro é descontado da eWallet do "Player" e enviado para eWallet do "Playground Owner". |

# Fluxo Exceção

| **Count** | 002 |
---- | ----
| **Criticidade** | Alta |
| **Objetos de Teste:** | Aplicação |
| **Casos de Teste:** | Pagamento de reserva do playground com ID inválido |
| **Pré-Condição:** | Estar logado e conta criada com a role "Player" e ter uma reserva de playground |
| **Procedimento:** | 1. Acessar a tela "eWallet" 2. Preencher o ID inválido > 3. Preencher a senha correta > 4. Clicar no botão "Transfer Money". |
| **Resultado Esperado:** | O sistema apresenta erro e pede para que o ID e senha senha sejam inseridos novamente. |

# Fluxo Exceção

| **Count** | 003 |
---- | ----
| **Criticidade** | Alta |
| **Localizacao:** | Aplicação |
| **Objetos de Teste:** | Pagamento de reserva |
| **Casos de Teste:** | Pagamento de reserva do playground com ID inválido sem saldo na eWallet |
| **Pré-Condição:** | Estar logado e conta criada com a role "Player" e ter uma reserva de playground |
| **Procedimento:** | 1. Acessar a tela "eWallet" 2. Preencher o ID válido > 3. Preencher a senha correta > 4. Clicar no botão "Transfer Money". |
| **Resultado Esperado:** | O sistema recusa o agendamento e informa que o usuário não possui saldo o suficiente para agendar o playground. |