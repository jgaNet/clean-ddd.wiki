# Request Flow

This document describes how requests flow through the Clean DDD Framework, from the client to the domain layer and back.

## Command Flow

Commands are used to modify state in the system. Here's how a command flows through the system:

```
Client → Controller → CommandEvent → EventBus → CommandHandler → Domain Logic → Repository
                                        ↓                           ↓
                                    Operation                  Domain Event → EventHandler
```

### Step-by-Step Flow

1. **Client Request**:
   - Client sends an HTTP request to a specific endpoint
   - Request contains data needed for the operation

2. **Controller Processing**:
   - Controller receives the request
   - Validates input data and formats
   - Creates a command event with the validated data

3. **Command Dispatch**:
   - Controller dispatches the command event to the event bus
   - Event bus creates an operation to track the command
   - Event bus finds the appropriate command handler

4. **Command Handling**:
   - Command handler executes the business logic
   - Creates or modifies domain entities using factories or direct interaction
   - Interacts with domain entities through repositories
   - Returns a Result object (success or failure)

5. **Domain Events**:
   - Domain entities may emit domain events
   - Domain events reflect state changes in the system
   - Command handler may publish these events to the event bus
   - Event bus dispatches these events to relevant handlers

6. **Response**:
   - Operation is updated with the result
   - Controller returns appropriate HTTP response
   - Response typically includes operation status and ID

### Example Command Flow

```typescript
// 1. Client sends HTTP POST to /users
// Request body: { "email": "user@example.com" }

// 2. Controller processes request
async createUser(
  request: FastifyRequest<{
    Body: CreateUserRequest;
  }>,
  reply: FastifyReply
): Promise<CreateUserResponse> {
  try {
    // 3. Command dispatch
    const event = new CreateUserCommandEvent({
      email: request.body.email,
    });

    const result = await this.#application.getCommandHandlerFor(
      CreateUserCommandEvent
    ).execute(event);

    if (result.isFailure()) {
      return reply.code(400).send({
        success: false,
        error: result.error.message,
      });
    }

    // 6. Response
    return reply.code(201).send({
      success: true,
      userId: result.data,
    });
  } catch (error) {
    return reply.code(500).send({
      success: false,
      error: (error as Error).message,
    });
  }
}

// 4. Command handling (in CreateUserCommandHandler)
async execute(command: CreateUserCommandEvent): Promise<Result<string>> {
  const userOrError = UserFactory.create({
    email: command.payload.email,
  });

  if (userOrError.isFailure()) {
    return Result.fail(userOrError.error);
  }

  const user = userOrError.data;

  // Check if user already exists
  const existingUser = await this.#userRepository.findByEmail(user.email.value);
  if (existingUser) {
    return Result.fail(
      new UserAlreadyExistsError(`User with email ${user.email.value} already exists`)
    );
  }
  
  // Save user
  await this.#userRepository.save(user);
  
  // 5. Domain event published by user entity is handled by event handlers
  
  return Result.ok(user.id.value);
}
```

## Query Flow

Queries are used to retrieve data from the system. Here's how a query flows:

```
Client → Controller → QueryHandler → Query Service → Data Source → DTOs → Client
```

### Step-by-Step Flow

1. **Client Request**:
   - Client sends an HTTP request to a specific endpoint
   - Request may contain parameters for filtering/pagination

2. **Controller Processing**:
   - Controller receives the request
   - Validates input parameters
   - Gets the appropriate query handler from the application

3. **Query Handling**:
   - Query handler executes with the provided parameters
   - Uses query service to retrieve data
   - Query service retrieves data from data source
   - May apply filtering, pagination, or sorting

4. **Response Formatting**:
   - Data is returned as DTOs
   - Controller returns formatted response
   - Response includes the requested data

### Example Query Flow

```typescript
// 1. Client sends HTTP GET to /users

// 2. Controller processes request
async getUsers(
  request: FastifyRequest<{
    Querystring: GetUsersRequest;
  }>,
  reply: FastifyReply
): Promise<GetUsersResponse> {
  try {
    // 3. Query handling
    const users = await this.#application.getQueryHandlerFor<
      void,
      UserDTO[]
    >('GetUsers').execute();

    // 4. Response formatting
    return reply.code(200).send({
      success: true,
      users,
    });
  } catch (error) {
    return reply.code(500).send({
      success: false,
      error: (error as Error).message,
    });
  }
}

// Query handler implementation
async execute(): Promise<UserDTO[]> {
  return this.#userQueries.getUsers();
}

// Query service implementation
async getUsers(): Promise<UserDTO[]> {
  const users = await this.#dataSource.getUsers();
  return users.map(user => UserMapper.toDTO(user));
}
```