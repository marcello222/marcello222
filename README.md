<img src="assets/hero.svg" width="100%" alt="Marcello Eduardo, Desenvolvedor Full Stack Java e Angular. Animação: a tela Angular chama o API Gateway, que distribui os pedidos para os microsserviços de clientes, catálogo e pedidos.">

Sou desenvolvedor full stack Java, com foco em back-end e cerca de 5 anos de experiência em microsserviços, APIs REST, nuvem e Angular. Hoje estou no **BTG Pactual**, na plataforma da corretora de seguros, onde cuido da estabilidade e da evolução de sistemas críticos em produção.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-FF8A3D?style=for-the-badge)](https://www.linkedin.com/in/marcello-dev-backend-fullstack/)
[![Medium](https://img.shields.io/badge/Medium-12262B?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@MarcelloEduardo-dev)

## IA no meu dia a dia

<img src="assets/sustentacao.svg" width="100%" alt="IA na sustentação. Animação: erros de uma fila são agrupados por IA e viram cards de incidente, problema e request.">

Criei agents e skills de IA que reduzem o trabalho manual da sustentação. Eles:

- varrem as DLQs na nuvem em busca de mensagens com falha;
- agrupam os erros do Datadog que têm a mesma causa;
- abrem os cards de incidente, problema e request.

## Projeto em destaque: AlgaShop

E-commerce em microsserviços que estou construindo com a formação da AlgaWorks. O primeiro serviço é o de pedidos, modelado com Domain-Driven Design.

- **Domínio rico:** `Order` é a raiz do agregado, e valores como `Money`, `Quantity` e `Email` são value objects.
- **Regras protegidas:** cada mudança de status do pedido passa por validação e tem exceções próprias.
- **Testes:** as regras de pedido e de cliente têm testes unitários.
- **Próximos passos:** persistência, novos microsserviços e deploy na AWS.

**Stack:** Java 21, Spring Boot 3, Gradle, JUnit

[**Ver o código do AlgaShop**](https://github.com/marcello222/ms-algashop-meta)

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
