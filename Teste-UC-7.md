|  **Cenário 1** | Fluxo principal | - |
|-------------|-------------|-------------|
|**Cenário 2**  | Fluxo principal  | Fluxo exceção  |

# Tabela de decisão

| **ID** | 1 | 2 |
|-------------|-------------|-------------|
|**Admin response**  | Resolvido    | Nao resolvido |
|**Send**  | Submit  | Submit    |
|**Pós condição**  |  Problema resolvido  | Problema não resolvido e playground deletado  |

# Fluxo Principal

| **Count** | 001 |
---- | ----
| **Criticidade** | Baixa |
| **Localizacao:** | Aplicação |
| **Objetos de Teste:** |  Reportar problema |
| **Casos de Teste:** | Reportar problema que pode ser resolvido |
| **Pré-Condição:** | Estar logado e conta criada com a role "Player" |
| **Procedimento:** |1. Acessar a tela "Playground Reporting" > 2. Clicar no campo "Enter Your Problem Here". > 3. Digita o problema encontrado. > 4. Clica no botão "Send". |
| **Resultado Esperado:** | Problema reportado é enviado ao admin, o mesmo resolve problema ativa novamente o playground e envia mensagem ao usuário avisando que o problema foi resolvido.

| **Count** | 002 |
---- | ----
| **Criticidade** | Baixa |
| **Localizacao:** | Aplicação |
| **Objetos de Teste:** |  Reportar problema |
| **Casos de Teste:** | Reportar problema que não pode ser resolvido |
| **Pré-Condição:** | Estar logado e conta criada com a role "Player" |
| **Procedimento:** |1. Acessar a tela "Playground Reporting" > 2. Clicar no campo "Enter Your Problem Here". > 3. Digita o problema encontrado. > 4. Clica no botão "Send". |
| **Resultado Esperado:** | Problema reportado é enviado ao admin, o mesmo não consegue resolve problema, envia mensagem para usuário avisando que não pode resolver o problema e deleta o playground em questão.