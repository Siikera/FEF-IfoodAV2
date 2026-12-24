# iFood — API de Delivery (Projeto Acadêmico)

API REST que simula o domínio de um aplicativo de delivery de comida, desenvolvida como projeto acadêmico (avaliação do 4º semestre) na FEF (UNIFEF).

## Funcionalidades

CRUD completo, com validação e tratamento padronizado de erros, para as entidades do domínio:

- **Clientes** e **estabelecimentos**
- **Produtos** e **grupos de produto** (com tipo e status do produto)
- **Pedidos**, com valor, tempo de espera, status (pendente, em trânsito, entregue) e tipo de entrega, relacionando cliente, estabelecimento, produto e entregador
- **Entregadores** e **veículos**

A documentação interativa da API fica disponível via Swagger UI (springdoc-openapi).

## Tecnologias

- Java 17
- Spring Boot 3.3.5 (Web, Data JPA, Validation)
- PostgreSQL (perfil dev) e H2 (perfil test)
- springdoc-openapi (Swagger UI)
- Maven

## Como executar

Pré-requisito: JDK 17.

```bash
./mvnw spring-boot:run
```

## Estrutura do projeto

```
src/main/java/com/trabalho/ifood/
├── config/        # Configurações dos perfis dev/test e Swagger
├── domains/       # Entidades, DTOs e enums
├── repositories/  # Spring Data JPA
├── resources/     # Controllers REST e tratamento de exceções
└── services/      # Regras de negócio
```

## Autor

Mateus Tomaz Siqueira — [@Siikera](https://github.com/Siikera)
