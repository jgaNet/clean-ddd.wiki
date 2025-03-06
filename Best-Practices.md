# Best Practices

This guide outlines best practices for working with the Clean DDD Framework.

## Architecture

- **Respect layer boundaries**: Lower layers should not depend on higher layers
  - Domain → Application → Infrastructure → Presentation
- **Keep bounded contexts separate**: Minimize dependencies between contexts
- **Follow dependency inversion**: Depend on abstractions, not implementations
- **Use domain events for cross-context communication**: Maintain loose coupling
- **Use module builders**: Leverage the ModuleBuilder pattern for wiring components

## Domain Layer

- **Rich domain models**: Encapsulate business logic in domain entities and value objects
- **Immutable value objects**: Make value objects immutable to prevent unexpected state changes
- **Entity identity**: Use value objects for entity identifiers (e.g., UserId)
- **Factory methods**: Use static factory methods for object creation with validation
- **Result pattern**: Return Result objects for operations that might fail
- **Private properties**: Use private fields with getters to enforce encapsulation
- **Validation at creation**: Ensure entities and value objects are always in a valid state
- **Domain events**: Use domain events to communicate significant state changes
- **Ubiquitous language**: Use consistent terminology across code, documentation, and communication

## Application Layer

- **Single responsibility**: Each command or query handler should do one thing well
- **Use case focused**: Handlers should represent complete use cases
- **Thin orchestration layer**: Application layer should coordinate domain objects, not contain business logic
- **Return Results**: Use the Result pattern for predictable error handling
- **Explicit dependencies**: Declare all dependencies in constructors with private fields
- **DTOs**: Define clear data transfer objects for input/output
- **Separation of commands and queries**: Keep command and query handlers separate

## Infrastructure Layer

- **Implementation details**: Keep infrastructure concerns isolated from domain logic
- **Repository pattern**: Use repositories to abstract data access
- **Query services**: Implement query services for read operations
- **Adapter pattern**: Use adapters to integrate with external systems
- **In-memory implementations**: Provide in-memory implementations for development and testing

## Presentation Layer

- **Input validation**: Validate request data before processing
- **Schema definitions**: Define request/response schemas for automatic validation
- **DTO mapping**: Map between DTOs and domain objects
- **Error handling**: Provide meaningful error responses
- **HTTP status codes**: Use appropriate HTTP status codes
- **Consistent response format**: Use consistent response structure

## Coding Style

- **Naming conventions**:
  - PascalCase for classes, interfaces, types, enums
  - camelCase for variables, methods, properties
  - Prefix interface names with "I" (e.g., IUserRepository)
  - Suffix command handlers with "CommandHandler" 
  - Suffix query handlers with "QueryHandler"
  - Suffix events with "Event" (e.g., UserCreatedEvent)
  - Suffix repositories with "Repository" (e.g., UserRepository)
  - Suffix queries with "Queries" (e.g., UserQueries)
  - Suffix controllers with "Controller" (e.g., UserController)

- **File organization**:
  - One class per file
  - Use index.ts files to export public API
  - Group related files in directories by feature
  - Follow the project structure conventions

- **Code quality**:
  - Use strict TypeScript typing
  - Avoid any and unknown types
  - Keep functions small and focused
  - Use meaningful variable and function names
  - Use private class fields with # prefix
  - Use readonly where appropriate

## Error Handling

- **Use Result pattern**: Use Result objects to represent success or failure
- **Domain-specific errors**: Create domain-specific error classes (e.g., UserAlreadyExistsError)
- **Informative error messages**: Provide context in error messages
- **Early validation**: Validate inputs as early as possible
- **Error propagation**: Propagate errors up the call stack using Result objects

## Module Definition

- **Use ModuleBuilder**: Use the ModuleBuilder pattern to define modules
- **Register handlers**: Register command handlers, query handlers, and event handlers
- **Dependency resolution**: Provide all dependencies when building the module
- **Context isolation**: Keep modules independent of each other

Example:

```typescript
export function createUsersModule(): Module {
  // Create dependencies
  const dataSource = new InMemoryDataSource();
  const userRepository = new InMemoryUserRepository(dataSource);
  const userQueries = new InMemoryUserQueries(dataSource);
  const eventBus = new InMemoryEventEmitter();

  // Build module
  return new ModuleBuilder(Symbol('Users'))
    .addCommand({
      event: CreateUserCommandEvent,
      handler: new CreateUserCommandHandler(userRepository, eventBus),
    })
    .addQuery({
      name: 'GetUsers',
      handler: new GetUsersQueryHandler(userQueries),
    })
    .addEvent({
      event: UserCreatedEvent,
      handler: new UserCreatedHandler(trackedOperationRepository),
    })
    .build();
}
```

## Testing

- **Test domain rules**: Write thorough tests for domain entities and value objects
- **Test command handlers**: Test command handlers with mocked repositories
- **Test query handlers**: Test query handlers with mocked query services
- **API testing**: Write end-to-end tests for API endpoints
- **Independent tests**: Each test should be independent of others
- **Mocked modules**: Use mocked modules for testing complete features

## Performance

- **Optimize read models**: Design read models for specific query requirements
- **Pagination**: Implement pagination for list operations
- **Asynchronous operations**: Use async/await for all asynchronous operations
- **Efficient data structures**: Choose appropriate data structures for the task

## Security

- **Input validation**: Validate all input data using schemas
- **Sanitize outputs**: Ensure outputs don't contain sensitive information
- **Defensive coding**: Guard against invalid inputs and edge cases
- **Environment variables**: Use environment variables for configuration

## Maintainability

- **Documentation**: Document architecture, decisions, and usage
- **Consistent patterns**: Use consistent patterns throughout the codebase
- **Code reviews**: Review code changes for quality and adherence to standards
- **Refactoring**: Regularly refactor to maintain code quality