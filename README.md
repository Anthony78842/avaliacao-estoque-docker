📦 Sistema de Controle de Estoque com Docker
Projeto de gerenciamento de estoque desenvolvido em PHP e MySQL, utilizando Docker e Docker Compose para facilitar a configuração e execução do ambiente.

🚀 Tecnologias utilizadas
PHP 8.2 – Desenvolvimento da aplicação.
Apache – Servidor web.
MySQL 8.0 – Banco de dados.
Docker – Containerização da aplicação.
Docker Compose – Orquestração dos containers.
PDO / MySQLi – Conexão com o banco de dados.
📁 Estrutura do projeto

text
avaliacao-estoque-docker/
│
├── Dockerfile
├── docker-compose.yml
├── banco.sql
├── config.php
├── index.php
└── README.md
Descrição dos arquivos

Arquivo	Descrição
Dockerfile	Configuração da imagem PHP com Apache e extensões para MySQL.
docker-compose.yml	Configuração dos containers da aplicação e do banco de dados.
banco.sql	Criação do banco, tabela e inserção de dados iniciais.
config.php	Configuração da conexão com o banco de dados.
index.php	Arquivo principal da aplicação.
⚙️ Pré-requisitos
Antes de executar o projeto, é necessário ter instalado:

Docker
Docker Compose
🔧 Como executar o projeto
1. Clonar o repositório

bash
git clone https://github.com/Anthony78842/avaliacao-estoque-docker.git
2. Acessar a pasta do projeto

bash
cd avaliacao-estoque-docker
3. Construir e iniciar os containers
Execute:


bash
docker compose up -d --build
Esse comando irá:

Construir a imagem da aplicação PHP com Apache.
Criar o container da aplicação.
Criar o container do MySQL 8.0.
Configurar a conexão entre os serviços.
Criar o banco de dados e importar o arquivo banco.sql na inicialização do banco.
4. Acessar a aplicação
Após iniciar os containers, acesse pelo navegador:

http://localhost:8080

🗄️ Banco de dados
O projeto utiliza o MySQL 8.0.

Configurações atuais:


Configuração	Valor
Host	db
Usuário	root
Senha	root
Banco de dados	db_estoque_ti
Porta externa da aplicação	8080
Porta interna do Apache	80
Estrutura da tabela
O banco possui a tabela equipamentos, com os seguintes campos:


Campo	Descrição
id	Identificador do equipamento.
patrimonio	Número de patrimônio.
descricao	Descrição do equipamento.
laboratorio	Laboratório onde está localizado.
quantidade	Quantidade disponível.
data_cadastro	Data de cadastro do equipamento.
O arquivo banco.sql também contém registros iniciais para facilitar os testes.

🐳 Comandos Docker úteis
Visualizar os containers em execução:


bash
docker compose ps
Visualizar os logs:


bash
docker compose logs -f
Parar os containers:


bash
docker compose down
Parar e remover os containers, incluindo os volumes e os dados do banco:


bash
docker compose down -v
Reconstruir e iniciar o ambiente:


bash
docker compose up -d --build
Atenção: o comando docker compose down -v remove também os dados persistidos no volume do MySQL.
💾 Persistência de dados
O projeto utiliza um volume Docker chamado dados_mysql, responsável por manter os dados do banco de dados mesmo após a parada ou remoção dos containers.

O script banco.sql é executado automaticamente na inicialização de um banco de dados vazio.

🎯 Objetivo do projeto
O objetivo deste projeto é demonstrar a criação e execução de uma aplicação PHP integrada ao MySQL, utilizando Docker para configurar e isolar o ambiente de desenvolvimento, facilitando sua instalação e execução em diferentes máquinas.

Desenvolvido por: Anthony78842

Repositório: https://github.com/Anthony78842/avaliacao-estoque-docker
