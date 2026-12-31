<img src="assets/hero.svg" width="100%" alt="Marcello Eduardo, Desenvolvedor Full Stack Java e Angular. Arquitetura alvo do AlgaShop na AWS: os apps E-commerce e Admin entram pelo Load Balancer e pelos BFFs até os microsserviços Auth Server, Ordering, Product Catalog, Billing, Notifications e Insights no Amazon EKS, com dados em RDS, DocumentDB, ElastiCache e S3. Os eventos passam por SNS e SQS, e Step Functions, Lambda e EventBridge cuidam da saga e das cobranças agendadas. OpenTelemetry, CloudWatch, X-Ray e Managed Grafana fazem a observabilidade. O serviço Ordering está em desenvolvimento; o restante é o alvo.">

Sou desenvolvedor full stack Java, com foco em back-end e cerca de 5 anos de experiência em microsserviços, APIs REST, nuvem e Angular. Hoje estou no **BTG Pactual**, na plataforma da corretora de seguros, onde cuido da estabilidade e da evolução de sistemas críticos em produção.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-FF8A3D?style=for-the-badge)](https://www.linkedin.com/in/marcello-dev-backend-fullstack/)
[![Medium](https://img.shields.io/badge/Medium-12262B?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@MarcelloEduardo-dev)

## Projeto em destaque: AlgaShop

E-commerce em microsserviços que estou construindo na Formação Especialista Microsserviços da AlgaWorks. O que já tem código é o **Ordering**, o serviço de pedidos e clientes, modelado com Domain-Driven Design.

O desenho acima é a arquitetura alvo: primeiro concluo a versão do curso, com Kafka, e depois evoluo para os serviços nativos da AWS, um desafio que defini para mim. As duas versões estão no [repositório do projeto](https://github.com/marcello222/ms-algashop-meta#arquitetura-alvo-na-aws).

**Já no código**

- **Domínio rico:** `Order` é a raiz do agregado, e valores como `Money`, `Quantity` e `Email` são value objects.
- **Criação segura:** factories como `Order.draft()` e builders montam os objetos.
- **Regras protegidas:** cada mudança de status do pedido passa por validação e tem exceções próprias.
- **Testes:** as regras de pedido e de cliente têm testes unitários.

**Arquitetura alvo**

| Camada | Tecnologias | Patterns |
|---|---|---|
| Entrada | E-commerce Web App, Admin Web App (Angular), Load Balancer, Spring Cloud Gateway, OAuth2 | API Gateway, BFF, API Composition, Service Discovery, Load Balancing |
| Rede | Amazon VPC, subnets públicas e privadas, Internet Gateway, NAT Gateway | |
| Microsserviços | Ordering, Product Catalog, Billing, Notifications, Insights, Auth Server | Bounded Context, Aggregate, Domain Event, bancos separados por contexto |
| Execução | Amazon EKS com node groups EC2, HPA e Helm, AWS Lambda, Spring Boot | Arquitetura Hexagonal, Circuit Breaker, Retry, Timeout, Health Check |
| Eventos | Amazon SNS, Amazon SQS | Publish/Subscribe, Fan-out, Transactional Outbox, Idempotência, Dead Letter Queue |
| Orquestração | AWS Step Functions, AWS Lambda, Amazon EventBridge | Saga orquestrada, tarefas agendadas |
| Dados | Amazon RDS (PostgreSQL), Amazon DocumentDB (API do MongoDB), ElastiCache (Valkey), Amazon S3 | |
| Segurança e configuração | AWS IAM, AWS ACM, Secrets Manager, Parameter Store | |
| Infraestrutura e entrega | AWS CloudFormation, Docker, GitLab CI/CD | |
| Observabilidade | OpenTelemetry, Amazon CloudWatch, AWS X-Ray, Amazon Managed Grafana | Logs centralizados, Tracing distribuído, Métricas e alertas, Correlation ID |

**Stack atual:** Java 21, Spring Boot 3, Gradle, JUnit

[**Ver o código do AlgaShop**](https://github.com/marcello222/ms-algashop-meta)

## Projetos da Pós UNIPDS

Projetos práticos da pós-graduação em Engenharia de Software com Java + IA, em andamento.

| Projeto | O que mostra | Stack |
|---|---|---|
| **[Zenón Bank: Fraud Detector](https://github.com/marcello222/modulo1-projeto-zenon-bank)** (módulo 1, em andamento) | Back-end de uma fintech fictícia para detectar fraudes em milhões de transações. Hoje tem a configuração inicial do projeto. | Java 25, Maven |

## Projetos da Pós Tech FIAP

Trabalhos feitos em grupo, um por fase da pós-graduação.

| Projeto | O que mostra | Stack |
|---|---|---|
| **[Gestão de Pedidos](https://github.com/Felipewiiu/MICROSSERVICES-TEC_CHALLENGE_MAIN)** (fase 4) | Sistema em microsserviços: clientes, catálogo, pedidos e logística, com API Gateway e Eureka. O serviço de clientes está no meu [ms-client](https://github.com/marcello222/ms-client). | Java 17, Spring Cloud, PostgreSQL, Docker |
| **[Restaurantes](https://github.com/Kleuber7/RestaurantManagement)** (fase 3) | API de cadastro, reserva de mesas e avaliações, com testes de integração, BDD e carga. | Java 17, Spring Boot, PostgreSQL, Cucumber, Gatling |
| **[Parking Meter](https://github.com/marcello222/parking-meter)** (fase 2) | Parquímetro digital com cobrança por hora ou período fixo e aviso de expiração. | Java 17, Spring Boot, MongoDB, AWS SNS, Docker |
| **[ReverseLog](https://github.com/marcello222/reversLog)** (fase 1) | API de logística reversa: pedidos, garantia e reembolso. | Java 11, Spring Boot, PostgreSQL |

Também fiz o [Desafio iFood](https://github.com/marcello222/desafio-ifood-aws), um catálogo de produtos que publica as mudanças em um tópico AWS SNS.

## Experiência

- **BTG Pactual**, desde 2022: desenvolvimento full stack com Java, Angular e AWS e, a partir de 2025, sustentação e observabilidade em seguros.
- **Valemobi**, 2021 a 2022: APIs REST e serviços back-end com Java, Kotlin e Spring Boot.

## Formação

- Pós-graduação em Arquitetura e Desenvolvimento Java, FIAP
- Pós-graduação em Engenharia de Software com Java + IA, UNIPDS (cursando)

## Tecnologias

**Back-end:** Java, Kotlin, Spring Boot, Quarkus, APIs REST<br>
**Arquitetura:** microsserviços, eventos e mensageria (SQS/SNS), DDD, Clean Architecture<br>
**Nuvem:** AWS (Lambda, S3, SQS, SNS), Azure, Docker<br>
**Observabilidade:** Datadog, Grafana, análise de causa raiz<br>
**IA aplicada:** IA generativa, agents e skills para automação<br>
**Dados e testes:** PostgreSQL, MongoDB, JUnit, Mockito, Cucumber<br>
**Front-end:** Angular, TypeScript
