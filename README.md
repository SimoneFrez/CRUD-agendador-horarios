# Agendador de Horários (CRUD Spring Boot)
Este projeto é um CRUD funcional de agendamento de serviços, ideal para pequenos negócios como salões de beleza, barbearias ou clínicas
<p> O objetivo principal é substituir agendas de papel por um sistema digital onde é possível gerenciar horários, clientes e serviços de forma eficiente
</p>

# 🚀 Tecnologias Utilizadas
O projeto foi desenvolvido utilizando as versões mais recentes das tecnologias Java para garantir um portfólio atualizado
<b><p>
 Java 21
 <p>
 Spring Boot 4.0.2 (Versão Latest)
 <p>
 Spring Data JPA (Persistência de dados)
 <p>  
 H2 Database (Banco de dados em memória para facilitar testes rápidos)
 <p> 
 Lombok (Para redução de código boilerplate como getters e setters)
 <p>  
 Spring Web (Criação de API REST)
 <p></b>
   
# 🏗️ Arquitetura do Projeto
Foi adotada uma arquitetura de camadas simples, focada em clareza e facilidade de explicação para recrutadores
<p>
<b>Controller: Responsável por receber as requisições HTTP externas
<p>
<b>Service: Onde reside toda a "pesada" regra de negócio e validações
<p>
<b>Repository: Camada de abstração para conexão e operações com o banco de dados
<p>
<b>Entity/Infrastructure: Definição da tabela do banco de dados e configurações de infraestrutura
</p>

# ⚙️ Funcionalidades e Regras de Negócio
O sistema realiza um CRUD completo com validações inteligentes
<p>
Agendamento (Create): Permite marcar um serviço. Possui uma regra de negócio que não permite agendamentos em horários conflitantes
. O sistema valida um intervalo de 1 hora entre cada atendimento para garantir que o profissional esteja disponível
<p>
Consulta Diária (Read): É possível buscar todos os agendamentos de um dia específico, facilitando a visualização da agenda do salão
<p>
Atualização (Update): Permite alterar dados de um agendamento existente (como cliente ou horário) buscando pelo registro original
<p>
Cancelamento (Delete): Remoção de agendamentos através do nome do cliente e horário marcado
.
  
# 🛠️ Como Executar
Certifique-se de ter o Java 21 instalado.
Clone o repositório.
Execute a aplicação através da sua IDE (como IntelliJ) ou via terminal usando Maven
.
A API estará disponível em http://localhost:8080/agendamentos
.
O console do banco de dados H2 pode ser acessado em http://localhost:8080/h2-console (Username: SA, Password: vazio)
.
# 📡 Endpoints Principais
<b><p>
POST /agendamentos: Salva um novo agendamento
<p>
GET /agendamentos?data=YYYY-MM-DD: Retorna a lista de agendamentos do dia
<p>
PUT /agendamentos: Altera um agendamento existente
<p>
DELETE /agendamentos: Remove um agendamento
<p>
</b>

--------------------------------------------------------------------------------
