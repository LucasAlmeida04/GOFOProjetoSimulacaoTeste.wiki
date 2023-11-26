|  **Cenário 1** | Fluxo principal | - |
|-------------|-------------|-------------|
|**Cenário 2**  | Fluxo principal  | Fluxo exceção  |

# Tabela de decisão

| **ID** | 1 | 2 |
|-------------|-------------|-------------|
|**Location**  | Válido  | Vázio |
|**Size**  | Válido    | Vázio |
|**Available hours**  | Válido    | Vázio |
|**Price per hour**  | Válido    | Vázio |
|**Cancellation period**  | Válido    | Vázio |
|**Request to admin**  | Submit  | Submit    |
|**Pós condição**  | Sistema envia solicitação para admin | Erro dados devem ser preenchidos  |


# Fluxo Principal

| **Count** | 001 |
---- | ----
| **Criticidade** | Alta |
| **Localizacao:** | Aplicação |
| **Objetos de Teste:** | Cadastro de playground |
| **Casos de Teste:** | Cadastro de playground com campos preenchidos |
| **Pré-Condição:** | Conta criada com a role "Playground Owner" |
| **Procedimento:** | 1. Entrar na tela de cadastro de playground> 2. Inserir um valor válido para campo o "Location" > 3.  Inserir um valor válido para o campo "Size" > 4. Inserir um valor válido para campo o "Available Hours" > 5. Inserir um valor válido para o campo "Price per hour" > 6. Inserir um valor válido para o campo "Cancellation period" > 8. Clicar no botão "Send request to admin" |
| **Resultado Esperado:** | Requisição de cadastro de playground seja enviado com sucesso ao admin |
| **Resultado Obtido:** | Requisição de cadastro de playground enviado com sucesso ao admin |

# Fluxo Exceção

| **Count** | 002 |
---- | ----
| **Criticidade** | Alta |
| **Localizacao:** | Aplicação |
| **Objetos de Teste:** | Cadastro de playground |
| **Casos de Teste:** | Cadastro de playground sem preencher os campos |
| **Pré-Condição:** | Conta criada com o role "Playground Owner" |
| **Procedimento:** | 1. Entrar na tela de cadastro de playground> 2. Clicar no botão "Send request to admin" |
| **Resultado Esperado:** | Requisição de cadastro de playground não seja enviado ao admin e aviso de erro ao usuário |
| **Resultado Obtido:** | Requisição de cadastro de playground não foi enviado ao admin e usuário informado do erro |