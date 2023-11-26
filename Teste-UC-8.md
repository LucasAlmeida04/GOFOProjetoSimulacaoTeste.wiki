|  **Cenário 1** | Fluxo principal | - |
|-------------|-------------|-------------|
|**Cenário 2**  | Fluxo principal  | Fluxo exceção  |

# Fluxo Principal

| **Count** | 001 |
---- | ----
| **Criticidade** | Baixa |
| **Objetos de Teste:** | Aplicação |
| **Casos de Teste:** | Criar time |
| **Pré-Condição:** | Estar logado e conta criada com a role "Player" |
| **Procedimento:** |1. Acessar o perfil de outro "Player" > 2. Clicar no botão "Add to team". |
| **Resultado Esperado:** | Sistema envia email para o player convidado e envia replay para o lider do time.


# Fluxo Exceção

| **Count** | 002 |
---- | ----
| **Criticidade** | Baixa |
| **Objetos de Teste:** | Aplicação |
| **Casos de Teste:** | Falha ao criar time |
| **Pré-Condição:** | Estar logado e conta criada com a role "Player" |
| **Procedimento:** |1. Acessar o perfil de outro "Player" > 2. Clicar no botão "Add to team". |
| **Resultado Esperado:** | Sistema envia email para o player convidado, mas não envia replay para o lider do time.