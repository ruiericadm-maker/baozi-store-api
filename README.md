🥟 Baozi Store API
Este repositório contém o código-fonte da API REST da Baozi Store, desenvolvida como atividade prática para a disciplina de Desenvolvimento Web Back-End.

A API permite o controle básico de clientes, produtos e pedidos de uma pequena loja de pãozinho chinês, utilizando as melhores práticas do ecossistema Java.

🚀 Tecnologias Utilizadas
Java 17

Spring Boot (v3.x/4.x)

Spring Data JPA (Hibernate)

SQL Server (Banco de dados relacional)

Maven (Gerenciador de dependências)

Postman (Testes de requisições)

⚙️ Arquitetura
O projeto segue o padrão MVC (Model-View-Controller) do Spring, organizado nos seguintes pacotes:

model: Contém as entidades mapeadas para o banco de dados (Cliente, Produto, Pedido).

repository: Interfaces que estendem o JpaRepository para operações de CRUD.

controller: Classes que expõem os endpoints REST e gerenciam as requisições HTTP.

🗄️ Modelo de Dados (DER)
O sistema possui três entidades principais:

Cliente: id, nome, clienteDesde.

Produto: id, nome, preco, estoque.

Pedido: id, cliente (ManyToOne), produto (ManyToOne), quantidade.

🔌 Endpoints da API
A API roda por padrão na porta 8080 (http://localhost:8080).

👤 Clientes
POST /clientes - Cadastrar um novo cliente

GET /clientes - Listar todos os clientes

GET /clientes/{id} - Buscar cliente por ID

DELETE /clientes/{id} - Apagar cliente por ID

📦 Produtos
POST /produtos - Cadastrar um novo produto

GET /produtos - Listar todos os produtos

GET /produtos/{id} - Buscar produto por ID

DELETE /produtos/{id} - Apagar produto por ID

🛒 Pedidos
POST /pedidos - Registrar um novo pedido

GET /pedidos - Listar todos os pedidos

GET /pedidos/{id} - Buscar pedido por ID

DELETE /pedidos/{id}
 - Apagar pedido por ID

🛠️ Como executar o projeto
Pré-requisitos
Java 17 ou superior instalado.

SQL Server rodando localmente.

Ter criado um banco de dados vazio chamado baozi_store.

Configuração do Banco (application.properties)
properties
spring.datasource.url=jdbc:sqlserver://localhost:1433;databaseName=baozi_store;encrypt=true;trustServerCertificate=true;integratedSecurity=false;
spring.datasource.username=sa
spring.datasource.password=sua_senha_aqui
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
Executando a aplicação
No terminal, na raiz do projeto, execute:

bash
# No Windows
mvnw.cmd spring-boot:run

# No Linux/Mac
./mvnw spring-boot:run
A aplicação estará disponível em http://localhost:8080.

Desenvolvido para a atividade prática de Desenvolvimento Web Back-End.
