# Sistema de Gerenciamento de Biblioteca (API REST + Frontend)

Este projeto consiste em uma solução full-stack para gerenciamento de acervo bibliotecário, desenvolvido como parte do currículo de Análise e Desenvolvimento de Sistemas. O sistema integra uma API RESTful no backend com uma interface de usuário para operações de CRUD (Create, Read, Update, Delete).

## Tecnologias Utilizadas

O projeto foi construído utilizando as seguintes tecnologias e padrões de engenharia de software:

* **Linguagem:** Java 17
* **Framework:** Spring Boot 3.2.0
* **Persistência:** Spring Data JPA / Hibernate
* **Banco de Dados:** H2 Database (In-Memory para desenvolvimento ágil)
* **Gerenciamento de Dependências:** Maven
* **Frontend:** HTML5, CSS3 e JavaScript (Vanilla)

## Arquitetura do Projeto

O backend segue o padrão arquitetural MVC (Model-View-Controller) dividido em camadas lógicas para garantir a separação de responsabilidades:

1.  **Entities:** Modelagem do domínio (Livro, Autor, Categoria) e mapeamento objeto-relacional (ORM).
2.  **Repository:** Interfaces que estendem JpaRepository para abstração do acesso a dados.
3.  **Service:** Camada responsável pelas regras de negócio e transações.
4.  **Controller:** Camada REST que expõe os endpoints HTTP e gerencia as requisições.

## Instruções de Execução

### Pré-requisitos
* Java JDK 17 ou superior instalado.
* Git instalado.

### Passos para Rodar

1.  Clone o repositório:
    git clone https://github.com/SEU-USUARIO/biblioteca-spring-manager.git
    cd biblioteca-spring-manager

2.  Execute a aplicação utilizando o Maven Wrapper (não é necessário ter o Maven instalado globalmente na máquina):
    
    Linux/Mac:
    ./mvnw spring-boot:run

    Windows:
    mvnw.cmd spring-boot:run

3.  Acesse a aplicação no navegador:
    * Frontend e API: http://localhost:8080
    * Console do Banco H2: http://localhost:8080/h2-console

## Documentação da API

A aplicação expõe os seguintes endpoints principais para consumo:

### Livros (/livros)
* GET /livros - Listagem completa do acervo.
* GET /livros/{id} - Busca detalhada de um livro por ID.
* POST /livros - Cadastro de novo livro.
* PUT /livros/{id} - Atualização de dados de um livro existente.
* DELETE /livros/{id} - Remoção de registro do banco de dados.

Exemplo de Payload (JSON) para criação de registro:
{
    "titulo": "O Código Da Vinci",
    "situacao": "Disponível",
    "categoria": { "id": 3 },
    "autores": [
        { "id": 1 }
    ]
}

### Autores (/autores) e Categorias (/categorias)
Endpoints padronizados para manutenção de autores e categorias literárias, seguindo os mesmos verbos HTTP e padrões REST listados acima.

## Dados Iniciais (Seed Data)
O sistema é inicializado automaticamente com uma massa de dados pré-configurada (via arquivo data.sql), contendo autores clássicos e categorias padrão. Isso permite a validação imediata das funcionalidades sem a necessidade de cadastros manuais prévios.

## Autor

* **Saulo Torres**
