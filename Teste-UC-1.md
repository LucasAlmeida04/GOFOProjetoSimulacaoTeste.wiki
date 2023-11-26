|  **Cenário 1** | Fluxo principal | - |
|-------------|-------------|-------------|
|**Cenário 2**  | Fluxo principal  | Fluxo exceção  |

# Tabela de decisão

| **ID** | 1 | 2 |
|-------------|-------------|-------------|
|**User Name**  | Válido  | Válido  |
|**Password**  | Válido    | Válido  |
|**E-mail**  | Válido    | Inválido  |
|**Phone number**  | Válido    | Válido  |
|**Role**  | Selecionado  | Selecioando  |
|**Continue**  | Submit  | Submit    |
|**Pós condição**  | Sistema salva os dados  | Erro dados invalidos  |

# Tabela de Ação
| **Notificar campo inválido** | N | S |
|-------------|-------------|-------------|

# Fluxo Principal

| **Count** | 001 |
---- | ----
| **Criticidade** | Alta |
| **Localizacao:** | Aplicação |
| **Objetos de Teste:** | Cadastro de usuário |
| **Casos de Teste:** | Cadastro de usuário |
| **Pré-Condição:** | - |
| **Procedimento:** | 1. Entrar na tela de registro > 2. Inserir um valor válido para campo "User Name" > 3.  Inserir um valor válido para campo "Password" > 4. Inserir um valor válido para campo "E-mail" > 5. Inserir um valor válido para o campo "Phone Number" > 6. Selecionar entre as opções "Player" ou "Playground Owner" no campo "Role. > 7. Clicar no botão "Continue" |
| **Resultado Esperado:** | Cadastro do usuário seja criado com sucesso |

# Fluxo Exceção

| **Count** | 002 |
---- | ----
| **Criticidade** | Alta |
| **Localizacao:** | Aplicação |
| **Objetos de Teste:** | Cadastro de usuário |
| **Casos de Teste:** | Registro de usuário com dados incorretos |
| **Pré-Condição:** | - |
| **Procedimento:** | 1. Entrar na tela de registro > 2. Inserir um valor válido para campo "User Name" > 3.  Inserir um valor válido para campo "Password" > 4. Inserir um valor inválido para campo "E-mail" > 5. Inserir um valor válido para o campo "Phone Number" > 6. Selecionar entre as opções "Player" ou "Playground Owner" no campo "Role. > 7. Clicar no botão "Continue" |
| **Resultado Esperado:** | Cadastro do usuário seja negado por causa do campo "E-mail" estar preenchido incorretamente |