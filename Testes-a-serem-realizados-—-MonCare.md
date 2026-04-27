Objetivo
Documentar os testes planejados para validar a API e o frontend do MonCare, usando as tecnologias estudadas no curso de Mentoria de QA Tester.

1. Testes manuais

Fluxos principais
- Cadastro de paciente com dados válidos
- Login com credenciais válidas
- Login com credenciais inválidas
- Listagem de serviços disponíveis
- Criação de solicitação de atendimento
- Visualização de atendimentos criados
- Logout do sistema

Validações negativas
- Cadastro sem nome
- Cadastro sem e-mail
- Cadastro sem senha
- Login com senha incorreta
- Solicitação sem serviço selecionado
- Solicitação sem sintomas/observações
- Solicitação sem endereço cadastrado

2. Testes por heurísticas

As heurísticas serão usadas para explorar o sistema além dos fluxos esperados.

Exemplos
- Inserir dados inválidos nos formulários
- Tentar criar atendimento sem estar logado
- Testar campos vazios
- Testar textos muito longos
- Testar navegação entre telas
- Verificar mensagens de erro e sucesso
- Testar comportamento após logout
- Testar atualização da página mantendo ou perdendo autenticação

3. Testes de API com Mocha, Chai e Supertest

Endpoints prioritários
- `POST /auth/register/patient`
- `POST /auth/login`
- `GET /services`
- `POST /appointments`
- `GET /appointments/{id}`

Cenários
- Deve cadastrar paciente com sucesso
- Não deve cadastrar paciente sem campos obrigatórios
- Deve realizar login com credenciais válidas
- Não deve realizar login com credenciais inválidas
- Deve listar serviços disponíveis
- Deve bloquear criação de atendimento sem token
- Deve bloquear criação de atendimento sem endereço cadastrado
- Deve retornar erro ao buscar atendimento inexistente

4. Relatórios com Mochawesome

Os testes automatizados da API devem gerar relatório visual usando Mochawesome.

Objetivo do relatório
- Mostrar quantidade de testes executados
- Mostrar testes aprovados
- Mostrar testes falhados
- Facilitar apresentação dos resultados ao professor

5. Testes de frontend com Cypress

Fluxos principais no frontend
- Acessar tela de login
- Cadastrar paciente
- Fazer login
- Visualizar dashboard
- Visualizar serviços disponíveis
- Tentar criar solicitação de atendimento
- Validar mensagem de erro quando endereço não está cadastrado
- Fazer logout

Cenários de interface
- Deve exibir mensagem de erro para login inválido
- Deve redirecionar para dashboard após login válido
- Deve carregar serviços após login
- Deve bloquear acesso a telas internas sem autenticação
- Deve manter identidade visual MonCare
- Deve exibir mensagens compreensíveis ao usuário

6. Prioridade dos testes

Alta prioridade
- Login
- Cadastro de paciente
- Criação de atendimento
- Validação de endereço
- Proteção por token

Média prioridade
- Listagem de serviços
- Visualização de atendimentos
- Mensagens de erro

Baixa prioridade
- Ajustes visuais
- Responsividade
- Textos e descrições