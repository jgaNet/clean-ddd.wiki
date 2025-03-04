# Adding New Features

This guide outlines the process for adding new features to the Clean DDD Framework.

## Step-by-Step Guide

### 1. Identify the Bounded Context

Determine which existing context the feature belongs to, or create a new one if needed.

- If the feature is related to user management, add it to `Users`
- If the feature is related to operation tracking, add it to `Operations`
- If the feature is shared across contexts, add it to `SharedKernel`
- If it's a completely new domain, create a new bounded context

Example: For a "Create User" feature, use the existing `Users` context.

### 2. Define Domain Model

Start by defining or updating the domain model. This includes entities, value objects, and domain events.

Example for User entity:

```typescript
// Domain entity with business logic
export class User extends Entity {
  #email: UserEmail;
  #active: boolean;

  private constructor(id: string, email: UserEmail, active: boolean) {
    super(id);
    this.#email = email;
    this.#active = active;
  }

  static create(email: string): ResultValue<User> {
    const emailResult = UserEmail.create(email);
    if (emailResult.isFailure()) return Result.fail(emailResult.error);
    
    const id = uuidv4();
    return Result.ok(new User(id, emailResult.data, false));
  }

  activate(): ResultValue<void> {
    if (this.#active) return Result.fail(new UserAlreadyActiveError());
    this.#active = true;
    return Result.ok();
  }

  get email(): UserEmail { return this.#email; }
  get isActive(): boolean { return this.#active; }
}
```

### 3. Implement Application Layer

Create the necessary command and query handlers in the Application layer.

Example for "Create User" command:

```typescript
export class CreateUserCommand extends Event<{ email: string }> {
  constructor(payload: { email: string }) {
    super(payload);
  }
}

export class CreateUserCommandHandler extends CommandHandler<CreateUserCommand> {
  constructor(private userRepository: IUserRepository) {
    super();
  }

  async execute(command: CreateUserCommand): Promise<ResultValue<string>> {
    // Create domain entity
    const userResult = User.create(command.payload.email);
    if (userResult.isFailure()) return Result.fail(userResult.error);
    
    const user = userResult.data;
    
    // Save entity
    await this.userRepository.save(user);
    
    // Return ID
    return Result.ok(user.id);
  }
}
```

Example for "Get Users" query:

```typescript
// Query interface - defined in domain layer
export interface IUserQueries {
  getAll(): Promise<UserDTO[]>;
  getById(id: string): Promise<UserDTO | null>;
}

// Query handler - using the query service
export class GetUsersQueryHandler extends QueryHandler<void, UserDTO[]> {
  constructor(private userQueries: IUserQueries) {
    super();
  }
  
  async execute(): Promise<UserDTO[]> {
    return this.userQueries.getAll();
  }
}
```

### 4. Add Infrastructure Components

Implement any necessary infrastructure components (repositories for write, query services for read).

Example repository interface:

```typescript
// Domain layer - repository interface for writes
export interface IUserRepository {
  findById(id: string): Promise<User | null>;
  save(user: User): Promise<void>;
  delete(id: string): Promise<void>;
}

// Infrastructure layer - repository implementation
export class InMemoryUserRepository implements IUserRepository {
  #users: Map<string, User> = new Map();
  
  async findById(id: string): Promise<User | null> {
    return this.#users.get(id) || null;
  }
  
  async save(user: User): Promise<void> {
    this.#users.set(user.id, user);
  }
  
  async delete(id: string): Promise<void> {
    this.#users.delete(id);
  }
}

// Infrastructure layer - query service implementation
export class InMemoryUserQueries implements IUserQueries {
  constructor(private dataSource: DataSource) {}
  
  async getAll(): Promise<UserDTO[]> {
    const users = this.dataSource.getCollection<User>('users');
    return Object.values(users).map(user => ({
      id: user.id,
      email: user.email.value,
      isActive: user.isActive
    }));
  }
  
  async getById(id: string): Promise<UserDTO | null> {
    const users = this.dataSource.getCollection<User>('users');
    const user = users[id];
    if (!user) return null;
    
    return {
      id: user.id,
      email: user.email.value,
      isActive: user.isActive
    };
  }
}
```

### 5. Create API Endpoints

Define routes and implement controller methods for the new feature.

Example for "Create User":

```typescript
// Controller method
async createUser(
  request: FastifyRequest<{
    Body: { email: string };
  }>,
  reply: FastifyReply
): Promise<void> {
  try {
    const command = new CreateUserCommand({
      email: request.body.email
    });

    const result = await this.application.getCommandHandlerFor(
      CreateUserCommand
    ).execute(command);

    if (result.isFailure()) {
      return reply.code(400).send({
        success: false,
        error: result.error.message,
      });
    }

    return reply.code(201).send({
      success: true,
      id: result.data,
    });
  } catch (error) {
    return reply.code(500).send({
      success: false,
      error: (error as Error).message,
    });
  }
}

// Route definition
export default function UserRoutes(
  fastify: FastifyInstance,
  _: FastifyPluginOptions,
  done: (err?: Error) => void
): void {
  fastify.post(
    '/',
    { schema: createUserSchema },
    userController.createUser.bind(userController)
  );
  
  // ... other routes
  
  done();
}
```

### 6. Register Components in Module

Register the new components in the appropriate module.

Example module registration:

```typescript
// Building and registering modules
const usersModule = new ModuleBuilder(Symbol('Users'))
  .setCommand({
    event: CreateUserCommand,
    handlers: [new CreateUserCommandHandler(userRepository)]
  })
  .setQuery(new GetUsersQueryHandler(userQueries))
  .setDomainEvent({
    event: UserCreatedEvent,
    handlers: [new UserCreatedHandler()]
  })
  .build();
```

## Testing New Features

1. Write unit tests for domain entities and value objects
2. Write unit tests for command and query handlers
3. Write end-to-end tests for API endpoints
4. Test both success and failure scenarios

Example test for "Create User":

```typescript
describe('CreateUserCommandHandler', () => {
  let handler: CreateUserCommandHandler;
  let userRepository: MockUserRepository;
  
  beforeEach(() => {
    userRepository = new MockUserRepository();
    handler = new CreateUserCommandHandler(userRepository);
  });
  
  it('should create a user when email is valid', async () => {
    // Arrange
    const email = "test@example.com";
    jest.spyOn(userRepository, 'save');
    
    // Act
    const command = new CreateUserCommand({ email });
    const result = await handler.execute(command);
    
    // Assert
    expect(result.isSuccess()).toBe(true);
    expect(userRepository.save).toHaveBeenCalled();
    expect(typeof result.data).toBe('string'); // ID was returned
  });
  
  it('should fail when email is invalid', async () => {
    // Act
    const command = new CreateUserCommand({ email: 'invalid-email' });
    const result = await handler.execute(command);
    
    // Assert
    expect(result.isFailure()).toBe(true);
    expect(result.error).toBeInstanceOf(InvalidEmailError);
  });
});
```

## Implementing Cross-Boundary Features

For features that span multiple bounded contexts:

1. Use domain events for communication between bounded contexts
2. Define shared concepts in the `SharedKernel` directory if needed
3. Ensure each context maintains its own domain model integrity
4. Use saga pattern for complex workflows across boundaries

Example: Saga to manage user registration flow:

```typescript
// src/Contexts/Users/Application/Sagas/UserRegistrationSaga.ts
export class UserRegistrationSaga {
  constructor(
    private commandBus: CommandBus,
    private eventBus: EventBus
  ) {
    // Subscribe to relevant events
    this.eventBus.subscribe(UserCreatedEvent, this.onUserCreated.bind(this));
    this.eventBus.subscribe(UserVerifiedEvent, this.onUserVerified.bind(this));
  }

  private async onUserCreated(event: UserCreatedEvent): Promise<void> {
    // When user is created, initiate verification process
    await this.commandBus.dispatch(
      new SendVerificationEmailCommand({
        userId: event.payload.id,
        email: event.payload.email
      })
    );
  }

  private async onUserVerified(event: UserVerifiedEvent): Promise<void> {
    // When user is verified, update user status
    await this.commandBus.dispatch(
      new ActivateUserCommand({
        userId: event.payload.id
      })
    );
  }
}
```