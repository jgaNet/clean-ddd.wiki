# Core Components

The Clean DDD Framework is built around several core components that provide the foundation for the application architecture. These core components are defined in the `@Primitives` directory.

## Domain Building Blocks

### Entity

Base class for domain entities with identity:

```typescript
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

### ValueObject

Base class for immutable value objects:

```typescript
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

## Event System

### Event

Base class for all events in the system:

```typescript
export abstract class Event<T = unknown> {
  constructor(public readonly payload: T) {}
}
```

### EventHandler

Abstract base class for handling events:

```typescript
export abstract class EventHandler<E extends Event> {
  abstract execute(event: E): Promise<void>;
}
```

### EventBus

Interface for event publishing and subscription:

```typescript
export interface EventBus {
  publish(event: Event): Promise<void>;
  subscribe<E extends Event>(
    eventClass: new (...args: any[]) => E,
    handler: EventHandler<E>
  ): void;
}
```

### EventEmitter

Interface for event emission and listening:

```typescript
export interface EventEmitter {
  emit(eventName: string, payload: unknown): Promise<void>;
  on(eventName: string, callback: (payload: unknown) => Promise<void>): void;
}
```

## Command System

### CommandHandler

Processes commands and produces results:

```typescript
export abstract class CommandHandler<C extends Event> {
  abstract execute(command: C): Promise<Result<unknown>>;
}
```

## Query System

### QueryHandler

Retrieves data without side effects:

```typescript
export abstract class QueryHandler<P, R> {
  abstract execute(params: P): Promise<R>;
}

```

### QueriesService

Base interface for query services:

```typescript
export interface QueriesService {
  // QueriesService is a marker interface
  // Actual query methods are defined in specific interfaces
}
```

## Result Pattern

### Result

Represents the outcome of an operation:

```typescript
export class Result<T> {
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

## Module System

### Module

Represents a bounded context with its handlers and services:

```typescript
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

### Application

Main application container that orchestrates modules:

```typescript
export interface Application {
  name: string;
  version: string;
  start(): Promise<void>;
  stop(): Promise<void>;
  getCommandHandlerFor<C extends Event>(
    commandClass: new (...args: any[]) => C
  ): CommandHandler<C>;
  getQueryHandlerFor<P, R>(queryName: string): QueryHandler<P, R>;
  getEventHandlersFor<E extends Event>(
    eventClass: new (...args: any[]) => E
  ): EventHandler<E>[];
  getExceptionHandlerFor<Exc extends Exception>(
    exceptionClass: new (...args: any[]) => Exc
  ): ExceptionHandler<Exc>;
}
```

## Operation Tracking

### Operation

Tracks the lifecycle of a command or event:

```typescript
export class Operation {
  readonly id: string;
  readonly command: Record<string, unknown>;
  readonly status: OperationStatus;
  readonly result?: Record<string, unknown>;
  readonly createdAt: Date;
  readonly updatedAt: Date;
}
```

### OperationStatus

Enum representing the possible states of an operation:

```typescript
export enum OperationStatus {
  PENDING = 'PENDING',
  PROCESSING = 'PROCESSING',
  SUCCESS = 'SUCCESS',
  ERROR = 'ERROR',
  UNKNOWN = 'UNKNOWN',
}
```

## Repository Pattern

Base interface defining the contract for persistence:

```typescript
export interface Repository<T> {
  save(entity: T): Promise<void>;
  delete(id: unknown): Promise<void>;
}
```

## Data Access

### DataSource

Base interface for data source implementations:

```typescript
export interface DataSource {
  // DataSource is a marker interface
  // Actual methods are defined in specific implementations
}
```

## Exception Handling

### Exception

Base class for application exceptions:

```typescript
export abstract class Exception extends Error {
  constructor(message: string) {
    super(message);
    this.name = this.constructor.name;
  }
}
```

### ExceptionHandler

Abstract base class for handling exceptions:

```typescript
export abstract class ExceptionHandler<E extends Exception> {
  abstract execute(exception: E): Promise<void>;
}
```

## Mapper

Base interface for object mapping between layers:

```typescript
export interface Mapper<Domain, DTO> {
  toDomain(dto: DTO): Domain;
  toDTO(domain: Domain): DTO;
}
```