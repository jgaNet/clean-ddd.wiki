# Project Structure

The project is organized according to Clean Architecture and DDD principles, with a focus on separation of concerns.

## Directory Structure

```
src/
├── @Primitives/              # Core abstractions and base classes
├── Bootstrap/                # Application setup and configuration
│   └── Fastify/              # Fastify server configuration
├── Contexts/                 # Bounded contexts (business domains)
│   ├── Tracker/              # Tracker bounded context
│   │   ├── Application/      # Application layer (use cases)
│   │   │   ├── Queries/      # Query handlers
│   │   │   └── DTOs.ts       # Data Transfer Objects
│   │   ├── Domain/           # Domain layer (business logic)
│   │   │   └── TrackedOperation/    # TrackedOperation entity and related components
│   │   ├── Infrastructure/   # Infrastructure layer
│   │   │   ├── Queries/      # Query service implementations
│   │   │   ├── Repositories/ # Repository implementations
│   │   │   └── Services/     # Additional services
│   │   ├── Presentation/     # Presentation layer (API)
│   │   │   └── API/          # API controllers and routes
│   │   └── module.local.ts   # Module configuration
│   │
│   └── Users/                # Users bounded context
│       ├── Application/      # Application layer (use cases)
│       │   ├── Commands/     # Command handlers
│       │   ├── Events/       # Event handlers
│       │   ├── Queries/      # Query handlers
│       │   └── DTOs.ts       # Data Transfer Objects
│       ├── Domain/           # Domain layer (business logic)
│       │   └── User/         # User entity and related components
│       ├── Infrastructure/   # Infrastructure layer
│       │   ├── Queries/      # Query service implementations
│       │   └── Repositories/ # Repository implementations
│       ├── Presentation/     # Presentation layer (API)
│       │   └── API/          # API controllers and routes
│       ├── module.local.ts   # Local module configuration
│       └── module.mock.ts    # Mock module configuration for testing
│
└── SharedKernel/             # Cross-cutting concerns
    ├── Infrastructure/       # Shared infrastructure
    │   ├── DataSources/      # Data source implementations
    │   └── EventEmitter/     # Event emitter implementations
    └── Presentation/         # Shared presentation components
        └── API/              # Shared API components
```

## Key Directories

### @Primitives

Core abstractions and base classes that form the foundation of the application:

- Entity, ValueObject - Base domain building blocks
- CommandHandler, QueryHandler - For processing commands and queries
- EventBus, EventHandler - For event-driven communication
- Module, Application - For application structure
- Repository, DataSource - For data access
- Result - For functional error handling

### Bootstrap

Application initialization and configuration:

- Server setup (Fastify)
- Swagger documentation
- Application settings
- Module registration

### Contexts

Each bounded context represents a distinct business domain:

- **Domain Layer**: Entities, value objects, domain events, business rules
- **Application Layer**: Use cases (command and query handlers)
- **Infrastructure Layer**: External dependencies, repositories
- **Presentation Layer**: Controllers, routes, DTOs
- **Module Configuration**: Wiring everything together

The project currently has two main contexts:
1. **Users**: Managing user creation and queries
2. **Tracker**: Tracking and querying operations

### SharedKernel

Components used across multiple bounded contexts:

- Cross-cutting concerns
- Common infrastructure (datasources, event emitting)
- Shared API components

## Layer Responsibilities

### Domain Layer

- Contains business entities and value objects
- Defines domain events and business rules
- Declares repository interfaces (ports)
- No dependencies on other layers
- Includes mappers for converting between domain and DTO representations

### Application Layer

- Contains use cases (command and query handlers)
- Orchestrates domain objects to perform business operations
- Handles application-level events
- Defines DTOs for input/output
- Depends only on the domain layer

### Infrastructure Layer

- Implements repository interfaces
- Provides external service integrations
- Handles persistence, messaging, etc.
- Implements query services
- Depends on domain and application layers

### Presentation Layer

- Handles HTTP requests and responses
- Maps between DTOs and domain objects
- Dispatches commands and queries
- Defines routes and schemas
- Depends on application layer