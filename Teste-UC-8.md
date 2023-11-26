|  **Cenário 1** | Fluxo principal | - |
|-------------|-------------|-------------|
|**Cenário 2**  | Fluxo principal  | Fluxo exceção  |

# Tabela de decisão

| **ID** | 1 | 2 |
|-------------|-------------|-------------|
|**Player invite**  | Válido  | Válido  |
|**Player email**  | Enviado | Enviado |
|**Team leader email**  | Enviado | Nãoo enviado|
|**Add to team**  | Submit    | Submit    |
|**Pós condição**  | Emails são enviados e é aguardado confirmação para criação do time   | Time não é criado  |

# Fluxo Principal

| **Count** | 001 |
---- | ----
| **Criticidade** | Baixa |
| **Localizacao:** | Aplicação |
| **Objetos de Teste:** | Criar time |
| **Casos de Teste:** | Criar time |
| **Pré-Condição:** | Estar logado e conta criada com a role "Player" |
| **Procedimento:** |1. Acessar o perfil de outro "Player" > 2. Clicar no botão "Add to team". |
| **Resultado Esperado:** | Sistema envia email para o player convidado e envia replay para o lider do time.


# Fluxo Exceção

| **Count** | 002 |
---- | ----
| **Criticidade** | Baixa |
| **Localizacao:** | Aplicação |
| **Objetos de Teste:** | Criar time |
| **Casos de Teste:** | Falha ao criar time |
| **Pré-Condição:** | Estar logado e conta criada com a role "Player" |
| **Procedimento:** |1. Acessar o perfil de outro "Player" > 2. Clicar no botão "Add to team". |
| **Resultado Esperado:** | Sistema envia email para o player convidado, mas não envia replay para o lider do time.