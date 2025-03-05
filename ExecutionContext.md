# Execution Context Pattern

The Execution Context pattern provides a way to share contextual information and cross-cutting concerns throughout the execution flow of an application. This implementation enhances our Clean DDD architecture by providing a unified approach to handling transaction management, logging, and other system-wide concerns.

## Core Components

### ExecutionContext Class

The `ExecutionContext` class centralizes access to:

- **Transaction Management**: Controls database transactions through UnitOfWork
- **Logging**: Provides access to logging capabilities
- **Event Publishing**: Accesses event bus for domain event publication
- **Request Tracing**: Maintains trace IDs for distributed tracing
- **User Context**: Carries authenticated user information
- **Metadata**: Allows for additional contextual data

```typescript
// Creating an execution context
const context = new ExecutionContext({
  traceId: requestId,
  userId: authenticatedUserId,
  eventBus: eventBus,
  unitOfWork: unitOfWork,
  logger: logger
});
```

### Integration Points

The Execution Context is integrated at key points in the system:

1. **HTTP Layer**: Every request receives a unique context
2. **Command Handling**: Commands execute with context awareness
3. **Query Handling**: Queries receive context for logging
4. **Operation Tracking**: Operations carry context through the system

## Benefits

### 1. Enhanced Traceability

- Every action in the system carries a trace ID
- Logs across multiple services can be correlated
- Operations can be tracked end-to-end

### 2. Simplified Transaction Management

- Declarative transaction handling with `context.withTransaction()`
- Automatic commit/rollback based on results
- Consistent transaction boundaries

### 3. Consistent Logging

- Contextual information automatically included
- Same logging pattern across all layers
- Structured logging with metadata

### 4. Cross-Context Communication

- Anti-corruption layer between bounded contexts
- Context information propagated across boundaries
- Common execution environment for all contexts

## Implementation Example

### Controller Layer

```typescript
async createUser(req: FastifyRequest, reply: FastifyReply) {
  // Get execution context from request
  const context = req.executionContext;
  
  // Use context for command dispatch
  const operation = context.eventBus.dispatch(
    new CreateUserCommandEvent(req.body),
    context
  );
  
  return { operation, traceId: context.traceId };
}
```

### Command Handler

```typescript
async execute(command: CreateUserCommand, context: ExecutionContext) {
  return context.withTransaction(async () => {
    // Transaction automatically handled
    const user = await this.userRepository.save(user);
    
    // Event publishing with context
    await context.eventBus.publish(new UserCreatedEvent({
      userId: user.id
    }), context);
    
    return Result.ok(user.id);
  });
}
```

### Repository

```typescript
async save(entity: Entity) {
  // Store entity
  await this.dataSource.save(entity);
  
  // Context available for cross-cutting concerns
  if (this.context?.logger) {
    this.context.logger.info(`Entity ${entity.id} saved`);
  }
}
```

## Best Practices

1. **Always propagate context**: Pass the context to all methods that need it
2. **Don't mix concerns**: Keep business logic separate from context handling
3. **Use for cross-cutting concerns**: Don't use for domain logic
4. **Keep immutable**: Create new contexts instead of modifying existing ones
5. **Context is optional**: Methods should work without context when needed