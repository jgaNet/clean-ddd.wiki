# Adding New Features

This guide outlines the process for adding new features to the Clean DDD Framework.

## Step-by-Step Guide

### 1. Identify the Bounded Context

Determine which existing context the feature belongs to, or create a new one if needed.

- If the feature is related to user management, add it to `Users`
- If the feature is related to operation tracking, add it to `Operations`
- If the feature is shared across contexts, add it to `SharedKernel`
- If it's a completely new domain, create a new bounded context

Example: For a "Delete User" feature, use the existing `Users` context.

### 2. Define Domain Model

Start by defining or updating the domain model. This includes entities, value objects, and domain events.

Example for "Delete User":
- No new entities needed (User entity already exists)
- Define a domain event to signal user deletion:

```typescript
// src/Contexts/Users/Domain/User/Events/UserDeletedEvent.ts
export class UserDeletedEvent extends Event<{ id: string }> {
  constructor(payload: { id: string }) {
    super(payload);
  }
}
```

### 3. Implement Use Cases

Create the necessary command and query handlers in the Application layer.

Example for "Delete User":

```typescript
// src/Contexts/Users/Application/Commands/DeleteUser/DeleteUserCommandEvent.ts
export class DeleteUserCommandEvent extends Event<{ id: string }> {
  constructor(payload: { id: string }) {
    super(payload);
  }
}

// src/Contexts/Users/Application/Commands/DeleteUser/DeleteUserCommandHandler.ts
export class DeleteUserCommandHandler extends CommandHandler<DeleteUserCommandEvent> {
  #userRepository: IUserRepository;
  #eventBus: EventBus;

  constructor(userRepository: IUserRepository, eventBus: EventBus) {
    super();
    this.#userRepository = userRepository;
    this.#eventBus = eventBus;
  }

  async execute(command: DeleteUserCommandEvent): Promise<Result<void>> {
    const { id } = command.payload;
    
    // Create value object for ID
    const userIdOrError = UserId.create(id);
    if (userIdOrError.isFailure()) {
      return Result.fail(userIdOrError.error);
    }
    
    const userId = userIdOrError.data;
    
    // Check if user exists
    const user = await this.#userRepository.findById(userId);
    if (!user) {
      return Result.fail(new UserNotFoundError(`User with id ${id} not found`));
    }
    
    // Delete user
    await this.#userRepository.delete(userId);
    
    // No need to explicitly publish domain event as it is handled by the entity
    
    return Result.ok();
  }
}

// src/Contexts/Users/Application/Commands/DeleteUser/index.ts
export * from './DeleteUserCommandEvent';
export * from './DeleteUserCommandHandler';
```

### 4. Add Infrastructure Components

Implement any necessary infrastructure components (repositories, services, etc.).

Example for "Delete User":
- Update the user repository interface:

```typescript
// src/Contexts/Users/Domain/User/Ports/IUserRepository.ts
export interface IUserRepository {
  findById(id: UserId): Promise<User | null>;
  findByEmail(email: UserEmail): Promise<User | null>;
  save(user: User): Promise<void>;
  delete(id: UserId): Promise<void>; // Add this method
}

// src/Contexts/Users/Infrastructure/Repositories/InMemoryUserRepository.ts
export class InMemoryUserRepository implements IUserRepository {
  // ... existing methods
  
  async delete(id: UserId): Promise<void> {
    const users = this.dataSource.getCollection<User>('users');
    delete users[id.value];
  }
}
```

### 5. Create API Endpoints

Define routes and implement controller methods for the new feature.

Example for "Delete User":

```typescript
// src/Contexts/Users/Presentation/API/REST/Routes/user.routes.schema.ts
// Add schema for delete user endpoint
export const deleteUserSchema = {
  params: {
    type: 'object',
    required: ['id'],
    properties: {
      id: { type: 'string' },
    },
  },
  response: {
    200: {
      type: 'object',
      properties: {
        success: { type: 'boolean' },
      },
    },
    400: {
      type: 'object',
      properties: {
        success: { type: 'boolean' },
        error: { type: 'string' },
      },
    },
    404: {
      type: 'object',
      properties: {
        success: { type: 'boolean' },
        error: { type: 'string' },
      },
    },
    500: {
      type: 'object',
      properties: {
        success: { type: 'boolean' },
        error: { type: 'string' },
      },
    },
  },
};

// src/Contexts/Users/Presentation/API/REST/Routes/user.routes.ts
// Add a new route
export default function UserRoutes(
  fastify: FastifyInstance,
  _: FastifyPluginOptions,
  done: (err?: Error) => void
): void {
  // ... existing routes
  
  fastify.delete(
    '/:id',
    { schema: deleteUserSchema },
    userController.deleteUser.bind(userController)
  );
  
  done();
}

// src/Contexts/Users/Presentation/API/REST/Controllers/FastifyUserController.ts
// Add a new controller method
async deleteUser(
  request: FastifyRequest<{
    Params: { id: string };
  }>,
  reply: FastifyReply
): Promise<DeleteUserResponse> {
  try {
    const event = new DeleteUserCommandEvent({
      id: request.params.id,
    });

    const result = await this.#application.getCommandHandlerFor(
      DeleteUserCommandEvent
    ).execute(event);

    if (result.isFailure()) {
      return reply.code(400).send({
        success: false,
        error: result.error.message,
      });
    }

    return reply.code(200).send({
      success: true,
    });
  } catch (error) {
    return reply.code(500).send({
      success: false,
      error: (error as Error).message,
    });
  }
}
```

### 6. Register Components in Module

Register the new components in the appropriate module.

Example for "Delete User":

```typescript
// src/Contexts/Users/module.local.ts
export function createUsersModule(): Module {
  return new ModuleBuilder(Symbol('Users'))
    // ... existing registrations
    .addCommand({
      event: DeleteUserCommandEvent,
      handler: new DeleteUserCommandHandler(userRepository, eventBus),
    })
    // Add any event handlers for UserDeletedEvent if needed
    .build();
}
```

## Testing New Features

1. Write unit tests for domain entities and value objects
2. Write unit tests for command and query handlers
3. Write end-to-end tests for API endpoints
4. Test both success and failure scenarios

Example test for "Delete User":

```typescript
// src/Contexts/Users/Application/Commands/DeleteUser/DeleteUserCommandHandler.spec.ts
describe('DeleteUserCommandHandler', () => {
  let handler: DeleteUserCommandHandler;
  let userRepository: MockedUserRepository;
  let eventBus: MockedEventBus;
  
  beforeEach(() => {
    userRepository = new MockedUserRepository();
    eventBus = new MockedEventBus();
    handler = new DeleteUserCommandHandler(userRepository, eventBus);
  });
  
  it('should delete a user when it exists', async () => {
    // Arrange
    const userIdOrError = UserId.create('test-id');
    const userEmailOrError = UserEmail.create('test@example.com');
    expect(userIdOrError.isSuccess()).toBe(true);
    expect(userEmailOrError.isSuccess()).toBe(true);
    
    const userId = userIdOrError.data;
    const userEmail = userEmailOrError.data;
    
    const userOrError = User.create({
      id: userId,
      email: userEmail,
    });
    
    expect(userOrError.isSuccess()).toBe(true);
    const user = userOrError.data;
    
    await userRepository.save(user);
    jest.spyOn(userRepository, 'delete');
    
    // Act
    const command = new DeleteUserCommandEvent({ id: 'test-id' });
    const result = await handler.execute(command);
    
    // Assert
    expect(result.isSuccess()).toBe(true);
    expect(userRepository.delete).toHaveBeenCalledWith(expect.objectContaining({ value: 'test-id' }));
  });
  
  it('should fail when user does not exist', async () => {
    // Arrange
    jest.spyOn(userRepository, 'findById').mockResolvedValue(null);
    
    // Act
    const command = new DeleteUserCommandEvent({ id: 'non-existent-id' });
    const result = await handler.execute(command);
    
    // Assert
    expect(result.isFailure()).toBe(true);
    expect(result.error).toBeInstanceOf(UserNotFoundError);
  });
});
```

## Implementing Cross-Boundary Features

For features that span multiple bounded contexts:

1. Use domain events for communication between bounded contexts
2. Define shared concepts in the `SharedKernel` directory if needed
3. Ensure each context maintains its own domain model integrity
4. Use event handlers in one context to react to events from another context

Example: User creation triggering some operation tracking:

```typescript
// src/Contexts/Users/Application/Events/UserCreatedHandler.ts
export class UserCreatedHandler extends EventHandler<UserCreatedEvent> {
  #operationRepository: IOperationRepository;

  constructor(operationRepository: IOperationRepository) {
    super();
    this.#operationRepository = operationRepository;
  }

  async execute(event: UserCreatedEvent): Promise<void> {
    // Perform cross-boundary operation tracking
    const operation = Operation.fromEvent(event);
    await this.#operationRepository.save(operation);
  }
}
```