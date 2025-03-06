# Core Components

The Clean DDD Framework is built around several core components that provide the foundation for the application architecture. These core components are defined in the `@Primitives` directory.

## Domain Building Blocks

### Entity

Base class for domain entities with identity:

```typescript
// Definition in @Primitives/Entity.ts
export abstract class Entity<T = string> {
  #id: T;

  constructor(id: T) {
    this.#id = id;
  }

  get id(): T {
    return this.#id;
  }

  equals(entity?: Entity<T>): boolean {
    if (entity === null || entity === undefined) {
      return false;
    }

    if (this === entity) {
      return true;
    }

    return this.#id === entity.id;
  }
}
```

**Example Usage**:

```typescript
// In a domain entity implementation
import { Entity } from '@Primitives/Entity';
import { Result, IResult } from '@Primitives/Result';

export class User extends Entity {
  #profile: UserProfile;

  private constructor(id: string, profile: UserProfile) {
    super(id);
    this.#profile = profile;
  }

  static create(email: string, name: string): IResult<User> {
    const id = generateId();
    const profile = new UserProfile({ name, email });
    
    return Result.ok(new User(id, profile));
  }
  
  // Entity methods that encapsulate business logic
}
```

### ValueObject

Base class for immutable value objects:

```typescript
// Definition in @Primitives/ValueObject.ts
export abstract class ValueObject<T extends Record<string, unknown>> {
  protected readonly props: T;

  constructor(props: T) {
    this.props = Object.freeze(props);
  }

  public equals(valueObject?: ValueObject<T>): boolean {
    if (valueObject === null || valueObject === undefined) {
      return false;
    }

    if (this === valueObject) {
      return true;
    }

    return JSON.stringify(this.props) === JSON.stringify(valueObject.props);
  }
}
```

**Example Usage**:

```typescript
// In a domain value object implementation
import { ValueObject } from '@Primitives/ValueObject';
import { Result, IResult } from '@Primitives/Result';

export class UserEmail extends ValueObject<{ email: string }> {
  private constructor(props: { email: string }) {
    super(props);
  }

  get value(): string {
    return this.props.email;
  }

  static create(email: string): IResult<UserEmail> {
    if (!email || !email.includes('@')) {
      return Result.fail(new InvalidEmailError());
    }
    
    return Result.ok(new UserEmail({ email }));
  }
}
```

## Event System

### Event

Base class for all events in the system:

```typescript
// Definition in @Primitives/Event.ts
export abstract class Event<T = unknown> {
  constructor(public readonly payload: T) {}
}
```

**Example Usage**:

```typescript
// In a domain event implementation
import { Event } from '@Primitives/Event';

export class UserCreatedEvent extends Event<{ userId: string; email: string }> {
  static readonly TYPE = 'user.created';
}
```

### EventHandler

Abstract base class for handling events:

```typescript
// Definition in @Primitives/EventHandler.ts
export abstract class EventHandler<E extends Event> {
  abstract execute(event: E): Promise<void>;
}
```

**Example Usage**:

```typescript
// In an event handler implementation
import { EventHandler } from '@Primitives/EventHandler';
import { UserCreatedEvent } from '@Contexts/Users/Domain/User/Events/UserCreatedEvent';

export class UserCreatedHandler extends EventHandler<UserCreatedEvent> {
  constructor(private notificationService: INotificationService) {
    super();
  }

  async execute(event: UserCreatedEvent): Promise<void> {
    const { userId, email } = event.payload;
    await this.notificationService.sendWelcomeEmail(email);
    // Additional handling logic
  }
}
```

### EventBus

Interface for event publishing and subscription:

```typescript
// Definition in @Primitives/EventBus.ts
export interface EventBus {
  publish(event: Event): Promise<void>;
  subscribe<E extends Event>(
    eventClass: new (...args: any[]) => E,
    handler: EventHandler<E>
  ): void;
}
```

**Example Usage**:

```typescript
// In a command handler or service
import { EventBus } from '@Primitives/EventBus';
import { UserCreatedEvent } from '@Contexts/Users/Domain/User/Events/UserCreatedEvent';

export class CreateUserCommandHandler extends CommandHandler<CreateUserCommand> {
  // ...
  
  async execute(command: CreateUserCommand, eventBus: EventBus): Promise<IResult<string>> {
    // Create and save user
    const user = await this.userRepository.save(userEntity);
    
    // Publish event
    await eventBus.publish(new UserCreatedEvent({
      userId: user.id, 
      email: user.email.value
    }));
    
    return Result.ok(user.id);
  }
}
```

### EventEmitter

Interface for event emission and listening:

```typescript
// Definition in @Primitives/EventEmitter.ts
export interface EventEmitter {
  emit(eventName: string, payload: unknown): Promise<void>;
  on(eventName: string, callback: (payload: unknown) => Promise<void>): void;
}
```

**Example Usage**:

```typescript
// In an infrastructure implementation
import { EventEmitter } from '@Primitives/EventEmitter';

export class InMemoryEventEmitter implements EventEmitter {
  #events: Map<string, ((payload: unknown) => Promise<void>)[]> = new Map();

  async emit(eventName: string, payload: unknown): Promise<void> {
    const callbacks = this.#events.get(eventName) || [];
    await Promise.all(callbacks.map(callback => callback(payload)));
  }

  on(eventName: string, callback: (payload: unknown) => Promise<void>): void {
    const callbacks = this.#events.get(eventName) || [];
    callbacks.push(callback);
    this.#events.set(eventName, callbacks);
  }
}
```

## Command System

### CommandHandler

Processes commands and produces results:

```typescript
// Definition in @Primitives/CommandHandler.ts
export abstract class CommandHandler<C extends Event> {
  abstract execute(command: C): Promise<Result<unknown>>;
}
```

**Example Usage**:

```typescript
// In a command handler implementation
import { CommandHandler } from '@Primitives/CommandHandler';
import { Result, IResult } from '@Primitives/Result';
import { EventBus } from '@Primitives/EventBus';
import { CreateUserCommandEvent } from '@Contexts/Users/Application/Commands/CreateUser/CreateUserCommandEvent';

export class CreateUserCommandHandler extends CommandHandler<CreateUserCommandEvent> {
  constructor(
    private userRepository: IUserRepository
  ) {
    super();
  }
  
  async execute({ payload }: CreateUserCommandEvent, eventBus: EventBus): Promise<IResult<string>> {
    const { email, name } = payload;
    
    // Create domain entity
    const userResult = User.create(email, name);
    if (userResult.isFailure()) {
      return Result.fail(userResult.error);
    }
    
    const user = userResult.data;
    
    // Save entity
    await this.userRepository.save(user);
    
    // Publish domain event
    await eventBus.publish(new UserCreatedEvent({
      userId: user.id,
      email: user.email.value
    }));
    
    return Result.ok(user.id);
  }
}
```

## Query System

### QueryHandler

Retrieves data without side effects:

```typescript
// Definition in @Primitives/QueryHandler.ts
export abstract class QueryHandler<P, R> {
  abstract execute(params: P): Promise<R>;
}
```

**Example Usage**:

```typescript
// In a query handler implementation
import { QueryHandler } from '@Primitives/QueryHandler';
import { Result } from '@Primitives/Result';

interface GetUsersQueryParams {
  limit?: number;
  offset?: number;
}

interface GetUsersQueryResult {
  users: Array<{
    id: string;
    email: string;
    name: string;
  }>;
  total: number;
}

export class GetUsersQueryHandler extends QueryHandler<GetUsersQueryParams, GetUsersQueryResult> {
  constructor(private userQueries: IUserQueries) {
    super();
  }
  
  async execute(params: GetUsersQueryParams): Promise<GetUsersQueryResult> {
    const { limit = 10, offset = 0 } = params;
    const users = await this.userQueries.findAll({ limit, offset });
    const total = await this.userQueries.count();
    
    return {
      users: users.map(user => ({
        id: user.id,
        email: user.email,
        name: user.name
      })),
      total
    };
  }
}
```

### QueriesService

Base interface for query services:

```typescript
// Definition in @Primitives/QueriesService.ts
export interface QueriesService {
  // QueriesService is a marker interface
  // Actual query methods are defined in specific interfaces
}
```

**Example Usage**:

```typescript
// In a domain query service interface
import { QueriesService } from '@Primitives/QueriesService';

export interface IUserQueries extends QueriesService {
  findAll(options?: { limit?: number; offset?: number }): Promise<UserDTO[]>;
  findById(id: string): Promise<UserDTO | null>;
  count(): Promise<number>;
}

// In an infrastructure implementation
import { IUserQueries } from '@Contexts/Users/Domain/User/Ports/IUserQueries';

export class InMemoryUserQueries implements IUserQueries {
  #users: Map<string, UserDTO> = new Map();
  
  async findAll(options?: { limit?: number; offset?: number }): Promise<UserDTO[]> {
    const { limit = 10, offset = 0 } = options || {};
    return Array.from(this.#users.values())
      .slice(offset, offset + limit);
  }
  
  async findById(id: string): Promise<UserDTO | null> {
    return this.#users.get(id) || null;
  }
  
  async count(): Promise<number> {
    return this.#users.size;
  }
}
```

## Result Pattern

### Result

Represents the outcome of an operation:

```typescript
// Definition in @Primitives/Result.ts
export interface IResult<T> {
  isSuccess(): this is { data: T };
  isFailure(): this is { error: Error };
  readonly data: T;
  readonly error: Error;
}

export class Result<T> implements IResult<T> {
  private readonly _value?: T;
  private readonly _error?: Error;

  private constructor(readonly isOk: boolean, valueOrError?: T | Error) {
    if (isOk && valueOrError !== undefined) {
      this._value = valueOrError as T;
    } else if (!isOk && valueOrError !== undefined) {
      this._error = valueOrError as Error;
    }
  }

  static ok<U = void>(value?: U): Result<U> {
    return new Result<U>(true, value);
  }

  static fail<U>(error: Error): Result<U> {
    return new Result<U>(false, error);
  }

  isSuccess(): this is { isOk: true; data: T } {
    return this.isOk;
  }

  isFailure(): this is { isOk: false; error: Error } {
    return !this.isOk;
  }

  get data(): T {
    if (!this.isOk) {
      throw new Error('Cannot get data from failure result');
    }
    return this._value as T;
  }

  get error(): Error {
    if (this.isOk) {
      throw new Error('Cannot get error from success result');
    }
    return this._error as Error;
  }
}
```

**Example Usage**:

```typescript
// In a domain entity or service
import { Result, IResult } from '@Primitives/Result';

export class UserEmail {
  private constructor(private readonly email: string) {}

  static create(email: string): IResult<UserEmail> {
    if (!email || !email.includes('@')) {
      return Result.fail(new InvalidEmailError('Invalid email format'));
    }

    return Result.ok(new UserEmail(email));
  }

  get value(): string {
    return this.email;
  }
}

// Example usage in application layer
const emailResult = UserEmail.create(emailInput);

if (emailResult.isFailure()) {
  return Result.fail(emailResult.error);
}

const email = emailResult.data;
// Continue with valid email
```

## Module System

### Module

Represents a bounded context with its handlers and services:

```typescript
// Definition in @Primitives/Module.ts
export interface Module<ModuleType = unknown> {
  name: Symbol;
  commandHandlers: Map<new (...args: any[]) => Event, CommandHandler<Event>>;
  queryHandlers: Map<string, QueryHandler<unknown, unknown>>;
  eventHandlers: Map<new (...args: any[]) => Event, EventHandler<Event>[]>;
  exceptionHandlers: Map<
    new (...args: any[]) => Exception,
    ExceptionHandler<Exception>
  >;
}
```

**Example Usage**:

```typescript
// In a context module definition
import { ModuleBuilder } from '@Primitives';
import { CreateUserCommandEvent } from '@Contexts/Users/Application/Commands/CreateUser/CreateUserCommandEvent';
import { CreateUserCommandHandler } from '@Contexts/Users/Application/Commands/CreateUser/CreateUserCommandHandler';
import { GetUsersQueryHandler } from '@Contexts/Users/Application/Queries/GetUsers/GetUsersQueryHandler';
import { UserCreatedEvent } from '@Contexts/Users/Domain/User/Events/UserCreatedEvent';
import { UserCreatedHandler } from '@Contexts/Users/Application/Events/UserCreatedHandler';
import { InMemoryUserRepository } from '@Contexts/Users/Infrastructure/Repositories/InMemoryUserRepository';
import { InMemoryUserQueries } from '@Contexts/Users/Infrastructure/Queries/InMemoryUserQueries';

// Create infrastructure dependencies
const userRepository = new InMemoryUserRepository();
const userQueries = new InMemoryUserQueries();

// Build and register module
export const usersModule = new ModuleBuilder(Symbol('Users'))
  .setCommand({
    event: CreateUserCommandEvent,
    handler: new CreateUserCommandHandler({ 
      userRepository, 
      userQueries 
    })
  })
  .setQuery({
    name: 'getUsers',
    handler: new GetUsersQueryHandler(userQueries)
  })
  .setDomainEvent({
    event: UserCreatedEvent,
    handlers: [new UserCreatedHandler()]
  })
  .build();
```

### Application

Main application container that orchestrates modules:

```typescript
// Definition in @Primitives/Application.ts
export abstract class Application {
  #modules: Map<symbol, GenericModule> = new Map();
  #eventBus: EventBus | undefined;

  abstract start(): Promise<void>;

  async run(): Promise<void> {
    this.startModules();
    await this.start();
  }

  setEventBus(eventBus: EventBus) {
    this.#eventBus = eventBus;
    return this;
  }

  registerModule(module: GenericModule) {
    if (!this.#eventBus) {
      throw new Error('You have to call setEventBus before registering modules');
    }

    module.setEventBus(this.#eventBus);
    this.#modules.set(module.getName(), module);

    return this;
  }

  startModules() {
    this.#modules.forEach(module => module.start());
  }

  getModule<T extends GenericModule>(name: symbol): T {
    const moduleInstance = this.#modules.get(name);
    if (!moduleInstance) {
      throw new Error(`Module ${name.toString()} not found`);
    }

    return moduleInstance as T;
  }
}
```

**Example Usage**:

```typescript
// In an application bootstrap file
import { Application } from '@Primitives';
import Fastify from 'fastify';
import { localTrackerModule } from '@Contexts/Tracker/module.local';
import { localUsersModule } from '@Contexts/Users/module.local';
import { userRoutes } from '@Contexts/Users/Presentation/API/REST/Routes';
import { operationRoutes } from '@Contexts/Tracker/Presentation/API/REST/Routes';

class FastifyApplication extends Application {
  fastify;

  constructor() {
    super();
    this.fastify = Fastify({ logger: false });
  }

  registerRoutes(prefix, routes, options = {}) {
    this.fastify.register(routes, { prefix: prefix === '/' ? '' : prefix, ...options });
    return this;
  }

  async start(port = 3000): Promise<void> {
    try {
      await this.fastify.listen({ port });
      console.log(`[sys][http] Listening on port: ${port}`);
    } catch (err) {
      this.fastify.log.error(err);
      process.exit(1);
    }
  }
}

// Create application with modules
export default await new FastifyApplication()
  .setEventBus(localTrackerModule.eventBus)
  .registerModule(localTrackerModule)
  .registerModule(localUsersModule)
  .registerRoutes('/operations', operationRoutes, {
    trackerModule: localTrackerModule,
  })
  .registerRoutes('/users', userRoutes, {
    usersModule: localUsersModule,
  })
  .run();
```

## Tracker

### TrackedOperation

Tracks the lifecycle of a command or event:

```typescript
// Definition in @Contexts/Tracker/Domain/TrackedOperation/TrackedOperation.ts
import { Event, Result, IResult, EventBus } from '@Primitives';
import { OperationStatus, IOperation } from './DTOs';

export class Operation<T extends Event<unknown>> implements IOperation<T> {
  id: string;
  status: OperationStatus;
  result?: IResult<unknown>;
  createdAt: Date;
  finishedAt?: Date;
  eventBus: EventBus;
  event: T;

  constructor(operation: IOperation<T>) {
    this.id = operation.id;
    this.status = operation.status;
    this.result = operation.result;
    this.createdAt = operation.createdAt;
    this.eventBus = operation.eventBus;
    this.event = operation.event;
  }

  static create<T>({ event, eventBus }: { event: Event<T>; eventBus: EventBus }): Operation<Event<T>> {
    const operation = new Operation<Event<T>>({
      id: uuidv4(),
      status: OperationStatus.PENDING,
      createdAt: new Date(),
      eventBus,
      event,
    });
    return operation;
  }

  failed(error: unknown): Operation<T> {
    this.status = OperationStatus.ERROR;
    this.result = Result.fail(error);
    this.finishedAt = new Date();
    return this;
  }

  success(value?: unknown): Operation<T> {
    this.status = OperationStatus.SUCCESS;
    this.result = Result.ok(value);
    this.finishedAt = new Date();
    return this;
  }
}
```

**Example Usage**:

```typescript
// In an operation event bus implementation
import { EventBus, Event, EventHandler, CommandHandler, IEventEmitter } from '@Primitives';
import { Operation, IOperationRepository } from '@Contexts/Tracker/Domain/TrackedOperation';

export class OperatedEventBus implements EventBus {
  #eventEmitter: IEventEmitter;
  #operationRepository: IOperationRepository | undefined;

  constructor({
    eventEmitter,
    operationRepository,
  }: {
    eventEmitter: IEventEmitter;
    operationRepository?: IOperationRepository;
  }) {
    this.#eventEmitter = eventEmitter;
    this.#operationRepository = operationRepository;
  }

  dispatch<T>(event: Event<T>): Operation<Event<T>> {
    // Create an operation to track this event
    const operation = Operation.create<T>({ event, eventBus: this });
    
    // Store operation if repository exists
    if (this.#operationRepository) {
      this.#operationRepository.save(operation);
    }
    
    // Emit event with operation
    this.#eventEmitter.emit(operation.name, operation);
    
    return operation;
  }

  async subscribe<T>(channel: string, eventHandler: EventHandler<Event<T>>) {
    this.#eventEmitter.addListener(channel, async (operation: Operation<Event<T>>) => {
      // Update operation after handling
      this.#operationRepository?.save(await eventHandler.handle(operation));
    });
  }
}
```

### OperationStatus

Enum representing the possible states of an operation:

```typescript
// Definition in @Contexts/Tracker/Domain/TrackedOperation/TrackedOperationStatus.ts
export enum OperationStatus {
  PENDING = 'PENDING',
  SUCCESS = 'SUCCESS',
  SENT = 'SENT',
  ERROR = 'ERROR',
}
```

## Repository Pattern

Base abstract class defining the contract for persistence:

```typescript
// Definition in @Primitives/Repository.ts
import { DataSource } from '@Primitives/DataSource';

export abstract class Repository<T> {
  abstract dataSource: DataSource<T>;
}
```

**Example Usage**:

```typescript
// In a domain repository interface
import { Repository } from '@Primitives/Repository';
import { IUser } from '@Contexts/Users/Domain/User/DTOs';

export interface IUserRepository extends Repository<IUser> {
  nextIdentity(): Promise<string>;
  save(user: IUser): Promise<void>;
}

// In a data source definition
import { DataSource } from '@Primitives/DataSource';

export class InMemoryDataSource<Model> extends DataSource<Model> {
  collection = new Map<string, Model>();
  resetCollection = () => (this.collection = new Map<string, Model>());
}

// In an infrastructure implementation
import { IUserRepository } from '@Contexts/Users/Domain/User/Ports/IUserRepository';
import { IUser } from '@Contexts/Users/Domain/User/DTOs';
import { InMemoryDataSource } from '@SharedKernel/Infrastructure/DataSources/InMemoryDataSource';
import { v4 as uuidv4 } from 'uuid';

export class InMemoryUserRepository implements IUserRepository {
  dataSource: InMemoryDataSource<IUser>;

  constructor(dataSource: InMemoryDataSource<IUser>) {
    this.dataSource = dataSource;
  }

  async nextIdentity(): Promise<string> {
    return uuidv4();
  }

  async save(user: IUser): Promise<void> {
    this.dataSource.collection.set(user._id, user);
  }
}
```

## Data Access

### DataSource

Base abstract class for data source implementations:

```typescript
// Definition in @Primitives/DataSource.ts
export abstract class DataSource<T> {
  abstract collection: Map<string, T>;
  abstract resetCollection(): void;
}
```

**Example Usage**:

```typescript
// In a shared kernel infrastructure implementation
import { DataSource } from '@Primitives/DataSource';

export class InMemoryDataSource<Model> extends DataSource<Model> {
  collection = new Map<string, Model>();
  resetCollection = () => (this.collection = new Map<string, Model>());
}
```

## Exception Handling

### Exception

Base class for application exceptions:

```typescript
// Definition in @Primitives/Exception.ts
export abstract class Exception extends Error {
  constructor(message: string) {
    super(message);
    this.name = this.constructor.name;
  }
}
```

**Example Usage**:

```typescript
// In a domain exception definition
import { Exception } from '@Primitives/Exception';

export class UserNotFoundException extends Exception {
  constructor(userId: string) {
    super(`User with ID ${userId} not found`);
  }
}

export class InvalidEmailError extends Exception {
  constructor(message: string = 'Email is invalid') {
    super(message);
  }
}
```

### ExceptionHandler

Abstract base class for handling exceptions:

```typescript
// Definition in @Primitives/ExceptionHandler.ts
import { Exception } from '@Primitives/Exception';

export abstract class ExceptionHandler<E extends Exception> {
  abstract execute(exception: E): Promise<void>;
}
```

**Example Usage**:

```typescript
// In an exception handler implementation
import { ExceptionHandler } from '@Primitives/ExceptionHandler';
import { UserNotFoundException } from '@Contexts/Users/Domain/User/UserExceptions';
import { Logger } from '@SharedKernel/Infrastructure/Logger';

export class UserNotFoundExceptionHandler extends ExceptionHandler<UserNotFoundException> {
  constructor(private logger: Logger) {
    super();
  }
  
  async execute(exception: UserNotFoundException): Promise<void> {
    this.logger.warn(`User lookup failed: ${exception.message}`);
    // Additional handling logic
  }
}
```

## Mapper

Base interface for object mapping between layers:

```typescript
// Definition in @Primitives/Mapper.ts
export interface Mapper<Domain, DTO> {
  toDomain(dto: DTO): Domain;
  toDTO(domain: Domain): DTO;
}
```

**Example Usage**:

```typescript
// In a domain mapper implementation
import { Mapper } from '@Primitives/Mapper';
import { User } from '@Contexts/Users/Domain/User/User';
import { IUser } from '@Contexts/Users/Domain/User/DTOs';
import { UserEmail } from '@Contexts/Users/Domain/User/UserEmail';
import { UserProfile } from '@Contexts/Users/Domain/User/UserProfile';

export class UserMapper implements Mapper<User, IUser> {
  toDomain(dto: IUser): User {
    return User.create({
      id: dto._id,
      email: dto.profile.email,
      name: dto.profile.name
    }).data;
  }

  toDTO(domain: User): IUser {
    return {
      _id: domain.id,
      profile: {
        email: domain.email.value,
        name: domain.profile.name
      }
    };
  }
}
```