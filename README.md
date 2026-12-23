# GarageHub
![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet)
![C#](https://img.shields.io/badge/C%23-13.0-239120?logo=csharp)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Enabled-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-kind-326CE5?logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-1.16-844FBA?logo=terraform&logoColor=white)
[![CI/CD](https://github.com/beatavernaro/GarageHub/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/beatavernaro/GarageHub/actions/workflows/ci-cd.yml)
![Tests](https://img.shields.io/badge/Tests-369%20passing-brightgreen)
![Coverage](https://img.shields.io/badge/Coverage-96.7%25-brightgreen)
![Quality Gate](https://img.shields.io/badge/Quality%20Gate-Passed-brightgreen)
![Security](https://img.shields.io/badge/Security-A-brightgreen)

GarageHub is a back-end MVP for auto repair shop management, developed as part of the Tech Challenge of FIAP's Pós Tech (postgraduate program) in Software Architecture.

The system was created to centralize and organize processes that would otherwise rely on handwritten notes or spreadsheets, such as registering customers and vehicles, managing parts and supplies, preparing quotes and tracking the execution of services.

The main goal of the project is to provide a structured foundation for managing the shop's service flow, from identifying the customer and the vehicle to approving the quote, generating the service order, executing the services and delivering the vehicle.

> ⚠️**Academic project only**⚠️
>
> The credentials and passwords in this repository are provided solely to make it easier to run and evaluate this academic project.
>
> In a production environment, sensitive information **must not be stored or exposed directly in the source code or in the repository**. Credentials, passwords, keys and other secrets must be stored securely, using environment variables or appropriate secret management services.

## 📑Table of contents

- [How to run the project](#-how-to-run-the-project)
- [Authentication and API access](#-authentication-and-api-access)
- [Features and business flows](#-features-and-business-flows)
- [Email notifications (Mailpit)](#-email-notifications-mailpit)
- [Architecture and Domain-Driven Design](#️-architecture-and-domain-driven-design)
- [Project structure](#-project-structure)
- [Database and persistence](#️-database-and-persistence)
- [Technologies used](#️-technologies-used)
- [REST API and documentation](#-rest-api-and-documentation)
- [Security and validation](#️-security-and-validation)
- [Docker](#-docker)
- [Infrastructure architecture](#-infrastructure-architecture)
- [Infrastructure with Terraform](#-infrastructure-with-terraform)
- [Kubernetes](#-kubernetes)
- [Autoscaling (HPA)](#-autoscaling-hpa)
- [Tests and coverage](#-tests-and-coverage)
- [Code quality and SonarQube](#-code-quality-and-sonarqube)
- [CI/CD with GitHub Actions](#-cicd-with-github-actions)
- [Troubleshooting](#-troubleshooting)
- [Technical decisions, assumptions and MVP limitations](#-technical-decisions-assumptions-and-mvp-limitations)
- [Author](#-author)

## Main features

- Customer registration and management
- Vehicle registration and management
- Service registration and management
- Registration of parts and supplies
- Inventory control
- Quote creation and management
- Adding services, parts and supplies to the quote
- Quote approval, rejection, cancellation and expiration
- Automatic generation of the Service Order after the quote is approved
- Direct opening of a Service Order by providing the customer, vehicle, services and parts
- Status tracking of the services performed
- Automatic update of the Service Order status
- Service Order progress lookup
- Monitoring of the average service execution time
- Administrative authentication using JWT
- Validation of CPF, CNPJ and vehicle license plates
- REST documentation via Swagger/OpenAPI
- Unit and integration tests
- Static code and security analysis with SonarQube Cloud
- Liveness and readiness health checks
- Running on Kubernetes with autoscaling (HPA)
- Local infrastructure provisioned with Terraform
- CI/CD pipeline with image publishing and automated deployment

## Technical goals

Beyond the business features, the project aims to apply concepts and practices related to:

- Domain-Driven Design (DDD)
- Clean Architecture
- Separation of concerns
- Centralized domain rules
- RESTful APIs
- Persistence using PostgreSQL and Dapper
- Authentication and authorization
- Automated testing
- Containerization with Docker
- Continuous integration with GitHub Actions
- Code quality and security

### Phase 2 goals

Phase 2 evolves the MVP into an environment with orchestration, infrastructure as code and continuous delivery:

- Running the API and PostgreSQL on **Kubernetes**, with Deployment, StatefulSet, Services, ConfigMaps and Secrets;
- **Autoscaling** of the API with a HorizontalPodAutoscaler (HPA) based on CPU and memory;
- Provisioning of the local Kubernetes cluster and the database infrastructure with **Terraform**;
- **CI/CD** pipeline with build, tests, Docker image publishing and automated deployment to Kubernetes;
- Health checks for the Kubernetes liveness and readiness probes;
- Secret management with no credentials committed to the repository.

## 🚀 How to run the project

GarageHub can be run in two ways:

| Environment | Best for | API address |
| --- | --- | --- |
| **Docker Compose** | Local development and quick runs | `http://localhost:8080` |
| **Local Kubernetes** (kind + Terraform) | Phase 2 demo: orchestration, HPA and deployment | `http://localhost:30080` |

Both environments can run at the same time, since they use different ports.

### Option 1: Docker Compose

The application, the PostgreSQL database and Mailpit run in containers, and the database creation and initial data scripts run automatically.

#### Prerequisites

- Git
- Docker
- Docker Compose

You don't need to install .NET or PostgreSQL locally to run the application with Docker.

#### 1. Clone the repository

```bash
git clone https://github.com/beatavernaro/GarageHub.git
cd GarageHub
```

#### 2. Configure the environment variables (optional)

`docker-compose.yml` reads the database password and the JWT key from a `.env` file, which is not committed. Without this file, default development values are used and the environment starts with no additional configuration.

To set your own values:

```bash
cp .env.example .env
```

#### 3. Start the environment

```bash
docker compose up --build
```

Docker Compose will:

- Build the API image;
- Start PostgreSQL;
- Create the database;
- Run the table creation scripts;
- Load the initial data (seed);
- Wait for the database to be ready (healthcheck) before starting the API;
- Set up communication between the API and the database;
- Start Mailpit, which receives the notification emails sent by the API.

#### 4. Access the API

```text
Swagger:    http://localhost:8080/swagger
Liveness:   http://localhost:8080/health/live
Readiness:  http://localhost:8080/health/ready
Mailpit:    http://localhost:8025   (emails sent by the API)
```

#### 5. Stop the environment

To stop the containers while keeping the PostgreSQL data:

```bash
docker compose down
```

To also remove the volumes, including the stored data:

```bash
docker compose down -v
```

### Option 2: Local Kubernetes

Run these in the WSL terminal (or on Linux/macOS), from the repository root. The prerequisites and each step are detailed in [Infrastructure with Terraform](#-infrastructure-with-terraform) and [Kubernetes](#-kubernetes).

```bash
# 1. Provision the kind cluster and the database infrastructure
terraform -chdir=infra init
terraform -chdir=infra apply

# 2. Create the secrets file (not committed) and set your own values
cp k8s/secrets.env.example k8s/secrets.env

# 3. Build the image and deploy the API, PostgreSQL and Mailpit
bash scripts/deploy-local.sh

# 4. Check the application
bash scripts/smoke-test.sh

# 5. (Optional) Demonstrate autoscaling
bash scripts/load-test.sh

# 6. (Optional) Demonstrate the email notifications
kubectl -n garagehub port-forward svc/garagehub-mailpit 8025:8025   # in another terminal
bash scripts/demo-notificacao.sh
```

The API is available at `http://localhost:30080/swagger` and, with the port-forward active, Mailpit at `http://localhost:8025`.

To remove the whole environment:

```bash
terraform -chdir=infra destroy
```

## 🔐 Authentication and API access

GarageHub uses **JWT (JSON Web Token)** based authentication to protect the API's administrative operations.

Administrative endpoints require the user to be authenticated. After logging in, the API returns a JWT token that must be sent in protected requests using the `Bearer` scheme.

### Login

Authentication is performed through the endpoint:

```http
POST /api/Auth/login
```

To make the project easier to run and evaluate, the database is initialized with development users through the seed script.

### Development users

| Role | Email | Password |
| --- | --- | --- |
| Administrator | `admin@garagehub.com` | `Admin@123` |
| Attendant | `atendente@garagehub.com` | `Atendente@123` |

Both users have the same level of access to the protected endpoints.

> The credentials above are intended exclusively for the academic and development environment. In a production environment, credentials and secrets must not be stored directly in files committed to the repository.

### Authenticating in Swagger

To access the protected endpoints through Swagger:

1. Go to `http://localhost:8080/swagger`.
2. Run the `POST /api/Auth/login` endpoint using the development credentials.
3. Copy the JWT token returned by the API.
4. Click the **Authorize** button in Swagger.
5. Enter the token in the authentication field.
6. Once authorized, the administrative endpoints can be called normally.

### Endpoint protection

The API distinguishes administrative operations from operations that must be accessible to the customer.

Administrative features, such as managing customers, vehicles, services, inventory and service orders, are protected by JWT authentication.

Operations that are part of the customer's interaction with the shop can be made available without administrative authentication when the business flow requires it, such as tracking a service or responding to a quote.

The authentication configuration also validates the token, including:

- Token signature;
- Issuer (`Issuer`);
- Audience (`Audience`);
- Expiration;
- Identification of the authenticated user.

This approach keeps internal operations protected while preserving the endpoints needed for external interaction with the system.

## 🔧 Features and business flows

GarageHub centralizes the service flow of an auto repair shop, from registering the customer and the vehicle to preparing the quote, executing the services and completing the Service Order.

### Customers

The system allows managing the shop's customers, including:

- Registration of individuals or companies;
- Identification by CPF or CNPJ;
- Lookup by identifier or document;
- Updating registration data;
- Deactivating customers;
- Recording contact and address information.

### Vehicles

Vehicles are linked to their respective customers and hold the information needed to identify them and track the services performed.

The system allows:

- Registering vehicles;
- Associating the vehicle with the customer;
- Identification by license plate;
- Recording make, model, year, color, chassis number and mileage;
- Updating vehicle data;
- Deactivating vehicles;
- Looking up registered vehicles.

### Services

Services represent the work the shop can perform.

The available features include:

- Registering and updating services;
- Setting and changing prices;
- Activation and deactivation;
- Looking up available services;
- Tracking the average execution time.

### Parts, supplies and inventory

The system controls the items used while performing services, distinguishing between parts and supplies.

Inventory management covers:

- Registering parts and supplies;
- Internal code for identification;
- Setting and changing prices;
- Tracking the available quantity;
- Manual stock entry;
- Manual stock withdrawal;
- Activating and deactivating items;
- Validation to prevent negative stock.

### Quotes

The quote gathers the services, parts and supplies planned for the vehicle's service.

The flow allows:

- Creating a quote for a customer and vehicle;
- Adding and removing services, parts and supplies;
- Changing the quantity and unit price of items;
- Applying a discount;
- Calculating the total amount;
- Sending the quote to the customer for approval;
- Approval;
- Rejection;
- Cancellation;
- Quote expiration.

A quote expires **15 days after it is sent to the customer** if it is still awaiting a decision. Expiration is checked whenever the quote is retrieved or receives an operation, so an overdue quote moves to the `Expirado` (expired) status and can no longer be approved.

Items added to the quote keep a **snapshot of the relevant information**, preserving the data used at that moment even if the original record is changed later.

### Approval and Service Order generation

When a quote is approved, the system automatically generates the corresponding **Service Order (SO)**.

The Service Order keeps the information needed to carry out the service, including the customer, vehicle, services and amounts defined in the approved quote.

During approval, the system also checks the availability of the required inventory items and reports when items have insufficient quantity.

Saving the approval and generating the Service Order happen in the same transaction: if the SO cannot be saved, the approval is also rolled back.

### Direct Service Order opening

For cases where the service is already authorized when the vehicle arrives, the Service Order can be opened in a single request, providing the customer, vehicle, services and parts.

Since every Service Order belongs to a quote, the system automatically generates an already approved quote with the given items and creates the SO from it. This way, the same domain rules as the approval flow apply:

- The customer and the vehicle must exist and be active, and the vehicle must belong to the customer;
- The SO must have at least one service;
- Services and inventory items must exist, be active and cannot be repeated;
- When the unit price is not provided, the registered price of the service or inventory item is used;
- Items keep a snapshot of the name and description at the time of opening.

The quote, its items and the Service Order are saved in a single transaction. The response returns the ID of the created SO, the ID of the linked quote and, as in the approval flow, the items with insufficient stock.

### Service execution

The services in a Service Order have individual execution tracking.

The flow considers the following states:

- Awaiting execution;
- In progress;
- Completed.

The system records the start and completion times, making it possible to later calculate the time spent performing the services.

Status transitions follow the domain rules, preventing, for example, a service from being completed before it has been started.

### Service Order tracking

The Service Order represents the tracking of the service after the quote is approved.

Its status is updated as the execution flow progresses, making it possible to identify the current stage of the service and check its progress through the API.

Once all services have been performed, the Service Order can be completed and then marked as delivered to the customer.

### Time monitoring

The system records time information during the execution of services and Service Orders.

This data makes it possible to look up execution time indicators, including the **average service time**, providing information that can help the shop track its operational efficiency.

## 📧 Email notifications (Mailpit)

Whenever the status of a Service Order is successfully changed, the customer receives an email with:

- the Service Order ID;
- the customer's name;
- the new status (Aguardando execução, Em execução, Finalizada or Entregue — awaiting execution, in progress, completed or delivered).

In local environments, emails are sent via SMTP to **[Mailpit](https://mailpit.axllent.org/)**, which captures them and displays them in a web interface. No message goes out to the internet.

### When the email is sent

| Operation | Endpoint | Notifies when |
| --- | --- | --- |
| Change the status of an SO service | `PATCH /api/OrdensServico/{id}/servicos/{ordemServicoServicoId}/status` | The recalculated SO status changes. For example, starting the first service moves the SO to *Em execução* (in progress), and completing the last service moves it to *Finalizada* (completed) |
| Deliver the SO | `POST /api/OrdensServico/{id}/entregar` | Always, since the SO moves to *Entregue* (delivered) |

If a service change does not change the SO status (for example, starting a second service when the SO is already in progress), no email is sent. Opening the SO does not trigger a notification either, since it is not a status change.

### How it works

- `IEmailSender` (`Application/Interfaces/Notifications`) is the sending abstraction. `OrdemServicoService` builds the message and sends it **after** persisting the SO change.
- `SmtpEmailSender` (`Infrastructure/Notifications`) implements sending with .NET's own `SmtpClient`, with no additional dependencies.
- **Failures don't affect the SO:** if sending fails (SMTP server unavailable, timeout, customer without an email), the error is logged and the request returns success as usual.
- **Short timeout:** sending happens during the request and is limited to `Smtp:TimeoutSeconds` (5 seconds by default), so an unavailable SMTP server doesn't leave the API waiting.
- There are no queues, messaging or workers. Sending is synchronous and simple, suitable for the MVP scope.

### Configuration

| Key | Docker Compose | Kubernetes | Default (`appsettings.json`) |
| --- | --- | --- | --- |
| `Smtp__Host` | `mailpit` | `garagehub-mailpit` | `localhost` |
| `Smtp__Port` | `1025` | `1025` | `1025` |
| `Smtp__From` | — | — | `GarageHub <nao-responda@garagehub.local>` |
| `Smtp__TimeoutSeconds` | — | — | `5` |

### Demo

The `scripts/demo-notificacao.sh` script opens an SO with the seed data, changes its status (*Em execução* → *Finalizada* → *Entregue*) and confirms, through the Mailpit API, that the three emails were received.

#### Docker Compose

```bash
docker compose up -d --build
BASE_URL=http://localhost:8080 bash scripts/demo-notificacao.sh
```

#### Local Kubernetes

```bash
kubectl -n garagehub port-forward svc/garagehub-mailpit 8025:8025   # in another terminal
bash scripts/demo-notificacao.sh
```

Expected output:

```text
==> E-mails recebidos no Mailpit (http://localhost:8025) para a OS a3fcf707-...
    contato@xpto.com | GarageHub - Ordem de Serviço a3fcf707-...: Em execução
    contato@xpto.com | GarageHub - Ordem de Serviço a3fcf707-...: Finalizada
    contato@xpto.com | GarageHub - Ordem de Serviço a3fcf707-...: Entregue
==> OK: 3 notificações recebidas. Veja as mensagens em http://localhost:8025
```

Then open `http://localhost:8025` to see the messages. The flow can also be run manually through Swagger: open an SO (`POST /api/OrdensServico`), change a service's status to `EmExecucao` and check the email in Mailpit.

To see the behavior on failure, stop Mailpit (`docker compose stop mailpit`) and change the status of an SO. The request still returns `204`, and the error shows up in `docker logs garagehub-api`.

### Automated tests

| Test | File | Checks |
| --- | --- | --- |
| Notification on status change | `OrdemServicoServiceTests` | The email is sent to the customer with the SO ID, the customer's name and the new status (*Em execução*) |
| SO status unchanged | `OrdemServicoServiceTests` | Starting a second service when the SO is already in progress does not send an email |
| SO delivery | `OrdemServicoServiceTests` | The email is sent with the *Entregue* status |
| Sending failure | `OrdemServicoServiceTests` | The sending exception is not propagated, the SO is updated and the error is logged (`LogError`) |
| Customer not found | `OrdemServicoServiceTests` | No email is sent, no exception occurs and a warning is logged (`LogWarning`) |
| SMTP timeout | `SmtpEmailSenderTests` | With a server that accepts the connection and doesn't respond, sending is aborted after the configured timeout (1 s in the test) |
| Missing configuration | `SmtpEmailSenderTests` | Without `Smtp:Host`, sending fails with a clear message |
| Full flow via API | `FluxoOrdemServicoIntegrationTests` | Changing a service's status through the endpoint triggers the notification. In this test, SMTP sending is replaced by an in-memory fake (`FakeEmailSender`) |

### Validation results

| Environment | Scenario | Result |
| --- | --- | --- |
| Automated tests | `dotnet test` | 369 tests passed and 0 failures. Line coverage of 97.93% measured by Coverlet (96.7% on SonarQube Cloud) |
| Docker Compose | `scripts/demo-notificacao.sh` | 3 emails received in Mailpit (*Em execução*, *Finalizada*, *Entregue*) |
| Docker Compose | Mailpit stopped | All requests returned success, the SO was updated and the error was recorded in the API log |
| Kubernetes (kind) | `scripts/deploy-local.sh` | Rollouts of `garagehub-db`, `garagehub-mailpit` and `garagehub-api` completed |
| Kubernetes (kind) | `scripts/demo-notificacao.sh` via port-forward | 3 emails received in the cluster's Mailpit |

Email received in Mailpit:

```text
Assunto: GarageHub - Ordem de Serviço f0a5d844-42b6-4b0e-ae45-1c1bcd077c3d: Entregue

Olá, Cliente Fluxo OS.

O status da sua ordem de serviço foi atualizado.

Ordem de Serviço: f0a5d844-42b6-4b0e-ae45-1c1bcd077c3d
Cliente: Cliente Fluxo OS
Novo status: Entregue

GarageHub
```

API log with Mailpit unavailable:

```text
fail: Application.Services.OrdemServicoService[0]
      Falha ao enviar a notificação de alteração de status da ordem de serviço 46c74bea-2548-498b-a970-9727010a8c56.
```

### Limitations

- Sending is synchronous and happens within the request. With a slow or unreachable SMTP server, the response can take up to the configured timeout.
- There is no retry: a failed notification is only logged.
- Mailpit keeps messages in memory, so they are lost when the container or pod is recreated.
- On Kubernetes, the Mailpit interface is not exposed outside the cluster and is accessed via `kubectl port-forward`.

## 🏗️ Architecture and Domain-Driven Design

GarageHub was developed as a **modular monolith**, using **Clean Architecture** and **Domain-Driven Design (DDD)** principles to organize the application's responsibilities and keep the business rules independent of infrastructure details.

The solution is split into four main projects: **Domain, Application, Infrastructure and API**.

### Domain

The domain layer holds GarageHub's business rules and core concepts.

It contains:

- Domain entities;
- Business rules and invariants;
- Value Objects;
- Enums for the system's states;
- Domain exceptions;
- Validations for the business objects.

Entities are responsible for protecting their own state. Operations such as approving a quote, changing status, moving inventory and executing services are performed through domain behaviors, preventing important rules from being scattered across controllers or infrastructure.

### Application

The application layer coordinates the system's use cases and connects the domain with the abstractions needed to carry out the operations.

It contains:

- Application Services;
- Input and output DTOs;
- Service interfaces;
- Repository interfaces;
- Abstractions used by the use cases.

This layer organizes flows such as creating customers, preparing and approving quotes, generating Service Orders and moving inventory, delegating to the entities the rules that belong to the domain.

### Infrastructure

The infrastructure layer contains the implementations related to accessing external resources and persisting data.

Its responsibilities include:

- Repository implementations;
- PostgreSQL access;
- Running queries with Dapper;
- SQL scripts;
- Database schema creation;
- Seeding of initial data;
- Sending emails via SMTP (SO status notifications);
- Configuration of infrastructure dependencies.

Repository abstractions stay in the application layer, while their implementations live in the infrastructure layer, reducing the coupling of use cases to the persistence technology.

### API

The API layer is the application's HTTP entry point.

It is responsible for:

- REST controllers;
- Application configuration;
- JWT authentication and authorization;
- Identifying the authenticated user;
- Middleware for global exception handling;
- Swagger/OpenAPI configuration;
- Injecting the dependencies needed to run the application.

Controllers are mainly responsible for receiving requests and forwarding them to the application services, avoiding concentrating business rules in the HTTP layer.

### Applying Domain-Driven Design

DDD was used to model the system based on the concepts and processes of an auto repair shop domain.

The main concepts represented in the model include:

- Customer;
- Vehicle;
- Service;
- Inventory Item;
- Quote;
- Service Order;
- Quote approval and rejection;
- Service execution;
- Inventory movement;
- Vehicle delivery.

The rules related to these concepts are kept close to the entities responsible for them, avoiding models made up only of properties with no behavior.

### Main domain rules

The implemented rules include:

- A quote must follow valid status transitions;
- Approving a quote generates a Service Order;
- Quotes have expiration control;
- Services must be started before they are completed;
- Completed services cannot return to previous states;
- The stock of a part or supply cannot become negative;
- Stock availability is checked during the quote flow;
- Price changes do not modify amounts previously recorded in quotes and Service Orders;
- Items keep snapshots of the relevant information to preserve history;
- The Service Order follows the progress of its associated services;
- Start, completion and delivery dates are recorded according to the actions performed in the domain.

### Ubiquitous Language

The project uses a **Ubiquitous Language** to keep the same business terms in the documentation, the code and the APIs.

Terms such as `Orcamento` (quote), `OrdemServico` (service order), `Servico` (service), `ItemEstoque` (inventory item), `Cliente` (customer) and `Veiculo` (vehicle) directly represent concepts used in the shop's domain, reducing the gap between technical language and business language.

The complete domain model, including **Event Storming, aggregates, events, commands, policies, diagrams and Ubiquitous Language**, is available in the project's DDD documentation.

**DDD documentation:**  
https://github.com/beatavernaro/GarageHub/tree/main/Documentacao/DDD

## 📁 Project structure

The solution is organized to separate the responsibilities of domain, application, infrastructure, API exposure and automated tests.

GarageHub's main structure is:

```text
GarageHub/
├── .github/
│   └── workflows/           # Build, tests, SonarQube analysis, image (GHCR) and Kubernetes deployment
│
├── docs/                    # API OpenAPI specification
├── Documentacao/            # DDD documentation and delivery document
├── infra/                   # Terraform: kind cluster, metrics-server and database infrastructure
├── k8s/                     # Kubernetes manifests (kustomize)
├── scripts/                 # Local deployment, smoke test, load test and notification demo
│
├── src/
│   ├── Api/
│   ├── Application/
│   ├── Domain/
│   └── Infrastructure/
│
├── tests/
│   └── Tests/
│
├── Dockerfile
├── docker-compose.yml
├── .env.example
└── README.md
```

The `infra/`, `k8s/` and `scripts/` directories are described in [Infrastructure with Terraform](#-infrastructure-with-terraform), [Kubernetes](#-kubernetes) and [Autoscaling (HPA)](#-autoscaling-hpa).

### `src/Domain`

Contains the business core and does not depend on the application's outer layers.

Main elements:

```text
Domain/
├── Entities/
├── Enums/
├── Exceptions/
├── Helpers/
├── Validators/
└── ValueObjects/
```

This layer contains entities such as `Cliente`, `Veiculo`, `Servico`, `ItemEstoque`, `Orcamento` and `OrdemServico`, along with their domain rules and behaviors.

### `src/Application`

Contains the use cases and the coordination of the application's operations.

Main elements:

```text
Application/
├── DTOs/
├── Interfaces/
│   ├── Notifications/
│   ├── Repositories/
│   ├── Security/
│   └── Services/
└── Services/
```

DTOs define the data used as input and output of the use cases. Interfaces establish the contracts the application needs, while Application Services coordinate the flows using the entities and repositories.

### `src/Infrastructure`

Contains the implementations related to persistence and database access.

Main elements:

```text
Infrastructure/
├── Database/
├── DependencyInjection/
├── Mappers/
├── Notifications/
├── Repositories/
├── Security/
└── SQL/
```

Repositories implement the contracts defined by the application and use **Dapper** to communicate with PostgreSQL.

SQL queries are kept separate from the repositories, making them easier to read and maintain.

The database folder also contains the scripts responsible for creating the structure and for the initial data used in the development environment.

### `src/Api`

Represents the HTTP layer and the application's startup point.

Main elements:

```text
Api/
├── Controllers/
├── HealthChecks/
├── Middleware/
└── Security/
```

Controllers expose the resources through the REST API, while the security components handle the integration with JWT authentication.

The middleware centralizes the handling of exceptions raised during requests.

`Program.cs` configures the application, including dependency injection, authentication, authorization, Swagger/OpenAPI and the HTTP pipeline.

### `tests/Tests`

Holds the project's automated tests.

The tests are divided into:

- **Unit tests**, which validate domain rules and application services in isolation;
- **Integration tests**, which validate the interaction between different components, including the API, authentication, application and persistence in PostgreSQL.

This separation makes it possible to test both the individual rules and the main application flows running together.

### Dependencies between layers

The dependency organization aims to keep the domain independent of the technologies used in the outer layers.

In simplified form, the relationship between the projects is:

```text
API → Application → Domain
 ↓
Infrastructure → Application / Domain
```

The domain layer stays at the center of the solution, while details such as HTTP, PostgreSQL, Dapper and authentication are handled in the outer layers.

### Component diagram

```mermaid
flowchart LR
    cliente["HTTP client<br/>(Swagger, Postman, curl)"]

    subgraph api["Api"]
        ctrl["Controllers"]
        mw["Exception middleware"]
        jwt["JWT authentication"]
        hc["Health checks<br/>/health/live · /health/ready"]
    end

    subgraph app["Application"]
        svc["Application Services"]
        contratos["Interfaces<br/>repositories · Unit of Work · security · notifications"]
        dtos["DTOs"]
    end

    subgraph dom["Domain"]
        ent["Entities and Value Objects"]
        val["Validators and business rules"]
    end

    subgraph infra["Infrastructure"]
        repo["Repositories (Dapper)"]
        sql["SQL queries"]
        uow["DbSession (Unit of Work)"]
        seg["JWT and BCrypt"]
        smtp["SmtpEmailSender"]
    end

    db[("PostgreSQL")]
    mailpit[("Mailpit (SMTP)")]

    cliente --> ctrl
    cliente --> hc
    ctrl --> svc
    svc --> dtos
    svc --> ent
    ent --> val
    svc --> contratos
    repo -. implements .-> contratos
    seg -. implements .-> contratos
    smtp -. implements .-> contratos
    smtp --> mailpit
    repo --> sql
    repo --> uow
    uow --> db
    hc --> db
```

## 🗄️ Database and persistence

GarageHub uses **PostgreSQL** as its relational database and **Dapper** for data access and persistence.

The persistence layer was implemented in Infrastructure, keeping database access details separate from the business rules and the application's use cases.

### PostgreSQL

PostgreSQL was chosen because it is a robust, open source relational database widely used in modern applications.

The choice is also related to the characteristics of GarageHub's domain, whose data is naturally relational and needs to preserve consistency between information such as:

- Customers and vehicles;
- Quotes and their items;
- Service Orders and their services;
- Services, parts and supplies;
- Users and the record of who created and changed each entity.

There is no separate audit table. The tables themselves have the columns `criado_por_id`, `data_criacao`, `alterado_por_id` and `data_alteracao` (created by, created at, changed by, changed at), filled in with the user identified by the JWT token.

Using a relational database makes it possible to represent these relationships explicitly through primary keys, foreign keys, constraints and transactions.

In addition, PostgreSQL has proper support for the types used by the application, including UUIDs, monetary values, dates and booleans.

### Persistence with Dapper

PostgreSQL is accessed using **Dapper**, a micro ORM for .NET.

Choosing Dapper gives more control over the queries executed by the application, using explicit SQL and avoiding additional abstractions over operations with well-defined behavior.

Repositories are responsible for executing persistence operations and transforming query results into objects used by the application.

This approach keeps a clear separation between:

- Domain rules;
- Use cases;
- Persistence contracts;
- Repository implementation;
- SQL queries.

### Repositories

The application uses the **Repository** pattern to abstract data access.

Repository contracts are defined through interfaces in the Application layer, while their implementations live in the Infrastructure layer.

This way, the application services depend on the abstractions needed to run their use cases, without depending directly on Dapper or PostgreSQL.

The repositories in use include those responsible for:

- Customers;
- Vehicles;
- Services;
- Inventory items;
- Quotes;
- Service Orders;
- Users.

### Transactions and Unit of Work

Operations that write more than one aggregate must be atomic. When approving a quote or directly opening a Service Order, for example, the quote and the SO must be saved together or not at all.

For this, the Application layer defines the `IUnitOfWork` contract. Services delimit the transactional section with `ExecutarEmTransacaoAsync`, without depending on Dapper or PostgreSQL.

The implementation is in `Infrastructure/Database/DbSession`, registered with a per-request scope:

- Inside a transaction, the participating repositories (`OrcamentoRepository` and `OrdemServicoRepository`) share the same connection and transaction, and all writes are committed or rolled back together;
- Outside a transaction, each operation opens its own connection, keeping the behavior of the other flows;
- Repositories that need a local transaction, such as saving the quote items, join the Unit of Work transaction when it is active instead of opening their own transaction.

### SQL queries

The queries used by the repositories are kept in separate `.sql` files. This organization avoids concentrating large queries directly in C# classes and makes it easier to:

- Read the queries;
- Maintain them;
- Identify the operations performed on the database;
- Evolve the queries without mixing them with repository logic.

Dapper is used to run these queries and map the results.

### Database creation and initialization

The initial database structure is defined through SQL scripts versioned with the project.

The main scripts are:

```text
src/Infrastructure/Database/01-schema.sql
src/Infrastructure/Database/02-seed.sql
```

`01-schema.sql` creates the structure the application needs, including tables, relationships and constraints.

`02-seed.sql` adds the initial data needed to use the development environment, including the users used for authentication.

The same scripts are used in all environments, with no copies:

| Environment | How the scripts are run |
| --- | --- |
| Docker Compose | Directory mounted at PostgreSQL's `/docker-entrypoint-initdb.d` |
| Kubernetes | Published by Terraform in the `garagehub-db-init` ConfigMap, mounted at `/docker-entrypoint-initdb.d` |
| CI/CD | Applied with `psql` to the database used by the integration tests |

In Docker Compose and Kubernetes, the scripts only run when the PostgreSQL data volume is empty. To recreate the database from scratch, see [Troubleshooting](#-troubleshooting).

This allows a new environment to be created reproducibly without having to create the tables or insert the initial data manually.

### Data integrity

In addition to the validations performed by the application and the domain, the database also has responsibilities related to the integrity of the persisted data.

The model uses features such as:

- Primary keys;
- Foreign keys;
- Required fields;
- Uniqueness constraints;
- Constraints;
- Appropriate data types for each piece of information.

This way, the business rules stay concentrated in the application and the domain, while PostgreSQL also acts as an additional layer protecting the structural consistency of the data.

## 🛠️ Technologies used

GarageHub was developed using technologies from the .NET ecosystem, relational persistence, containerization, automated testing and continuous code quality analysis.

### Back-end

- **C#** — main language used to develop the application.
- **.NET 10** — platform used to build and run the project.
- **ASP.NET Core** — framework used to expose the REST API.
- **Swagger / OpenAPI** — documentation and interface for exploring the API endpoints. The specification is generated by `Microsoft.AspNetCore.OpenApi` and displayed by Swagger UI (`Swashbuckle.AspNetCore.SwaggerUI`).

### Validation

- **FluentValidation** — used in the domain validators to define the entities' validation rules.
- **Elekto.BrazilianDocuments** — used to validate CPF and CNPJ.

### Database and persistence

- **PostgreSQL** — relational database used to persist the information.
- **Npgsql** — ADO.NET driver used to connect to PostgreSQL.
- **Dapper** — micro ORM used to run SQL queries and map the data.

### Security

- **JWT (JSON Web Token)** — used for authentication and to protect the administrative endpoints.
- **BCrypt** — used to securely store and validate user passwords.

### Tests and coverage

- **xUnit** — framework used to implement the automated tests.
- **Moq** — library used to create mocks and isolate dependencies in unit tests.
- **FluentAssertions** — used to make test assertions more expressive and readable.
- **Microsoft.AspNetCore.Mvc.Testing** — used in integration tests to start the application in a test environment.
- **Coverlet** — collects and generates code coverage metrics.

The project has unit and integration tests, with coverage above the minimum requirement of **80% of the critical domains**.

### Containers and orchestration

- **Docker** — used to create a reproducible image of the application.
- **Docker Compose** — orchestrates the API, PostgreSQL and Mailpit, allowing the whole environment to start with a single command.
- **Kubernetes** — orchestration of the API, PostgreSQL and Mailpit, with autoscaling of the API.
- **kind (Kubernetes in Docker)** — local Kubernetes cluster running in Docker containers.
- **Kustomize** (built into `kubectl`) — composition of the manifests and generation of the Secret from an uncommitted file.
- **metrics-server** — collects the CPU and memory metrics used by the HPA.
- **Mailpit** — test SMTP server that captures and displays the notification emails.

### Infrastructure as code

- **Terraform** — provisioning of the kind cluster, the metrics-server (via Helm) and the database infrastructure.

### Quality and static analysis

- **SonarQube Cloud** — used for static code analysis, identifying vulnerabilities, reliability issues, Code Smells, duplications and tracking test coverage.

The project's final analysis showed a **passed Quality Gate**, an **A rating in Security, Reliability and Maintainability** and **96.7% code coverage**.

### CI/CD

- **GitHub Actions** — automates build, tests, coverage, SonarQube Cloud analysis, Docker image publishing and deployment to Kubernetes.
- **GitHub Container Registry (GHCR)** — registry for the API's Docker image.

The pipelines run on GitHub validate the project on every change: they check that the code compiles, that the tests still pass, that the quality criteria are still met and that the application works when deployed to Kubernetes.

### Stack summary

| Category | Technologies |
| --- | --- |
| Language | C# |
| Platform | .NET 10 |
| API | ASP.NET Core |
| Database | PostgreSQL |
| Persistence | Dapper, Npgsql |
| Authentication | JWT |
| Passwords | BCrypt |
| API documentation | Swagger / OpenAPI |
| Validation | FluentValidation, Elekto.BrazilianDocuments |
| Tests | xUnit, Moq, FluentAssertions |
| Integration tests | Microsoft.AspNetCore.Mvc.Testing |
| Coverage | Coverlet |
| Containers | Docker, Docker Compose |
| Orchestration | Kubernetes (kind), Kustomize, metrics-server |
| Email (testing) | Mailpit (SMTP) |
| Infrastructure as code | Terraform |
| Image registry | GitHub Container Registry (GHCR) |
| Quality | SonarQube Cloud |
| CI/CD | GitHub Actions |

## 🌐 REST API and documentation

GarageHub exposes its features through a **REST API**, using HTTP methods according to the operation performed on each resource.

The API is documented using **OpenAPI** and can be explored through the **Swagger** interface, available after starting the project at:

```text
http://localhost:8080/swagger
```

The documentation shows the available routes, parameters, input and output models, response codes and authentication information.

### OpenAPI specification

The complete endpoint specification is versioned in [`docs/openapi.json`](docs/openapi.json) (OpenAPI 3.1). The file can be viewed without starting the application and imported into tools such as:

- **Postman:** *Import* → select `docs/openapi.json`. A collection is generated with all endpoints, grouped by resource, and with Bearer authentication;
- **Swagger Editor:** at [editor.swagger.io](https://editor.swagger.io), *File* → *Import file*.

The server defined in the file is `http://localhost:8080`, the Docker Compose address. To use local Kubernetes, change it to `http://localhost:30080`.

The specification is generated by the API itself (`Microsoft.AspNetCore.OpenApi`) and served at `/openapi/v1.json`, the same address read by Swagger UI. To update the file after changing the endpoints, with the API running:

```bash
curl -s http://localhost:8080/openapi/v1.json | PYTHONUTF8=1 python3 -m json.tool --no-ensure-ascii > docs/openapi.json
```

### Customers

Manages the shop's customers.

| Method | Endpoint | Description | Authentication |
| --- | --- | --- | --- |
| `GET` | `/api/clientes` | Lists customers | JWT |
| `GET` | `/api/clientes/{id}` | Gets a customer by ID | JWT |
| `GET` | `/api/clientes/documento/{documento}` | Gets a customer by CPF/CNPJ | JWT |
| `POST` | `/api/clientes` | Registers a customer | JWT |
| `PUT` | `/api/clientes/{id}` | Updates a customer | JWT |
| `PATCH` | `/api/clientes/{id}/inativar` | Deactivates a customer | JWT |

### Vehicles

Handles registration and management of the vehicles associated with customers.

| Method | Endpoint | Description | Authentication |
| --- | --- | --- | --- |
| `GET` | `/api/Veiculos` | Lists vehicles | JWT |
| `GET` | `/api/Veiculos/{id}` | Gets a vehicle by ID | JWT |
| `GET` | `/api/Veiculos/placa/{placa}` | Gets a vehicle by license plate | JWT |
| `GET` | `/api/Veiculos/cliente/{clienteId}` | Lists a customer's vehicles | JWT |
| `POST` | `/api/Veiculos` | Registers a vehicle | JWT |
| `PUT` | `/api/Veiculos/{id}` | Updates the vehicle's data | JWT |
| `PATCH` | `/api/Veiculos/{id}/inativar` | Deactivates a vehicle | JWT |

### Services

Manages the catalog of services offered by the shop.

| Method | Endpoint | Description | Authentication |
| --- | --- | --- | --- |
| `GET` | `/api/Servicos` | Lists services | JWT |
| `GET` | `/api/Servicos/{id}` | Gets a service by ID | JWT |
| `GET` | `/api/Servicos/codigo/{codigoInterno}` | Gets by internal code | JWT |
| `POST` | `/api/Servicos` | Registers a service | JWT |
| `PUT` | `/api/Servicos/{id}` | Updates a service | JWT |
| `PATCH` | `/api/Servicos/{id}/preco` | Changes the service's price | JWT |
| `PATCH` | `/api/Servicos/{id}/inativar` | Deactivates a service | JWT |
| `PATCH` | `/api/Servicos/{id}/ativar` | Reactivates a service | JWT |
| `GET` | `/api/Servicos/tempo-medio` | Gets the average execution time of services | JWT |

### Parts, supplies and inventory

Inventory items represent the parts and supplies used by the shop.

| Method | Endpoint | Description | Authentication |
| --- | --- | --- | --- |
| `GET` | `/api/ItensEstoque` | Lists inventory items | JWT |
| `GET` | `/api/ItensEstoque/{id}` | Gets an item by ID | JWT |
| `GET` | `/api/ItensEstoque/codigo/{codigoInterno}` | Gets by internal code | JWT |
| `POST` | `/api/ItensEstoque` | Registers a part or supply | JWT |
| `PUT` | `/api/ItensEstoque/{id}` | Updates an item | JWT |
| `PATCH` | `/api/ItensEstoque/{id}/adicionar-estoque` | Adds quantity to stock | JWT |
| `PATCH` | `/api/ItensEstoque/{id}/remover-estoque` | Removes quantity from stock | JWT |
| `PATCH` | `/api/ItensEstoque/{id}/preco` | Changes the item's price | JWT |
| `PATCH` | `/api/ItensEstoque/{id}/inativar` | Deactivates an item | JWT |

### Quotes

Handles the flow of preparing, sending and deciding on quotes.

| Method | Endpoint | Description | Authentication |
| --- | --- | --- | --- |
| `GET` | `/api/Orcamentos` | Lists quotes | JWT |
| `GET` | `/api/Orcamentos/{id}` | Gets the details of a quote | JWT |
| `GET` | `/api/Orcamentos/cliente/{clienteId}` | Gets a customer's quotes | JWT |
| `GET` | `/api/Orcamentos/pendentes` | Lists pending quotes: awaiting the customer, then in preparation (oldest first) | JWT |
| `GET` | `/api/Orcamentos/status/{status}` | Lists quotes with the given status (e.g. `Aprovado`), oldest first | JWT |
| `POST` | `/api/Orcamentos` | Creates a quote | JWT |
| `POST` | `/api/Orcamentos/{id}/itens` | Adds an item to the quote | JWT |
| `DELETE` | `/api/Orcamentos/{id}/itens/{itemId}` | Removes an item from the quote | JWT |
| `PATCH` | `/api/Orcamentos/{id}/itens/{itemId}/quantidade` | Changes an item's quantity | JWT |
| `PATCH` | `/api/Orcamentos/{id}/itens/{itemId}/valor` | Changes an item's unit price | JWT |
| `PATCH` | `/api/Orcamentos/{id}/desconto` | Applies a discount to the quote | JWT |
| `PATCH` | `/api/Orcamentos/{id}/status` | Changes the quote's status (sending to the customer or cancellation) | JWT |
| `POST` | `/api/Orcamentos/{id}/aguardando-cliente` | Sends the quote for the customer's decision | JWT |
| `POST` | `/api/Orcamentos/{id}/aprovar` | Approves the quote | No |
| `POST` | `/api/Orcamentos/{id}/rejeitar` | Rejects the quote | No |
| `POST` | `/api/Orcamentos/{id}/cancelar` | Cancels the quote | JWT |

Approving the quote automatically generates the corresponding Service Order.

### Service Orders

Handles tracking of service execution after the quote is approved.

| Method | Endpoint | Description | Authentication |
| --- | --- | --- | --- |
| `GET` | `/api/OrdensServico` | Lists Service Orders | JWT |
| `POST` | `/api/OrdensServico` | Opens a Service Order with the given customer, vehicle, services and parts | JWT |
| `GET` | `/api/OrdensServico/{id}` | Gets a Service Order | JWT |
| `GET` | `/api/OrdensServico/{id}/status` | Gets the current status of a Service Order | JWT |
| `GET` | `/api/OrdensServico/em-andamento` | Lists ongoing Service Orders: in progress, then awaiting execution (oldest first) | JWT |
| `GET` | `/api/OrdensServico/acompanhamento/{placa}` | Tracks a vehicle's most recent SO by license plate | No |
| `PATCH` | `/api/OrdensServico/{id}/servicos/{ordemServicoServicoId}/status` | Changes the status of an SO service and recalculates the SO status | JWT |
| `POST` | `/api/OrdensServico/{id}/entregar` | Marks a completed SO as delivered | JWT |
| `GET` | `/api/OrdensServico/tempo-medio` | Gets the average time of completed SOs and the execution time of each one | JWT |

The Service Order also provides operations for advancing the services during execution, following the state transitions defined by the domain.

### Authentication

Administrative authentication is performed through the endpoint:

| Method | Endpoint | Description | Authentication |
| --- | --- | --- | --- |
| `POST` | `/api/Auth/login` | Authenticates the user and returns a JWT token | No |

The returned token must be used in the protected administrative operations.

### Health checks

The API provides two health check endpoints, which do not require authentication:

| Method | Endpoint | Description | Authentication |
| --- | --- | --- | --- |
| `GET` | `/health/live` | Liveness: indicates that the API is running and responding | No |
| `GET` | `/health/ready` | Readiness: indicates that the API is ready to receive requests, with the database reachable | No |

Both return `Healthy` when the check succeeds.

```text
Docker Compose:    http://localhost:8080/health/live
                   http://localhost:8080/health/ready
Local Kubernetes:  http://localhost:30080/health/live
                   http://localhost:30080/health/ready
```

### HTTP status codes

The API uses HTTP status codes to represent the outcome of operations. The main ones are:

| Code | Meaning |
| --- | --- |
| `200 OK` | Operation completed successfully |
| `201 Created` | Resource created successfully |
| `204 No Content` | Operation completed with no response body |
| `400 Bad Request` | Invalid request or business rule violation |
| `401 Unauthorized` | Missing or invalid authentication |
| `404 Not Found` | Resource not found |
| `500 Internal Server Error` | Unexpected error during processing |

The complete contracts, DTO schemas, parameters, responses and available operations can be found directly in the application's Swagger/OpenAPI.

## 🛡️ Security and validation

GarageHub's security was considered both in controlling access to the API and in validating the incoming data and protecting the business rules.

### JWT authentication

Administrative operations are protected using **JSON Web Token (JWT)**.

After authentication, the token identifies the user making the request and grants access to the application's protected resources.

JWT validation considers:

- Token signature;
- Issuer (`Issuer`);
- Audience (`Audience`);
- Expiration;
- Identification of the authenticated user.

The application also uses the user identified by the token to record creation and modification information for the entities.

### Data validation

The data received by the application is validated before it is used in the business flows.

The implemented validations include:

- CPF validation;
- CNPJ validation;
- Vehicle license plate validation;
- Address data validation;
- Required fields;
- Valid monetary values;
- Valid quantities;
- Consistency of the entities' data.

Beyond structural data validation, the entities themselves protect their invariants and prevent operations incompatible with their current state.

### Protecting the business rules

Critical rules do not depend only on the data sent by the API client.

The domain is responsible for preventing invalid operations, such as:

- Negative stock;
- Completing a service that has not been started;
- Invalid status changes;
- Operations incompatible with a quote that has already been closed;
- Adding invalid items to the flows;
- Inconsistent transitions during Service Order execution.

This approach prevents an important rule from being bypassed simply by calling another endpoint of the application directly.

### Global exception handling

The API has a middleware that centralizes the handling of exceptions raised during requests.

This allows domain errors and unexpected errors to be handled in a standardized way, avoiding duplicated handling in each controller and reducing unnecessary exposure of internal application details.

### Secret management

No credentials for the Kubernetes and CI/CD environments are committed to the repository:

| Environment | Source of the secrets |
| --- | --- |
| Docker Compose | `.env` file (ignored by Git). Without it, default development values are used |
| Local Kubernetes | `k8s/secrets.env` file (ignored by Git), converted into the `garagehub-secrets` Secret by kustomize's `secretGenerator` |
| CI/CD | GitHub Secrets `POSTGRES_PASSWORD` and `JWT_KEY`, automatically masked in the logs |

The `.env.example` and `k8s/secrets.env.example` templates contain only dummy values. The Terraform state and the kubeconfig are also ignored by Git, since they contain cluster access credentials.

On Kubernetes:

- The connection string is built from the Secret, so the database password exists in a single place;
- The API runs in the `Production` environment, which has no default connection string: if the configuration is missing, the application fails at startup instead of using development credentials;
- The container runs as an unprivileged user (`runAsNonRoot`, UID 1654) and without privilege escalation;
- PostgreSQL is not exposed outside the cluster.

> Kubernetes Secrets are only base64-encoded, not encrypted. In production, it would be advisable to enable etcd encryption at rest or use an external secret manager.

### Security analysis

The code is also subjected to static analysis using **SonarQube Cloud**.

During development, the security findings were reviewed and, where applicable, fixed.

Some findings related to credentials used exclusively in the academic and local environment were marked as accepted after analysis. These decisions are specific to this MVP and do not represent the recommended approach for production.

In a production environment, secrets, passwords, JWT keys and connection strings would be stored using appropriate secret management mechanisms and environment variables.

## 🐳 Docker

GarageHub uses **Docker** to provide a reproducible environment and simplify running the application locally. The same image is used by Docker Compose, by the local Kubernetes cluster and by the CI/CD pipeline.

### Dockerfile

The `Dockerfile` builds the API image.

The build uses multiple stages, separating the build environment from the final environment that runs the application.

In general, the process:

1. Copies only the project files (`.csproj`) and restores the API's dependencies. This layer is reused from the cache as long as the dependencies don't change;
2. Copies the source code, compiles and publishes the application;
3. Creates the final image using only the ASP.NET Core runtime;
4. Runs the API on port 8080 with an unprivileged user.

As a security improvement identified during the SonarQube Cloud analysis, the application in the final container runs as an **unprivileged user**, avoiding running the API as `root`. The user is referenced by its numeric UID (`$APP_UID`), which allows Kubernetes to validate the `runAsNonRoot` policy.

`.dockerignore` keeps the tests, documentation, infrastructure manifests and scripts, and `.env` files out of the image.

### Docker Compose

`docker-compose.yml` orchestrates the development environment.

The environment contains:

- GarageHub API container;
- PostgreSQL container, with a healthcheck (`pg_isready`);
- Mailpit container, which receives the API's emails (SMTP on port 1025 and interface at `http://localhost:8025`);
- Network used for communication between the services;
- Volume for data persistence;
- Settings needed for the API to connect to the database.

The API only starts after PostgreSQL is ready to accept connections. The database password and the JWT key are read from the `.env` file, with default development values when it doesn't exist.

### Database initialization

The first time the PostgreSQL container is created, the scripts versioned in the project are used to prepare the environment automatically.

```text
01-schema.sql
02-seed.sql
```

The first creates the database structure and the second adds the initial data needed to use the application.

### Persistence

PostgreSQL uses a Docker volume so that the data is preserved even when the containers are stopped.

The `docker compose down` command removes the containers but keeps the persisted data. To fully recreate the environment, including the database:

```bash
docker compose down -v
docker compose up --build
```

Using `-v` removes the volumes and, consequently, the previously stored data.

## 🧭 Infrastructure architecture

The Phase 2 infrastructure is split into two layers with separate responsibilities:

- **Terraform (`infra/`)** provisions the platform: the Kubernetes cluster, the metrics-server and the database infrastructure;
- **Manifests (`k8s/`)** describe the workloads: the API, PostgreSQL, Mailpit, their Services, configuration, secrets and autoscaling.

### Provisioned infrastructure diagram

```mermaid
flowchart TB
    cliente["HTTP client<br/>localhost:30080"]

    subgraph host["Host with Docker (local WSL 2 or GitHub Actions runner)"]
        subgraph kind["kind cluster 'garagehub' (Terraform) · 1 control-plane + 1 worker"]
            subgraph kube["Namespace kube-system"]
                ms["metrics-server<br/>(Helm · Terraform)"]
            end

            subgraph ns["Namespace garagehub (Terraform)"]
                svcapi["Service garagehub-api<br/>NodePort 30080"]
                hpa["HPA garagehub-api<br/>CPU 60% · memory 80% · 1 to 5 replicas"]
                dep["Deployment garagehub-api<br/>API pods (.NET 10)"]
                cm["ConfigMap<br/>garagehub-config"]
                sec["Secret<br/>garagehub-secrets"]
                svcdb["Service garagehub-db<br/>headless · 5432"]
                sts["StatefulSet garagehub-db<br/>postgres:18"]
                init["ConfigMap garagehub-db-init<br/>01-schema.sql · 02-seed.sql<br/>(Terraform)"]
                pvc[("PVC data-garagehub-db-0<br/>1 Gi · StorageClass garagehub-db<br/>(Terraform)")]
                svcmail["Service garagehub-mailpit<br/>ClusterIP · SMTP 1025 · web 8025"]
                mail["Deployment garagehub-mailpit<br/>axllent/mailpit"]
            end
        end
    end

    cliente --> svcapi
    svcapi --> dep
    dep --> svcdb
    svcdb --> sts
    sts --> pvc
    init --> sts
    cm --> dep
    sec --> dep
    sec --> sts
    dep -. emails .-> svcmail
    svcmail --> mail
    ms -. metrics .-> hpa
    hpa -. scales .-> dep
```

Resources marked **(Terraform)** are created by `infra/`. The others are created by the manifests in `k8s/`.

### Request flow

1. The client accesses `http://localhost:30080`. The port is published on the host by the kind node and, on Windows, forwarded by WSL 2.
2. The `garagehub-api` Service (NodePort) distributes the request across the ready API pods.
3. The API reaches PostgreSQL through the headless `garagehub-db` Service.
4. The data lives in the StatefulSet's persistent volume, which survives recreation of the database pod.
5. When a Service Order's status changes, the API sends the notification email to Mailpit through the `garagehub-mailpit` Service.
6. The HPA reads the metrics from the metrics-server and adjusts the number of API replicas according to the load.

## 🧱 Infrastructure with Terraform

The `infra/` directory provisions a local Kubernetes cluster with **kind** (Kubernetes in Docker), in which each cluster node is a Docker container. The solution is free, runs entirely on the local machine and is the same one used by the CI/CD pipeline, which creates an identical cluster on the GitHub Actions runner.

### Provisioned resources

| Resource | File | Description |
| --- | --- | --- |
| `kind_cluster.this` | `cluster.tf` | `garagehub` cluster with 1 control-plane node and 1 worker (Kubernetes v1.35). Publishes NodePort 30080 on the host |
| `helm_release.metrics_server` | `metrics-server.tf` | metrics-server (chart 3.14.0), which provides CPU and memory metrics to the HPA |
| `kubernetes_namespace_v1.garagehub` | `database.tf` | Namespace for the application and the database |
| `kubernetes_storage_class_v1.database` | `database.tf` | `garagehub-db` StorageClass for the PostgreSQL volume, with a `Retain` policy |
| `kubernetes_config_map_v1.database_init` | `database.tf` | `garagehub-db-init` ConfigMap with the `01-schema.sql` and `02-seed.sql` scripts, read directly from `src/Infrastructure/Database/` |

Providers used: `tehcyx/kind` 0.11, `hashicorp/kubernetes` 3.3 and `hashicorp/helm` 3.3, with versions recorded in `.terraform.lock.hcl`.

### Variables

| Variable | Default | Description |
| --- | --- | --- |
| `cluster_name` | `garagehub` | Cluster name. The kubectl context will be `kind-<cluster_name>` |
| `node_image` | `kindest/node:v1.35.0` (pinned by digest) | Node image (Kubernetes version) |
| `worker_count` | `1` | Number of worker nodes |
| `api_node_port` | `30080` | API port published on the host |
| `namespace` | `garagehub` | Application namespace |
| `metrics_server_chart_version` | `3.14.0` | metrics-server chart version |

No variable is required. To change the values, copy `infra/terraform.tfvars.example` to `infra/terraform.tfvars`.

### Prerequisites

The reference environment is **Windows with WSL 2 (Ubuntu)** and Docker Engine installed in WSL. The same commands work on Linux and macOS with Docker.

| Tool | Version used | Purpose |
| --- | --- | --- |
| Docker | 29 | Running the cluster nodes and building the image |
| Terraform | 1.16 | Provisioning the infrastructure |
| kubectl | 1.37 | Applying the manifests and operating the cluster |
| kind | 0.33 | Loading the local image into the cluster (`kind load`) |

Installation in WSL without administrator permissions, into `~/.local/bin`, verifying the official checksums:

```bash
mkdir -p ~/.local/bin && cd "$(mktemp -d)"

# kubectl
curl -fsSLO "https://dl.k8s.io/release/v1.37.1/bin/linux/amd64/kubectl"
curl -fsSLO "https://dl.k8s.io/release/v1.37.1/bin/linux/amd64/kubectl.sha256"
echo "$(cat kubectl.sha256)  kubectl" | sha256sum -c -

# kind
curl -fsSLo kind "https://github.com/kubernetes-sigs/kind/releases/download/v0.33.0/kind-linux-amd64"
curl -fsSLo kind.sha256 "https://github.com/kubernetes-sigs/kind/releases/download/v0.33.0/kind-linux-amd64.sha256sum"
echo "$(awk '{print $1}' kind.sha256)  kind" | sha256sum -c -

# Terraform
curl -fsSLO "https://releases.hashicorp.com/terraform/1.16.6/terraform_1.16.6_linux_amd64.zip"
curl -fsSLO "https://releases.hashicorp.com/terraform/1.16.6/terraform_1.16.6_SHA256SUMS"
grep linux_amd64.zip terraform_1.16.6_SHA256SUMS | sha256sum -c -
python3 -m zipfile -e terraform_1.16.6_linux_amd64.zip .

install -m 0755 kubectl kind terraform ~/.local/bin/
```

Open a new terminal so that `~/.local/bin` is added to the `PATH`, and check with `terraform -version`, `kubectl version --client` and `kind version`.

### Commands

Run from the repository root:

```bash
terraform -chdir=infra init       # downloads the providers
terraform -chdir=infra plan       # shows the 5 resources that will be created
terraform -chdir=infra apply      # creates the cluster and resources (about 2 minutes)
terraform -chdir=infra output     # kubectl context, namespace, API URL
terraform -chdir=infra destroy    # removes the cluster and all resources
```

After `apply`, the `kind-garagehub` context is added to `~/.kube/config` and becomes the current `kubectl` context:

```bash
kubectl get nodes                                    # 2 nodes Ready
kubectl top nodes                                    # metrics-server working
kubectl get storageclass garagehub-db
kubectl -n garagehub get configmap garagehub-db-init
```

The Terraform state (`terraform.tfstate`) is kept locally and is ignored by Git. When the SQL scripts change, run `terraform -chdir=infra apply` again to update the ConfigMap.

> **Kubernetes version:** the `tehcyx/kind` 0.11 provider internally uses the kind v0.31.0 library, which does not start nodes with Kubernetes 1.37. That's why the `node_image` variable uses the official image for that kind version (Kubernetes v1.35.0).

## 🚢 Kubernetes

The manifests are in `k8s/` and are applied with **kustomize**, built into `kubectl`:

```bash
kubectl apply -k k8s/
```

### Manifests

| File | Resource | Responsibility |
| --- | --- | --- |
| `kustomization.yaml` | — | Entry point: namespace, resource list, Secret generation and image tag |
| `configmap.yaml` | ConfigMap `garagehub-config` | Non-sensitive settings: environment, JWT issuer and audience, database host, port and name, SMTP server |
| `secrets.env.example` | Secret `garagehub-secrets` | Template for `secrets.env` (not committed), converted into a Secret by `secretGenerator` |
| `postgres-statefulset.yaml` | StatefulSet `garagehub-db` | PostgreSQL 18 with a 1 Gi persistent volume and initialization scripts |
| `postgres-service.yaml` | Service `garagehub-db` (headless) | Stable DNS for the database, reachable only inside the cluster |
| `api-deployment.yaml` | Deployment `garagehub-api` | API pods, with probes, requests and limits |
| `api-service.yaml` | Service `garagehub-api` (NodePort 30080) | Exposes the API outside the cluster |
| `api-hpa.yaml` | HorizontalPodAutoscaler `garagehub-api` | Autoscaling of the API from 1 to 5 replicas |
| `mailpit-deployment.yaml` | Deployment `garagehub-mailpit` | Test SMTP server that captures the email notifications (messages in memory) |
| `mailpit-service.yaml` | Service `garagehub-mailpit` (ClusterIP) | SMTP (1025) for the API and web interface (8025), accessible via `kubectl port-forward` |

The manifests depend on the resources created by Terraform: the `garagehub` namespace, the `garagehub-db` StorageClass and the `garagehub-db-init` ConfigMap.

The generated Secret's name gets a hash suffix (for example, `garagehub-secrets-78cm6g72hc`). When the values change, the name changes and the pods are automatically recreated with the new configuration.

### API configuration in the cluster

| Item | Configuration |
| --- | --- |
| Resources | Requests of 100m CPU and 256Mi memory. Limits of 500m CPU and 512Mi memory |
| Readiness probe | `GET /health/ready`: checks database access. While it fails, the pod receives no traffic |
| Liveness probe | `GET /health/live`: does not query the database, so that a PostgreSQL outage doesn't cause cascading restarts |
| Probe timeout | 3 seconds, so that slower responses during CPU spikes don't remove pods from the Service |
| Updates | Rolling update with `maxUnavailable: 0`: the new pod is ready before the old one is removed |
| Security | `runAsNonRoot` and `allowPrivilegeEscalation: false` |
| Replicas | Not set in the Deployment, since they are controlled by the HPA |

### Local deployment

Prerequisite: cluster provisioned with `terraform -chdir=infra apply`.

**1. Create the secrets file** from the template and set your own values:

```bash
cp k8s/secrets.env.example k8s/secrets.env
```

To generate random values:

```bash
openssl rand -hex 24   # POSTGRES_PASSWORD
openssl rand -hex 32   # JWT_KEY (minimum of 32 characters)
```

**2. Run the deployment:**

```bash
bash scripts/deploy-local.sh
```

The script checks the prerequisites, builds the `garagehub-api:local` image, loads the image into the kind nodes, applies the manifests with `kubectl apply -k k8s/` and waits for PostgreSQL, Mailpit and the API to be ready. On a new deployment, the API pods are restarted to use the updated image.

**3. Check the application:**

```bash
kubectl -n garagehub get pods,services,hpa
bash scripts/smoke-test.sh
```

The smoke test checks the health checks, Swagger, the rejection of requests without a token, login and two protected endpoints.

The API is available at `http://localhost:30080/swagger`, with the same administrator user as the Docker Compose environment.

### Useful commands

```bash
kubectl -n garagehub logs -l app.kubernetes.io/name=garagehub-api -f    # API logs
kubectl -n garagehub top pods                                            # CPU and memory usage
kubectl -n garagehub rollout restart deployment/garagehub-api            # restarts the API
kubectl -n garagehub exec -it garagehub-db-0 -- psql -U postgres -d garagehub
kubectl -n garagehub port-forward svc/garagehub-mailpit 8025:8025        # Mailpit interface
```

### Resilience

Behaviors verified in the local cluster:

- **Persistence:** when the PostgreSQL pod is deleted, the StatefulSet recreates it with the same volume and the data remains available.
- **Database unavailable:** the readiness probe removes the API from the Service without restarting it, and the API automatically receives traffic again when the database comes back.

## 📈 Autoscaling (HPA)

The HorizontalPodAutoscaler adjusts the number of API replicas based on CPU and memory usage, measured by the metrics-server.

| Parameter | Value |
| --- | --- |
| Replicas | Minimum 1, maximum 5 |
| CPU target | 60% of the request (100m) |
| Memory target | 80% of the request (256Mi) |
| Scale up | Immediate, able to double the number of replicas every 15 seconds |
| Scale down | After 60 seconds below the targets, one replica every 30 seconds |

The scale-down stabilization window was reduced from the Kubernetes default (300 seconds) to 60 seconds to make the demo easier.

### Demo

```bash
bash scripts/load-test.sh
```

The script creates a temporary pod in the cluster that makes parallel requests to `POST /api/Auth/login`. Login validates the password with BCrypt, a CPU-intensive operation, which quickly raises the pods' CPU usage. Every 15 seconds, the script shows the HPA state and the pods' resource usage and, at the end, the scaling events.

| Variable | Default | Description |
| --- | --- | --- |
| `DURATION` | `180` | Load duration, in seconds |
| `WORKERS` | `10` | Concurrent requests |
| `SCALE_DOWN_WAIT` | `240` | Time spent watching the scale-down after the load (0 to skip) |
| `INTERVAL` | `15` | Interval between readings, in seconds |

Example: `DURATION=300 WORKERS=20 bash scripts/load-test.sh`. To watch in another terminal: `kubectl -n garagehub get hpa -w`.

### Results

Run on the local cluster with the default parameters:

| Moment | CPU (target 60%) | Memory (target 80%) | Replicas |
| --- | --- | --- | --- |
| Before the load | 2% | 20% | 1 |
| 30 s into the load | 460% | 21% | 1 → 2 |
| 45 to 75 s into the load | 499% → 86% | 15% | 4 → 5 |
| End of the load (180 s) | 365% | 21% | 5 |
| 90 s after the load | 4% | 21% | 4 |
| 180 s after the load | 3% | 24% | 1 |

Events recorded by the HPA:

```text
New size: 2; reason: cpu resource utilization (percentage of request) above target
New size: 4; reason: cpu resource utilization (percentage of request) above target
New size: 5; reason: cpu resource utilization (percentage of request) above target
New size: 4; reason: All metrics below target
New size: 3; reason: All metrics below target
New size: 2; reason: All metrics below target
New size: 1; reason: All metrics below target
```

During the load, no pod was restarted and the probes did not fail.

In this application, memory usage stays stable under load (between 15% and 24% of the request), so the observed trigger is CPU. The memory target protects against memory growth scenarios. The API uses the workstation GC (`DOTNET_gcServer=0`), which retains less memory per pod and allows the replicas to be scaled down after the load.

## 🧪 Tests and coverage

GarageHub has an automated testing strategy that combines **unit tests and integration tests**, validating both isolated rules and the main flows executed by the complete application.

The tests were written using **xUnit**, **Moq** and **FluentAssertions**.

### Unit tests

The unit tests focus mainly on the domain rules and the Application layer services.

They validate behaviors such as:

- Creating and updating entities;
- Domain validations;
- Status transitions;
- Quote approval and rejection;
- Applying discounts;
- Handling quote items;
- Inventory control;
- Executing and completing services;
- Service Order behavior;
- Direct Service Order opening;
- Email notification when the SO status changes, including when sending fails (the SO is updated and the error is logged);
- SMTP sending timeout when the server doesn't respond;
- Unit of Work transaction commit and rollback;
- Application layer use cases;
- Handling of invalid scenarios and expected exceptions.

The external dependencies of the Application Services are isolated using mocks, allowing each use case's behavior to be validated without depending on the database.

### Integration tests

In addition to the unit tests, integration tests were implemented to validate the communication between different application components.

These tests start the API using `Microsoft.AspNetCore.Mvc.Testing` and make real HTTP requests against the test application.

The covered flows include:

- Administrative authentication;
- Validation of access to protected endpoints;
- Registering and looking up customers;
- Registering and looking up vehicles;
- Managing inventory items;
- Creating and looking up quotes;
- Quote approval;
- Automatic generation of the Service Order;
- Sending the notification when an SO service's status changes (with SMTP sending replaced by an in-memory fake);
- Liveness and readiness health checks;
- Integration between API, Application, Domain, Infrastructure and PostgreSQL.

This way, the integration tests complement the unit tests by checking that the components work correctly together.

### Running the tests

To run the whole suite:

```bash
dotnet test tests/Tests/Tests.csproj
```

To run only the integration tests:

```bash
dotnet test tests/Tests/Tests.csproj --filter FullyQualifiedName~Integration /p:Threshold=0
```

The `Threshold=0` parameter in the second command lets the integration tests run on their own without applying the global minimum coverage rule to that subset.

### Coverage

Code coverage is collected using **Coverlet**.

The project sets a minimum threshold of:

```text
80% line coverage in the critical domains
```

The configuration focuses the measurement mainly on the **Domain** and the **Application Services**, preventing essentially structural classes, such as DTOs, interfaces, enums and infrastructure details, from distorting the metric used to evaluate the system's critical rules.

In the final analysis integrated with SonarQube Cloud, the project showed:

```text
Coverage: 96.7%
```

The result exceeds the 80% minimum requirement set for the project.

## 🔍 Code quality and SonarQube

GarageHub uses **SonarQube Cloud** for static analysis and continuous tracking of code quality.

The analysis is integrated with the repository and runs through the GitHub Actions pipeline.

### Analyzed aspects

SonarQube is used to track aspects such as:

- Security;
- Reliability;
- Maintainability;
- Vulnerabilities;
- Code Smells;
- Security Hotspots;
- Code duplication;
- Test coverage.

During development, the identified findings were analyzed individually and several improvements were made to the code.

### Improvements made

The types of improvements made based on the analysis findings include:

- Running the container with an unprivileged user;
- Better use of asynchronous operations;
- Propagating `CancellationToken` where applicable;
- Reducing code duplication;
- Simplifying structures using LINQ;
- Better nullability handling;
- Refactoring properties that threw exceptions;
- Reviewing complexity and number of parameters;
- General readability and maintainability improvements.

Findings related to the SQL files were also analyzed. Rules incompatible with PostgreSQL or aimed specifically at other dialects were evaluated considering the technology actually used by the project.

### Accepted Issues

Some security findings related to development credentials were kept as **Accepted Issues**.

These cases involve only data used in the academic and local environment, with no access to real systems, users or information.

Accepting these items was a conscious decision for the context of this MVP. In a production environment, credentials, hashes, JWT keys and other secrets should not remain directly in committed files.

### Analysis results

After the fixes and analyses, the project achieved:

| Metric | Result |
| --- | --- |
| Quality Gate | **Passed** |
| Security | **A** |
| Reliability | **A** |
| Maintainability | **A** |
| Open Security Issues | **0** |
| Security Hotspots | **0** |
| Coverage | **96.7%** |
| Duplications | **1.3%** |

The **passed Quality Gate** indicates that the quality criteria configured for the project were met after the code analysis.

## 🔄 CI/CD with GitHub Actions

The project has a single workflow:

| Workflow | File | Triggers | Responsibility |
| --- | --- | --- | --- |
| CI/CD | `.github/workflows/ci-cd.yml` | Push to `main`, pull requests and manual runs | Build, tests with coverage, SonarQube Cloud analysis, Docker image and deployment to Kubernetes |

The SonarQube analysis reuses the build and test run of the `build-test` job, so the project is compiled and tested only once per commit.

### Deployment strategy

The project's Kubernetes cluster is local (kind on WSL) and cannot be reached by the GitHub Actions runners, which run in the cloud. So that the deployment is actually performed and verifiable on every change, the pipeline creates an **ephemeral cluster on the runner itself** using the same Terraform from `infra/`, applies the same manifests from `k8s/` with the newly published image, checks the application and removes the cluster at the end.

This way, every push to `main` proves that the infrastructure, the manifests and the published image work together, at no cost and without exposing the local environment. Locally, the same deployment is performed by `scripts/deploy-local.sh`.

### Pipeline flow

```mermaid
flowchart LR
    pr["Pull request"] --> bt
    push["Push to main<br/>or manual run"] --> bt

    bt["build-test<br/>PostgreSQL 18 · schema and seed<br/>restore · build · tests<br/>SonarQube analysis (optional)"]
    bt --> img["image<br/>docker build with cache"]

    img -- "pull request:<br/>only validates the Dockerfile" --> fim(["end"])
    img -- "main" --> ghcr[("GHCR<br/>garagehub-api<br/>tags sha-xxxxxxx and latest")]

    ghcr --> dep

    subgraph dep["deploy (GitHub Actions runner)"]
        direction TB
        tf["terraform apply<br/>kind cluster + metrics-server + database infra"]
        load["docker pull of the published image<br/>kind load"]
        secrets["k8s/secrets.env generated<br/>from the GitHub Secrets"]
        apply["kubectl apply -k k8s/<br/>waits for the database, Mailpit and API rollouts"]
        smoke["smoke test"]
        hpa["HPA demo"]
        destroy["terraform destroy"]
        tf --> load --> secrets --> apply --> smoke --> hpa --> destroy
    end
```

### Jobs

| Job | Runs on | Steps |
| --- | --- | --- |
| `build-test` | All events | PostgreSQL 18 as a service, running the schema and seed, restore, build, unit and integration tests (with 80% minimum coverage) and sending the analysis to SonarQube Cloud |
| `image` | All events | Image build with cache. On pull requests, only validates the Dockerfile. On `main`, publishes to GHCR with the `sha-<commit>` and `latest` tags |
| `deploy` | Push to `main` and manual runs | `terraform apply` (kind cluster on the runner), loading the published image, generating the Secret from the GitHub Secrets, `kubectl apply -k`, waiting for the database, Mailpit and API rollouts, smoke test, HPA demo and `terraform destroy` |

The HPA demo step is informational: since the result depends on the runner's resources, it does not fail the pipeline. The HPA values and the pods' resource usage are recorded in the log of the **Demonstração do HPA** (HPA demo) step of the `deploy` job.

On failure, the **Diagnóstico** (diagnostics) step shows the state of the resources, the events and the pod logs. The cluster is always removed at the end, even when an earlier step fails.

### Required configuration

Repository secrets (**Settings → Secrets and variables → Actions**):

| Secret | Usage |
| --- | --- |
| `POSTGRES_PASSWORD` | PostgreSQL password in the ephemeral cluster |
| `JWT_KEY` | Signing key for the JWT tokens (minimum of 32 characters) |
| `SONAR_TOKEN` | SonarQube Cloud token, used by the analysis in the `build-test` job. Optional: without it, the analysis is skipped |

Publishing to GHCR uses the `GITHUB_TOKEN` automatically generated by GitHub Actions, with no need to configure credentials.

### Published image

```text
ghcr.io/beatavernaro/garagehub-api:latest
ghcr.io/beatavernaro/garagehub-api:sha-<commit>
```

The `sha-<commit>` tag identifies exactly the code that produced the image and is the one used by the deployment.

### Database in CI

Since the integration tests depend on PostgreSQL, the workflow starts an isolated database instance during its run and runs the `01-schema.sql` and `02-seed.sql` scripts before the tests.

This allows the integration tests to run in a fresh, reproducible environment, without depending on the database used during local development.

### SonarQube analysis

The analysis is part of the `build-test` job and reuses the same build and test run, with the coverage generated by coverlet:

```text
Code checkout (full history) → .NET setup → PostgreSQL startup
→ Schema creation and seed → Java setup → SonarQube analysis start
→ Restore → Build → Unit and integration tests with coverage → Sending the analysis to SonarQube Cloud
```

The SonarQube steps are **optional** and do not interrupt the pipeline:

- they use `continue-on-error`, so a failure in the analysis does not fail the job or prevent the image from being published and deployed;
- they have a time limit (5 minutes to start and 10 to send the analysis), so that a slow service doesn't stall the pipeline;
- they are skipped when the `SONAR_TOKEN` secret is not configured;
- when the analysis does not complete, the **SonarQube - aviso** (warning) step records an alert in the run summary.

The build and tests remain mandatory: if they fail, the pipeline stops as usual.

## 🩺 Troubleshooting

| Symptom | Likely cause | Solution |
| --- | --- | --- |
| `docker` is not recognized in PowerShell or Git Bash | Docker Engine installed inside WSL | Run the infrastructure commands in the WSL terminal |
| In WSL, `Could not resolve host` or failure to pull images | WSL DNS unavailable | Add `[wsl2]` and `dnsTunneling=true` to the `%USERPROFILE%\.wslconfig` file and run `wsl --shutdown` |
| `terraform apply` fails at `kubeadm init` | Node image incompatible with the provider | Use the default value of the `node_image` variable (Kubernetes v1.35.0) |
| `terraform destroy` fails with `Failed to read namespace` or `connection refused` on `localhost` | The cluster was removed or will be replaced and the providers were left without an endpoint | `terraform -chdir=infra destroy -refresh=false` |
| The cluster is in the state but doesn't respond (for example, after restarting the machine) | The kind node containers were not restarted | `docker start garagehub-control-plane garagehub-worker`. If the cluster doesn't work again, recreate it with `destroy -refresh=false` and `apply` |
| HPA shows `<unknown>` for the targets | metrics-server still collecting the first metrics | Wait about 1 minute and check with `kubectl -n garagehub top pods` |
| `localhost:30080` doesn't respond on Windows | WSL port forwarding | Test in WSL with `curl localhost:30080/health/live`. If it works, access it through the WSL IP (`hostname -I`) |
| `deploy-local.sh` reports that `k8s/secrets.env` is missing | Secrets file not created | `cp k8s/secrets.env.example k8s/secrets.env` and set your own values |
| Port 30080 or 8080 in use | Another process using the port | Change `api_node_port` in Terraform and `nodePort` in `k8s/api-service.yaml`, or the port in `docker-compose.yml` |
| Changes to the SQL scripts don't show up in the database | The scripts only run with an empty volume | Recreate the database as shown below |

### Recreating the database

Docker Compose:

```bash
docker compose down -v
docker compose up --build
```

Kubernetes:

```bash
terraform -chdir=infra apply                                 # updates the ConfigMap with the scripts
kubectl -n garagehub delete statefulset garagehub-db
kubectl -n garagehub delete pvc data-garagehub-db-0
kubectl apply -k k8s/                                        # recreates the database with a new volume
kubectl -n garagehub rollout restart deployment/garagehub-api
```

With the `Retain` policy, the previous volume remains with `Released` status and can be removed with `kubectl delete pv <name>`. You can also recreate the whole environment with `terraform -chdir=infra destroy`, `terraform -chdir=infra apply` and `bash scripts/deploy-local.sh`.

## 📝 Technical decisions, assumptions and MVP limitations

GarageHub was developed as an academic MVP. Some decisions were made to balance simplicity, architectural clarity and meeting the requirements defined for this phase.

### Monolith

The application was implemented as a **monolith**, as proposed for the MVP.

The internal separation into Domain, Application, Infrastructure and API keeps responsibilities well defined without introducing the operational complexity of a distributed architecture.

### Dapper and explicit SQL

Dapper was chosen as the persistence mechanism to keep explicit control over the queries executed against PostgreSQL.

This decision also keeps the repositories relatively simple and allows the SQL queries to be reviewed directly.

### Information snapshots

Quote items and information carried over to the Service Order preserve the relevant data from the moment the operation took place.

This decision prevents future changes to a service or inventory item record from retroactively modifying information belonging to a previous service.

### Quote expiration

Quotes have an expiration rule to prevent proposals from remaining available for approval indefinitely.

Expiration is part of the domain rules and is checked during the quote-related flows.

### Local Kubernetes with kind

kind runs a complete Kubernetes cluster in Docker containers, with no virtual machines and at no cost. It works on WSL 2 with Docker Engine and also on GitHub Actions runners, which allows the same infrastructure to be used locally and in the pipeline.

### Ephemeral cluster in CI/CD

Since the local cluster is not reachable by GitHub's runners, the automated deployment happens on a cluster created and removed on every run. The alternative of a self-hosted runner in the local environment was ruled out, since it would depend on the machine being on and would expose the local environment to running workflows.

### Separation between Terraform and manifests

Terraform provisions the platform (cluster, metrics-server and database infrastructure), while the manifests in `k8s/` describe the workloads. The SQL scripts are read by Terraform directly from `src/`, keeping a single source for the schema and seed across all environments.

### PostgreSQL in a StatefulSet

The database runs in a StatefulSet with one replica and a persistent volume, which ensures a stable identity and data preservation. High availability and database replication are out of scope for this MVP; in production, it would be advisable to use a managed service or a PostgreSQL operator.

### Secrets generated from an uncommitted file

Kustomize's `secretGenerator` generates the Secret from `k8s/secrets.env`, which is not committed. This way, the Secret is declared alongside the other manifests without any credentials being stored in the repository.

### Development credentials

The project has credentials intended exclusively for local execution and academic evaluation.

This approach makes it easy to start the environment through Docker with no additional configuration steps. The Docker Compose default values can be overridden by the `.env` file, while the Kubernetes and CI/CD environments don't use committed credentials.

In production, this strategy would be replaced by proper secret management, per-environment configuration and credential rotation.

### MVP scope

Since this is the first version of the system, the goal is to cover the shop's core flows and demonstrate the application of the architectural, domain, quality and security concepts defined for the phase.

Features of a complete commercial solution, such as web/mobile interfaces, external notifications, payment system integrations, production infrastructure and advanced observability mechanisms, are not part of the scope of this version.

On the infrastructure side, the following are also out of scope: Ingress and TLS, database high availability, remote Terraform state and cloud environments. The metrics-server uses `--kubelet-insecure-tls`, which is acceptable only in the local cluster.

The architecture and separation of responsibilities were structured to allow new features to be added as the system evolves.

## 👩‍💻 Author

[**Beatriz Tavernaro**](https://www.linkedin.com/in/beatriz-tavernaro)

Project developed for the **Tech Challenge – Phases 1 and 2 of FIAP's Pós Tech in Software Architecture**.

This repository is for academic purposes and was developed as part of the practical application of the concepts covered during the phase.
