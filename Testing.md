# Testing

The Clean DDD Framework follows a comprehensive testing strategy to ensure code quality and correctness.

## Testing Strategy

The framework employs a multi-layered testing approach:

1. **Unit Tests**: Test individual components in isolation
2. **Integration Tests**: Test interactions between components
3. **End-to-End Tests**: Test complete request flows

## Testing Tools

- **Jest**: Primary testing framework
- **Supertest**: HTTP assertion library for E2E tests
- **Mock Implementations**: Custom mock implementations for testing

## Running Tests

```bash
# Run all tests
yarn test

# Run tests in watch mode
yarn test:watch

# Run a specific test
yarn test -- -t "test name"
```

## Unit Testing

Unit tests focus on testing individual components in isolation.

### Testing Domain Models

Domain entities and value objects should be thoroughly tested, as they contain the core business rules:

```typescript
// src/Contexts/Users/Domain/User/UserEmail.spec.ts
describe('UserEmail', () => {
  it('should create a valid email', () => {
    const emailOrError = UserEmail.create('test@example.com');
    
    expect(emailOrError.isSuccess()).toBe(true);
    expect(emailOrError.data.value).toBe('test@example.com');
  });
  
  it('should fail for invalid email format', () => {
    const emailOrError = UserEmail.create('invalid-email');
    
    expect(emailOrError.isFailure()).toBe(true);
    expect(emailOrError.error).toBeInstanceOf(Error);
  });
});
```

### Testing Command Handlers

```typescript
// src/Contexts/Users/Application/Commands/CreateUser/CreateUserCommandHandler.spec.ts
describe('CreateUserCommandHandler', () => {
  let handler: CreateUserCommandHandler;
  let userRepository: MockedUserRepository;
  let eventBus: MockedEventBus;
  
  beforeEach(() => {
    userRepository = new MockedUserRepository();
    eventBus = new MockedEventBus();
    handler = new CreateUserCommandHandler(userRepository, eventBus);
  });
  
  it('should create a user successfully', async () => {
    // Arrange
    const command = new CreateUserCommandEvent({
      email: 'test@example.com',
    });
    
    // Mock repository to simulate no existing user
    jest.spyOn(userRepository, 'findByEmail').mockResolvedValue(null);
    jest.spyOn(userRepository, 'save');
    
    // Act
    const result = await handler.execute(command);
    
    // Assert
    expect(result.isSuccess()).toBe(true);
    expect(userRepository.save).toHaveBeenCalled();
    expect(result.data).toBeDefined();
  });
  
  it('should fail when user with same email already exists', async () => {
    // Arrange
    const command = new CreateUserCommandEvent({
      email: 'existing@example.com',
    });
    
    // Mock repository to simulate existing user
    const userEmailOrError = UserEmail.create('existing@example.com');
    expect(userEmailOrError.isSuccess()).toBe(true);
    
    const existingUser = User.create({
      email: userEmailOrError.data,
    });
    expect(existingUser.isSuccess()).toBe(true);
    
    jest.spyOn(userRepository, 'findByEmail').mockResolvedValue(existingUser.data);
    
    // Act
    const result = await handler.execute(command);
    
    // Assert
    expect(result.isFailure()).toBe(true);
    expect(result.error).toBeInstanceOf(UserAlreadyExistsError);
  });
});
```

### Testing Query Handlers

```typescript
// src/Contexts/Users/Application/Queries/GetUsers/GetUsersQueryHandler.spec.ts
describe('GetUsersQueryHandler', () => {
  let handler: GetUsersQueryHandler;
  let userQueries: MockedUserQueries;
  
  beforeEach(() => {
    userQueries = new MockedUserQueries();
    handler = new GetUsersQueryHandler(userQueries);
  });
  
  it('should return users from queries service', async () => {
    // Arrange
    const mockUsers = [
      { id: 'user-1', email: 'user1@example.com' },
      { id: 'user-2', email: 'user2@example.com' },
    ];
    
    jest.spyOn(userQueries, 'getUsers').mockResolvedValue(mockUsers);
    
    // Act
    const result = await handler.execute();
    
    // Assert
    expect(result).toEqual(mockUsers);
    expect(userQueries.getUsers).toHaveBeenCalled();
  });
});
```

## End-to-End Testing

E2E tests verify that the entire system works together correctly, from HTTP request to response.

```typescript
// src/Contexts/Users/Presentation/API/REST/Routes/user.routes.e2e.spec.ts
describe('User Routes (E2E)', () => {
  let app: FastifyInstance;
  
  beforeAll(async () => {
    app = await buildTestApp();
  });
  
  afterAll(async () => {
    await app.close();
  });
  
  describe('POST /users', () => {
    it('should create a user successfully', async () => {
      const response = await request(app.server)
        .post('/users')
        .send({
          email: 'e2e-test@example.com',
        });
      
      expect(response.statusCode).toBe(201);
      expect(response.body).toHaveProperty('success', true);
      expect(response.body).toHaveProperty('userId');
      
      // Verify user was created
      const getUsersResponse = await request(app.server)
        .get('/users');
      
      expect(getUsersResponse.statusCode).toBe(200);
      expect(getUsersResponse.body).toHaveProperty('success', true);
      expect(getUsersResponse.body.users).toContainEqual(
        expect.objectContaining({
          email: 'e2e-test@example.com',
        })
      );
    });
    
    it('should return 400 when email is invalid', async () => {
      const response = await request(app.server)
        .post('/users')
        .send({
          email: 'invalid-email',
        });
      
      expect(response.statusCode).toBe(400);
      expect(response.body).toHaveProperty('success', false);
      expect(response.body).toHaveProperty('error');
    });
  });
});
```

## Best Practices

1. **Test behavior, not implementation**: Focus on what the code does, not how it does it
2. **Test edge cases**: Cover error cases, boundary conditions, and invalid inputs
3. **Use mocks strategically**: Use mock implementations when testing in isolation
4. **Isolation**: Ensure each test is independent and doesn't rely on previous tests
5. **Clean setup/teardown**: Reset state between tests to avoid interference

## Testing Patterns in Clean Architecture

1. **Entity/Value Object Testing**: Test domain model components thoroughly
   - Test validations, business rules, and behavior
   - Ensure all invariants are maintained

2. **Repository Testing**: Test repository implementations
   - Test CRUD operations with in-memory implementations
   - Verify correct data mapping between domain and persistence

3. **Handler Testing**: Test command and query handlers
   - Mock repositories and services to focus on handler logic
   - Test success paths and all possible failure paths

4. **Controller Testing**: Test controllers
   - Verify correct routing of requests to command/query handlers
   - Test error handling and response formatting

5. **E2E Testing**: Test entire flow with real HTTP requests
   - Verify system integration
   - Test critical user flows

## Testing Mocks

The project provides mock implementations for testing:

```typescript
// src/Contexts/Users/Infrastructure/Repositories/MockedUserRepository.ts
export class MockedUserRepository implements IUserRepository {
  async findById(id: UserId): Promise<User | null> {
    return null;
  }
  
  async findByEmail(email: UserEmail): Promise<User | null> {
    return null;
  }
  
  async save(user: User): Promise<void> {
    // Mock implementation
  }
  
  async delete(id: UserId): Promise<void> {
    // Mock implementation
  }
}
```

## Using Module Mocks

The project provides module mocks for testing complete features:

```typescript
// src/Contexts/Users/module.mock.ts
export function createMockedUsersModule(): Module {
  const userRepository = new MockedUserRepository();
  const userQueries = new MockedUserQueries();
  const eventBus = new InMemoryEventEmitter();
  
  return new ModuleBuilder(Symbol('MockedUsers'))
    .addCommand({
      event: CreateUserCommandEvent,
      handler: new CreateUserCommandHandler(userRepository, eventBus),
    })
    .addQuery({
      name: 'GetUsers',
      handler: new GetUsersQueryHandler(userQueries),
    })
    .build();
}
```