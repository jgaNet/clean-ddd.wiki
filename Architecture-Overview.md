# Architecture Overview

This project implements a comprehensive architecture that combines Clean Architecture with Domain-Driven Design (DDD) and CQRS pattern. The architecture provides:

- **Separation of concerns**: Organized into distinct layers with well-defined responsibilities
- **Business logic isolation**: Domain logic protected from infrastructure concerns
- **Testability**: Components can be tested in isolation
- **Maintainability**: Clear boundaries between components
- **Modularity**: Bounded contexts with clear boundaries

## Clean Architecture

The project follows Clean Architecture principles with concentric layers:

![Clean Architecture](https://blog.cleancoder.com/uncle-bob/images/2012-08-13-the-clean-architecture/CleanArchitecture.jpg)

- **Domain Layer** (center): Contains business entities, value objects, and core business rules
- **Application Layer**: Contains use cases (command/query handlers) that orchestrate domain entities
- **Infrastructure Layer**: Contains adapters to external systems, repositories, and query services
- **Presentation Layer**: Contains controllers, routes, and API schemas

Dependencies point inward, with inner layers having no knowledge of outer layers.

## Domain-Driven Design

The project applies DDD principles:

- **Bounded Contexts**: Separate domains (Users, Operations) with clear boundaries
- **Ubiquitous Language**: Consistent terminology within each context
- **Entity Objects**: Objects with identity and lifecycle (User)
- **Value Objects**: Immutable objects representing attributes (UserEmail, UserId)
- **Domain Services**: Domain-specific operations that don't belong to entities
- **Repositories**: Abstraction for persistence
- **Domain Events**: Communication of state changes
- **Factories**: For complex entity creation

## CQRS Pattern

The project implements Command Query Responsibility Segregation:

- **Commands**: Write operations that modify state (CreateUser)
- **Queries**: Read operations that return data without side effects (GetUsers)
- **Separate Handlers**: Commands and queries handled by separate handlers
- **Separate Models**: Read and write models can be optimized for their specific use cases

## Key Architectural Patterns

- **Event-Driven Architecture**: Communication between bounded contexts via events
- **Result Pattern**: Operations return Result objects for explicit success/failure handling
- **Operation Tracking**: Commands tracked as operations with status and metadata
- **Module Builder Pattern**: Fluent API for wiring modules together
- **Repository Pattern**: Abstraction for data persistence
- **Mapper Pattern**: For translating between domain and DTO representations