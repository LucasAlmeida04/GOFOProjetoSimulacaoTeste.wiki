|  **Cenário 1** | Fluxo principal | - |
|-------------|-------------|-------------|
|**Cenário 2**  | Fluxo principal  | Fluxo exceção  |


# Fluxo Principal

| **Count** | 001 |
---- | ----
| **Criticidade** | Alta |
| **Objetos de Teste:** | Aplicação |
| **Casos de Teste:** | Cadastro de playground |
| **Pré-Condição:** | Conta criada com a role "Playground Owner" |
| **Procedimento:** | 1. Entrar na tela de cadastro de playground> 2. Inserir um valor válido para campo o "User Name" > 3.  Inserir um valor válido para o campo "Phone Number" > 4. Inserir um valor válido para campo o "Price per Hour" > 5. Inserir um valor válido para o campo "Size" > 6. Inserir a localização no campo "Place" > 7. Inserir valor válido no campo "Available Slots" > 8. Clicar no botão "Send request to admin" |
| **Resultado Esperado:** | Requisição de cadastro de playground seja enviado com sucesso ao admin |
| **Resultado Obtido:** | Requisição de cadastro de playground enviado com sucesso ao admin |

# Fluxo Exceção

| **Count** | 002 |
---- | ----
| **Criticidade** | Alta |
| **Objetos de Teste:** | Aplicação |
| **Casos de Teste:** | Cadastro de playground com dados incorretos |
| **Pré-Condição:** | Conta criada com o role "Playground Owner" |
| **Procedimento:** | 1. Entrar na tela de cadastro de playground> 2. Inserir um valor válido para campo o "User Name" > 3. Inserir um valor inválido para o campo "Phone Number" > 4. Inserir um valor válido para o campo "Price per Hour" > 5. Inserir um valor válido para o campo "Size" > 6. Inserir a localização no campo "Place" > 7. Inserir valor válido no campo "Available Slots" > 8. Clicar no botão "Send request to admin" |
| **Resultado Esperado:** | Requisição de cadastro de playground não seja enviado ao admin e aviso de erro ao usuário |
| **Resultado Obtido:** | Requisição de cadastro de playground não foi enviado ao admin e usuário informado do erro |