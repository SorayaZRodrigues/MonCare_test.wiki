Objetivo
Explorar a API MonCare para identificar falhas em autenticação, autorização, validação de dados e regras de negócio.

Escopo
- Cadastro de paciente
- Login
- Listagem de serviços
- Criação de atendimento
- Consulta de atendimento
- Cancelamento de atendimento

Foco da exploração
- Campos obrigatórios
- Tokens ausentes ou inválidos
- Acesso indevido a dados de outro usuário
- Regras de permissão por perfil
- Status HTTP retornados pela API

Ideias de testes
- Criar paciente com dados válidos
- Tentar cadastrar paciente sem nome, e-mail ou senha
- Fazer login com credenciais inválidas
- Acessar endpoints protegidos sem token
- Criar atendimento sem autenticação
- Consultar atendimento de outro paciente
- Cancelar atendimento inexistente
- Validar respostas 400, 401, 403 e 404

Riscos observados
- Usuário acessar dados de outro usuário
- API aceitar dados incompletos
- Mensagens de erro pouco claras
- Regras de negócio não documentadas

Critério de encerramento
A exploração será encerrada quando os principais fluxos da API forem testados e os comportamentos esperados e inesperados forem documentados.