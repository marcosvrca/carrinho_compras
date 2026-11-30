# Carrinho de compras

Aplicação web em **Spring Boot** (Java 21) para um fluxo de carrinho e finalização de venda, com autenticação (Spring Security), templates **Thymeleaf**, JPA e banco **H2** (demo).

Há uma issue aberta com pontos de ajuste: [issue #1](https://github.com/marcosvrca/carrinho_compras/issues/1).

## Stack

- Java 21, Spring Boot (Web, Data JPA, Security, Validation, Mail)
- Thymeleaf + thymeleaf-extras-springsecurity6
- H2 (desenvolvimento)
- Maven Wrapper e Dockerfile

## Como executar

### Com Maven

```bash
./mvnw spring-boot:run
```

No Windows: `mvnw.cmd spring-boot:run`.

A aplicação sobe na porta padrão do Spring Boot (`8080`), salvo configuração em `application.properties` / `application.yml`.

### Com Docker

```bash
docker build -t carrinho-compras .
docker run --rm -p 8080:8080 carrinho-compras
```

## Estrutura

```
src/           código Java, templates e recursos
Dockerfile     imagem da aplicação
pom.xml        dependências Maven
mvnw, mvnw.cmd Maven Wrapper
```

Não commite senhas ou chaves neste repositório. Use variáveis de ambiente ou um arquivo local ignorado pelo Git para qualquer credencial de e-mail ou de produção.
