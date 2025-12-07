# ECommerce Using ASP.NET & Entity Framework

[![.NET](https://img.shields.io/badge/.NET-7.0-blue)](https://dotnet.microsoft.com/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

A layered **E-Commerce solution** built with **ASP.NET Core**, **Entity Framework Core**, and follows **Clean Architecture** principles.

---

## Table of Contents

* [Folder Structure](#folder-structure)
* [Project Dependencies](#project-dependencies)
* [Key Principles](#key-principles)
* [File Naming Conventions](#file-naming-conventions)
* [CSProj References Example](#csproj-references-example)

---

## Folder Structure

```text
ECommerce.Solution/
│
├── src/
│   ├── ECommerce.Domain/          # Core Business Layer
│   │   ├── Entities/              # Domain Entities
│   │   ├── Interfaces/            # Repository Contracts
│   │   ├── Enums/                 # Domain Enumerations
│   │   ├── Exceptions/            # Domain Exceptions
│   │   └── ECommerce.Domain.csproj
│   │
│   ├── ECommerce.Application/     # Business Logic Layer
│   │   ├── DTOs/                  # Data Transfer Objects
│   │   ├── Services/              # Business Services
│   │   ├── Mappings/              # AutoMapper Profiles
│   │   ├── Validators/            # FluentValidation
│   │   ├── Helpers/               # Utility Classes
│   │   └── ECommerce.Application.csproj
│   │
│   ├── ECommerce.Infrastructure/  # Data Access Layer
│   │   ├── Data/                  # DbContext & Configurations
│   │   ├── Repositories/          # Repository Implementations
│   │   ├── Identity/              # Auth & Security
│   │   ├── Services/              # Infrastructure Services
│   │   ├── Migrations/            # EF Core Migrations
│   │   └── ECommerce.Infrastructure.csproj
│   │
│   └── ECommerce.API/             # Presentation Layer
│       ├── Controllers/           # API Controllers
│       ├── Middleware/            # Custom Middleware
│       ├── Filters/               # Action Filters
│       ├── Extensions/            # Extension Methods
│       ├── Configurations/        # App Configurations
│       ├── wwwroot/               # Static Files
│       ├── appsettings.json
│       ├── Program.cs
│       └── ECommerce.API.csproj
│
├── tests/                         # Test Projects
│   ├── ECommerce.UnitTests/
│   ├── ECommerce.IntegrationTests/
│   └── ECommerce.FunctionalTests/
│
├── docs/                           # Documentation
├── scripts/                        # Utility Scripts
├── .gitignore
├── .editorconfig
├── README.md
├── LICENSE
└── ECommerce.sln
```

---

## Project Dependencies

```text
ECommerce.API
    ↓
    ├── ECommerce.Application
    └── ECommerce.Infrastructure

ECommerce.Application
    ↓
    └── ECommerce.Domain

ECommerce.Infrastructure
    ↓
    └── ECommerce.Domain

ECommerce.Domain
    ↓
    └── None (Pure Domain Logic)
```

---

## Key Principles

1. **Domain Layer (Core)**

   * No dependencies on other projects
   * Contains entities, interfaces, and core business logic
   * Framework-agnostic

2. **Application Layer (Use Cases)**

   * Depends only on Domain
   * Contains DTOs, service interfaces, and orchestration logic
   * Independent of infrastructure details

3. **Infrastructure Layer (Implementation)**

   * Implements Domain interfaces
   * Contains EF Core, database, external services
   * Can be swapped without affecting other layers

4. **API Layer (Presentation)**

   * Depends on Application and Infrastructure
   * Entry point for HTTP requests
   * Contains controllers, middleware, and filters
   * Thin layer; delegates work to services

---

## File Naming Conventions

| Type            | Example                                   |
| --------------- | ----------------------------------------- |
| Entities        | Product.cs, Order.cs                      |
| Interfaces      | IProductService.cs, IProductRepository.cs |
| Implementations | ProductService.cs, ProductRepository.cs   |
| DTOs            | ProductDto.cs, CreateProductDto.cs        |
| Controllers     | ProductsController.cs (plural)            |
| Configurations  | ProductConfiguration.cs                   |
| Validators      | CreateProductValidator.cs                 |
| Tests           | ProductServiceTests.cs                    |

---

## CSProj References Example

```xml
<!-- ECommerce.API.csproj -->
<ItemGroup>
  <ProjectReference Include="..\ECommerce.Application\ECommerce.Application.csproj" />
  <ProjectReference Include="..\ECommerce.Infrastructure\ECommerce.Infrastructure.csproj" />
</ItemGroup>

<!-- ECommerce.Application.csproj -->
<ItemGroup>
  <ProjectReference Include="..\ECommerce.Domain\ECommerce.Domain.csproj" />
</ItemGroup>

<!-- ECommerce.Infrastructure.csproj -->
<ItemGroup>
  <ProjectReference Include="..\ECommerce.Domain\ECommerce.Domain.csproj" />
</ItemGroup>

<!-- ECommerce.Domain.csproj -->
<ItemGroup>
  <!-- No project references -->
</ItemGroup>
```

---

✅ This README is now **GitHub-ready**, easy to navigate, and explains both the folder structure and architecture.

---

If you want, I can also **add a nice visual diagram** for GitHub showing the dependency flow between layers—it will make the repo look very professional.

Do you want me to do that?
