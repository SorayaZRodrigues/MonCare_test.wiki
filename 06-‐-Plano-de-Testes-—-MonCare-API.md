1. Objetivo
Validar a API do sistema MonCare, garantindo que os endpoints principais funcionem conforme as regras de negócio, com foco em autenticação, autorização, cadastro, serviços e atendimentos.

2. Escopo
Serão testados os seguintes módulos da API:

- Autenticação
- Cadastro de paciente
- Login
- Serviços disponíveis
- Criação de atendimento
- Consulta de atendimento
- Cancelamento de atendimento
- Regras de autorização por perfil

3. Fora de escopo
- Frontend
- Testes de interface
- Testes de performance
- Integração com banco de dados real
- Integração com serviços externos

4. Ferramentas
- Swagger
- Mocha
- Chai
- Supertest
- Mochawesome

5. Estratégia de testes
Os testes serão focados na API, utilizando testes automatizados para validar respostas, status HTTP, regras de negócio e cenários de erro.

6. Tipos de teste
- Testes funcionais de API
- Testes negativos
- Testes de autenticação
- Testes de autorização
- Testes exploratórios com base em test charter

7. Critérios de entrada
- API rodando localmente
- Swagger disponível
- Dependências instaladas
- Endpoints principais implementados

8. Critérios de saída
- Principais endpoints testados
- Cenários positivos e negativos validados
- Bugs documentados
- Relatório Mochawesome gerado

9. Riscos
- Regras de negócio incompletas
- Mensagens de erro pouco claras
- Falhas de autorização entre usuários
- Dados em memória serem perdidos ao reiniciar o servidor

10. Evidências
As evidências poderão incluir:

- Resultados no terminal
- Relatório Mochawesome
- Prints do Swagger
- Bugs registrados na Wiki