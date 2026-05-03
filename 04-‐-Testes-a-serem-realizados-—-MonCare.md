Objetivo
Documentar os testes planejados para validar a API do sistema MonCare, como parte do curso de Mentoria de QA Tester.

---

Escopo
Os testes contemplam a validação dos principais endpoints da API, incluindo autenticação, serviços e agendamentos.

---

1. Testes de API (automatizados)

 Fluxos principais

- Cadastro de paciente com dados válidos (POST /auth/register/patient)
- Login com credenciais válidas (POST /auth/login)
- Login com credenciais inválidas
- Listagem de serviços disponíveis (GET /services)
- Criação de solicitação de atendimento (POST /appointments)
- Visualização de atendimentos criados (GET /appointments)
- Cancelamento de atendimento (PATCH /appointments/:id/cancel)

---

2. Validações negativas

- Cadastro sem nome (esperado: 400)
- Cadastro sem e-mail (esperado: 400)
- Cadastro sem senha (esperado: 400)
- Login com senha incorreta (esperado: 401)
- Acesso a endpoint sem autenticação (esperado: 401)
- Acesso a recurso de outro usuário (esperado: 403 - Proibido)
- Consulta de atendimento inexistente (esperado: 404)

---

3. Ferramentas utilizadas

- Mocha (framework de testes)
- Chai (assertions)
- Supertest (testes de API)
- Mochawesome (relatórios de execução)

---

4. Critérios de sucesso

- Todos os endpoints principais respondem corretamente para cenários positivos
- As validações de erro retornam os códigos HTTP esperados
- As regras de autorização são respeitadas (ex: 403 para acesso indevido)

---

5. Resultados esperados

- Garantir a confiabilidade da API
- Identificar falhas nas regras de negócio
- Validar o comportamento esperado dos endpoints