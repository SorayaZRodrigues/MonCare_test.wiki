CT-01 — Cadastro de paciente válido

Pré-condição:
API em execução

Passos:
1. Enviar POST /auth/register/patient
2. Informar nome, email e senha válidos

Resultado esperado:
Status 201 e usuário criado

---

CT-02 — Login com credenciais válidas

Passos:
1. Enviar POST /auth/login
2. Informar email e senha corretos

Resultado esperado:
Status 200 e retorno de token

---

CT-03 — Login com senha incorreta

Passos:
1. Enviar POST /auth/login
2. Informar senha inválida

Resultado esperado:
Status 401

---

CT-04 — Criar atendimento sem token

Passos:
1. Enviar POST /appointments sem autenticação

Resultado esperado:
Status 401

---

CT-05 — Acessar atendimento de outro usuário

Passos:
1. Criar atendimento com usuário A
2. Tentar acessar com usuário B

Resultado esperado:
Status 403 (Proibido)

---

CT-06 — Cancelar atendimento válido

Passos:
1. Criar atendimento
2. Enviar PATCH /appointments/:id/cancel

Resultado esperado:
Status 200 e atendimento cancelado