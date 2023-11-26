|  **Cenário 1** | Fluxo principal | - |
|-------------|-------------|-------------|
|**Cenário 2**  | Fluxo principal  | Fluxo exceção  |

|  **Cenário 1** | Fluxo principal | - |
|-------------|-------------|-------------|
|**Cenário 2**  | Fluxo principal  | Fluxo exceção  |


| **Count** | 001 |
---- | ----
| **Criticidade** | Alta |
| **Objetos de Teste:** | Aplicação |
| **Casos de Teste:** | Registro de usuário |
| **Pré-Condição:** | - |
| **Procedimento:** | 1. Entrar na tela de registro > 2. Inserir um valor válido para campo "User Name" > 3.  Inserir um valor válido para campo "Password" > 4. Inserir um valor válido para campo "E-mail" > 5. Inserir um valor válido para o campo "Phone Number" > 6. Selecionar entre as opções "Player" ou "Playground Owner" no campo "Role. > 7. Clicar no botão "Continue" |
| **Resultado Esperado:** | Cadastro do usuário seja criado com sucesso |
| **Resultado Obtido:** | Cadastro do usuário criado com sucesso |

| **Count** | 002 |
---- | ----
| **Criticidade** | Alta |
| **Objetos de Teste:** | Aplicação |
| **Casos de Teste:** | Registro de usuário |
| **Pré-Condição:** | - |
| **Procedimento:** | 1. Entrar na tela de registro > 2. Inserir um valor válido para campo "User Name" > 3.  Inserir um valor válido para campo "Password" > 4. Inserir um valor inválido para campo "E-mail" > 5. Inserir um valor válido para o campo "Phone Number" > 6. Selecionar entre as opções "Player" ou "Playground Owner" no campo "Role. > 7. Clicar no botão "Continue" |
| **Resultado Esperado:** | Cadastro do usuário seja negado por causa do campo "E-mail estar preenchido incorretamente |
| **Resultado Obtido:** | Cadastro do usuário não foi criado pelo campo "E-mail" estar incorretamente|