<div align="center">

# 🛒 Spring Microservices E-commerce

**E-commerce em microsserviços com Spring Boot, em que pedido, pagamento e estoque conversam por eventos no RabbitMQ (saga coreografada).**

![Java](https://img.shields.io/badge/Java_17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.5-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-Gateway_·_Eureka_·_OpenFeign-6DB33F?style=flat-square&logo=spring&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus_+_Grafana-E6522C?style=flat-square&logo=prometheus&logoColor=white)

</div>

---

## 📌 Sobre o projeto

Uma loja virtual dividida em **5 serviços de negócio independentes** (usuários, produtos, estoque, pedidos e pagamentos), cada um com seu próprio banco PostgreSQL, atrás de um **API Gateway** com JWT e **circuit breaker**.

O ponto central é o fluxo de compra: quando um pedido é criado, nenhum serviço chama o outro diretamente. **Pedido, pagamento e estoque reagem a eventos** publicados no RabbitMQ, e o pedido muda de status conforme as respostas chegam. Assim, um serviço fora do ar não derruba o fluxo inteiro.

---

## 📸 Demonstração

| Swagger do Order Service | Filas no RabbitMQ | Login com JWT |
|---|---|---|
| ![Order](assets/photos/Order.png) | ![RabbitMQ](assets/photos/rabbitmq-dashboard.png) | ![JWT](assets/photos/insomnia-postman-auth.png) |

<details>
<summary>Ver o Swagger dos outros serviços</summary>

| User | Product | Inventory | Payments |
|---|---|---|---|
| ![User](assets/photos/user.png) | ![Product](assets/photos/Product.png) | ![Inventory](assets/photos/Inventory.png) | ![Payments](assets/photos/Payments.png) |

</details>

---

## ✨ Funcionalidades

- **Cadastro e login** com senha criptografada e emissão de **token JWT**.
- **Catálogo de produtos** com filtros por nome, categoria e status; ao criar um produto, o **estoque é criado automaticamente** por evento.
- **Pedidos** com consulta por cliente, data e status.
- **Pagamento assíncrono**: aprovado, recusado, em processamento, cancelado ou estornado.
- **Reserva de estoque** depois do pagamento aprovado, com tratamento de falta de estoque.
- **Gateway único** (porta 8080) com validação do JWT e *fallback* quando um serviço cai.
- **Métricas** de cada serviço no Prometheus, com painéis no Grafana.

---

## 🏗️ Arquitetura

```mermaid
graph LR
    C[Cliente] -->|HTTP + JWT| G[API Gateway :8080<br/>JWT · Circuit Breaker]
    G -.->|descoberta| E[Eureka :8761]
    G --> U[User]
    G --> P[Product]
    G --> I[Inventory]
    G --> O[Order]
    G --> PAY[Payments]
    U --- DU[(user_db)]
    P --- DP[(product_db)]
    I --- DI[(inventory_db)]
    O --- DO[(order_db)]
    PAY --- DPAY[(payments_db)]
    P & I & O & PAY <-->|eventos| R{{RabbitMQ<br/>ecommerce.exchange}}
```

### Fluxo de uma compra (saga coreografada)

```mermaid
sequenceDiagram
    participant O as Order
    participant R as RabbitMQ
    participant PAY as Payments
    participant I as Inventory
    O->>R: payment.created
    R->>PAY: processa o pagamento
    PAY->>R: payment.processing
    alt aprovado
        PAY->>R: payment.ok
        R->>O: pedido APPROVED
        O->>R: inventory.created
        R->>I: reserva o estoque
        I->>R: inventory.reserved / inventory.outOfStock
        R->>O: atualiza o status do pedido
    else recusado
        PAY->>R: payment.error / payment.cancel
        R->>O: pedido cancelado
    end
```

### Decisões técnicas

| Decisão | Por quê |
|---|---|
| **Um banco por serviço** (*database per service*) | Cada domínio evolui e escala sozinho, sem tabelas compartilhadas |
| **Saga coreografada com RabbitMQ** | Compra consistente entre serviços sem transação distribuída e sem acoplamento direto |
| **Gateway com Resilience4j** | Se um serviço cai, o gateway responde por um *fallback* em vez de travar o cliente |
| **JWT validado no gateway** e nos serviços (OAuth2 Resource Server) | Segurança na borda e em cada serviço |
| **Flyway** em todos os serviços | Banco versionado e reproduzível |
| **Eureka + OpenFeign** | Serviços se encontram pelo nome, sem IP fixo |
| **Prometheus + Grafana** | Observabilidade de cada serviço (Micrometer / Actuator) |

---

## 🛠️ Tecnologias

| Camada | Tecnologia |
|---|---|
| Linguagem | Java 17 |
| Framework | Spring Boot 3.5 · Spring Web · Spring Data JPA · Bean Validation |
| Microsserviços | Spring Cloud Gateway · Netflix Eureka · OpenFeign · Resilience4j |
| Mensageria | RabbitMQ (Spring AMQP) |
| Segurança | Spring Security · JWT (jjwt) · OAuth2 Resource Server |
| Banco | PostgreSQL · Flyway · H2 (testes) |
| Documentação | SpringDoc OpenAPI (Swagger UI) |
| Observabilidade | Actuator · Micrometer · Prometheus · Grafana |
| Infra | Docker · Docker Compose |
| Testes | JUnit 5 · Mockito · MockMvc |

---

## 🚀 Como executar

**Pré-requisitos:** Docker e Docker Compose (para rodar sem Docker: Java 17 e Maven).

```bash
git clone https://github.com/betolara1/Spring-Microservices-Ecommerce.git
cd Spring-Microservices-Ecommerce
cp .env.example .env            # ajuste as senhas se quiser

# 1. Mensageria
docker compose -f docker-compose.overview.yml up -d

# 2. Service Discovery e Gateway
docker compose -f Eureka/docker-compose.yml up -d
docker compose -f Gateway/docker-compose.yml up -d

# 3. Serviços de negócio (cada um sobe com o seu PostgreSQL)
for s in User Product Inventory Order Payments; do docker compose -f $s/docker-compose.yml up -d; done
```

| Serviço | Endereço |
|---|---|
| API Gateway | http://localhost:8080 |
| Eureka | http://localhost:8761 |
| RabbitMQ (painel) | http://localhost:15672 |
| Swagger de cada serviço | `http://localhost:<porta>/swagger-ui.html` |

---

## 📡 API (via Gateway :8080)

| Serviço | Rotas principais |
|---|---|
| **Auth** | `POST /auth/register` · `POST /auth/login` |
| **Users** | `GET /users/getAll` · `PUT /users/{id}` · `DELETE /users/{id}` |
| **Products** | `POST /products` · `GET /products/getAll` · `GET /products/name={nome}` · `GET /products/category={id}` · `GET /products/active={bool}` |
| **Inventory** | `GET /inventory/getAll` · `GET /inventory/sku={sku}` · `PUT /inventory/{id}` |
| **Orders** | `POST /orders` · `GET /orders/id={id}` · `GET /orders/customerId={id}` · `GET /orders/status={status}` |
| **Payments** | `GET /payments/orderId={id}` · `GET /payments/status={status}` · `GET /payments/transactionId={id}` |

A lista completa está em [All-Routes.md](All-Routes.md).

```bash
# login e uso do token
TOKEN=$(curl -s -X POST localhost:8080/auth/login -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"123456"}' | jq -r .token)
curl localhost:8080/orders/status=APPROVED -H "Authorization: Bearer $TOKEN"
```

---

## 🧪 Testes

11 classes de teste com **JUnit 5, Mockito e MockMvc**, cobrindo services e controllers de todos os serviços e o filtro JWT do gateway.

```bash
cd Order/order && ./mvnw test
```

---

## 📂 Estrutura

```
Spring-Microservices-Ecommerce/
├── Gateway/      # API Gateway: rotas, filtro JWT, circuit breaker e fallback
├── Eureka/       # Service Discovery
├── User/         # cadastro, login e emissão do JWT
├── Product/      # catálogo; publica product.created
├── Inventory/    # estoque; reserva itens a partir dos eventos
├── Order/        # pedidos; orquestra o status pela saga
├── Payments/     # pagamentos; publica payment.ok / error / cancel
└── docker-compose.overview.yml   # RabbitMQ
```

Cada serviço segue as camadas `controller → service → repository`, com DTOs de entrada e saída, tratamento global de exceções e migrações Flyway em `resources/db/migration`.

---

## 🗺️ Próximos passos

- [ ] Um único `docker-compose` para subir tudo com um comando
- [ ] Testes de integração com Testcontainers (PostgreSQL e RabbitMQ)
- [ ] Pipeline de CI no GitHub Actions
- [ ] *Dead letter queue* e reprocessamento de eventos com falha

---

## 👨‍💻 Autor

**Roberto Kantovitz Lara**, desenvolvedor Java Full Stack
[LinkedIn](https://www.linkedin.com/in/robertokantovitzlara) · [GitHub](https://github.com/betolara1)
