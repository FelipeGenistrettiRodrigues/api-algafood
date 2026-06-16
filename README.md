# 🚚 Delivery Orders API

API REST para gerenciamento de pedidos de delivery desenvolvida com **Spring Boot**, utilizando **Spring Data JPA**, **Flyway** e **PostgreSQL** para persistência e versionamento do banco de dados.

---

## 🛠️ Tecnologias Utilizadas

- Java
- Spring Boot
- Spring Data JPA
- PostgreSQL
- Flyway
- Maven

---

## 📖 Sobre o Projeto

Este projeto foi desenvolvido com o objetivo de praticar conceitos de desenvolvimento backend utilizando o ecossistema Spring.

A aplicação utiliza:

- **Spring Boot** para criação da API REST;
- **Spring Data JPA** para acesso e manipulação dos dados;
- **PostgreSQL** como banco de dados relacional;
- **Flyway** para gerenciamento e versionamento das migrações do banco.


## 🗄️ Banco de Dados

O projeto utiliza PostgreSQL para armazenamento dos dados e Flyway para controle das alterações no banco de dados através de migrações versionadas.

As migrações são executadas automaticamente durante a inicialização da aplicação.

---

## 🚀 Como Executar

### Pré-requisitos

- Java instalado
- Maven instalado
- PostgreSQL em execução

### Clone o repositório

```bash
git clone <https://github.com/FelipeGenistrettiRodrigues/api-algafood>
```

### Acesse a pasta do projeto

```bash
cd delivery-orders-api
```

### Execute a aplicação

```bash
mvn spring-boot:run
```

Ou gere o pacote da aplicação:

```bash
mvn clean package
```

e execute:

```bash
java -jar target/*.jar
```

---

## ⚙️ Configuração

As configurações da aplicação podem ser ajustadas nos arquivos localizados em:

```text
src/main/resources/
```

Exemplo:

```text
application.properties
```

ou

```text
application.yml
```

---

## 🧪 Testes

Para executar os testes do projeto:

```bash
mvn test
```

---

## 📚 Objetivos de Aprendizado

Este projeto foi desenvolvido para aprofundar conhecimentos em:

- Desenvolvimento de APIs REST
- Spring Boot
- Persistência de dados com JPA
- Banco de dados PostgreSQL
- Versionamento de banco com Flyway
- Boas práticas de desenvolvimento backend

---

## 👨‍💻 Autor

Desenvolvido para fins de estudo e aprimoramento em desenvolvimento backend com Java e Spring Boot.
