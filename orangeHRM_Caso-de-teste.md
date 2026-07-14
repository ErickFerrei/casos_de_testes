# Casos de Teste - OrangeHRM


**Módulo:** Login 
**Autor:** ERICK LEANDRO DE OLIVEIRA FERREIRA  
**Data:** 14/07/2026

---

# Caso de Teste-001 - Realizar login com credenciais válidas

## Objetivo

Validar que um usuário cadastrado consiga acessar o sistema utilizando credenciais válidas.

## Pré-condição

- Sistema disponível.
- Usuário cadastrado e ativo.
- Estar na tela de login.

## Passos (Steps)

1. Acessar a tela de login.
2. Informar o usuário **Admin**.
3. Informar a senha **admin123**.
4. Clicar no botão **Login**.

## Resultado Esperado

O sistema deve autenticar o usuário e redirecioná-lo para o Dashboard, exibindo a página inicial sem mensagens de erro.

---

# Caso de Teste-002 - Realizar login com senha inválida

## Objetivo

Validar que o sistema não permita autenticação utilizando uma senha incorreta.

## Pré-condição

- Sistema disponível.
- Usuário cadastrado.

## Passos (Steps)

1. Acessar a tela de login.
2. Informar o usuário **Admin**.
3. Informar uma senha inválida.
4. Clicar no botão **Login**.

## Resultado Esperado

O sistema deve impedir o acesso e exibir a mensagem **"Invalid credentials"**.

---

# Caso de Teste-003 - Realizar login com usuário inexistente

## Objetivo

Validar que usuários inexistentes não consigam acessar o sistema.

## Pré-condição

- Sistema disponível.

## Passos (Steps)

1. Acessar a tela de login.
2. Informar um usuário inexistente.
3. Informar qualquer senha.
4. Clicar no botão **Login**.

## Resultado Esperado

O sistema deve impedir o login e apresentar a mensagem **"Invalid credentials"**.

---

# Caso de Teste-004 - Realizar login sem preencher os campos

## Objetivo

Validar que os campos obrigatórios sejam corretamente validados.

## Pré-condição

- Sistema disponível.
- Estar na tela de login.

## Passos (Steps)

1. Deixar os campos **Username** e **Password** vazios.
2. Clicar no botão **Login**.

## Resultado Esperado

O sistema deve impedir a autenticação e exibir a mensagem **"Required"** abaixo dos campos obrigatórios.

---

# Caso de Teste-005 - Realizar login informando apenas o usuário

## Objetivo

Validar que o sistema não permita login quando apenas o usuário for informado.

## Pré-condição

- Sistema disponível.

## Passos (Steps)

1. Informar o usuário **Admin**.
2. Deixar o campo **Password** vazio.
3. Clicar no botão **Login**.

## Resultado Esperado

O sistema deve impedir o login e exibir a mensagem **"Required"** no campo de senha.

---

# Caso de Teste-006 - Realizar login informando apenas a senha

## Objetivo

Validar que o sistema não permita login quando apenas a senha for informada.

## Pré-condição

- Sistema disponível.

## Passos (Steps)

1. Deixar o campo **Username** vazio.
2. Informar a senha **admin123**.
3. Clicar no botão **Login**.

## Resultado Esperado

O sistema deve impedir o login e exibir a mensagem **"Required"** no campo de usuário.

---

# Caso de Teste-007 - Validar funcionamento do botão Login

## Objetivo

Validar que o botão **Login** execute a autenticação após o preenchimento das credenciais.

## Pré-condição

- Sistema disponível.
- Usuário válido.

## Passos (Steps)

1. Informar usuário válido.
2. Informar senha válida.
3. Clicar no botão **Login**.

## Resultado Esperado

O sistema deve autenticar o usuário e direcioná-lo para o Dashboard.

---

# Caso de Teste-008 - Validar logout do sistema

## Objetivo

Validar que o usuário consiga encerrar sua sessão corretamente.

## Pré-condição

- Usuário autenticado.

## Passos (Steps)

1. Clicar no menu do perfil.
2. Selecionar a opção **Logout**.

## Resultado Esperado

O sistema deve finalizar a sessão e redirecionar o usuário para a tela de login.

---

# Caso de Teste-009 - Validar acesso direto ao Dashboard sem autenticação

## Objetivo

Validar que usuários não autenticados não consigam acessar páginas protegidas.

## Pré-condição

- Usuário não autenticado.

## Passos (Steps)

1. Copiar a URL do Dashboard.
2. Abrir uma nova guia.
3. Acessar diretamente a URL.

## Resultado Esperado

O sistema deve redirecionar automaticamente para a tela de login.

---

# Caso de Teste-010 - Validar retorno para tela de login após logout

## Objetivo

Validar que, após realizar o logout, o usuário não consiga retornar às páginas internas utilizando o botão "Voltar" do navegador.

## Pré-condição

- Usuário autenticado.

## Passos (Steps)

1. Efetuar login.
2. Realizar logout.
3. Clicar no botão "Voltar" do navegador.

## Resultado Esperado

O sistema deve manter o usuário deslogado e exibir novamente a tela de login.