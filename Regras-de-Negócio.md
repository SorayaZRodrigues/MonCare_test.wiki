Regras de Negócio — MonCare

Paciente
O paciente deve estar cadastrado para acessar o sistema
O login só é permitido com email e senha válidos
O paciente deve possuir um endereço cadastrado antes de solicitar atendimento 

Autenticação
O sistema deve validar email e senha no login
Caso inválidos → exibir mensagem: "Invalid credentials"
Após login válido:
Deve gerar um token JWT
O usuário deve permanecer autenticado até logout
Rotas protegidas exigem token válido

Serviços
O sistema deve listar todos os serviços disponíveis
Cada serviço deve possuir:
Nome
descrição
O paciente deve selecionar um serviço antes de solicitar atendimento

Agendamento / Atendimento
O paciente deve estar logado para solicitar atendimento
O paciente deve possuir endereço cadastrado
O paciente deve selecionar:
Um serviço
Sintomas / observações (opcional ou obrigatório — depende da tua regra)
O sistema deve validar:
Se o serviço existe
Se os dados enviados são válidos
Após criação:
O atendimento deve ser salvo
Deve aparecer em "Meus atendimentos"

Visualização de Atendimentos
O paciente pode visualizar:
Lista de atendimentos
Status (se existir)
Histórico

Regras de Erro
Se usuário tentar logar com dados inválidos → erro de credenciais
Se tentar solicitar atendimento sem endereço → erro obrigatório
Se enviar dados inválidos → erro de validação

Segurança
Rotas protegidas exigem token JWT
Usuário não autenticado não pode:
Ver dashboard
Ver serviços
Criar atendimentos
