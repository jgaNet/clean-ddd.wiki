# Core Components

The Clean DDD Framework is built around several core components that provide the foundation for the application architecture. These core components are defined in the `@SharedKernel/Domain` directory.

## Domain Building Blocks

### Entity

Base class for domain entities with identity:

```typescript
// Definition in @SharedKernel/Domain/DDD/Entity.ts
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
import { Entity } from '@SharedKernel/Domain/DDD/Entity';
import { Result, IResult } from '@SharedKernel/Domain/Application/Result';

export class Note extends Entity {
  #title: string;
  #content: string;

  private constructor(id: string, title: string, content: string) {
    super(id);
    this.#title = title;
    this.#content = content;
  }

  static create(noteDto: INoteDTO): IResult<Note> {
    const id = generateId();
    
    if (!noteDto.title) {
      return Result.fail(new InvalidNoteTitleError());
    }
    
    return Result.ok(new Note(id, noteDto.title, noteDto.content || ''));
  }
  
  // Entity methods that encapsulate business logic
  get title(): string { return this.#title; }
  get content(): string { return this.#content; }
}
```

### ValueObject

Base class for immutable value objects:

```typescript
// Definition in @SharedKernel/Domain/DDD/ValueObject.ts
export abstract class ValueObject<T> {
  protected readonly value: T;

  constructor(value: T) {
    this.value = Object.freeze(value);
  }

  public equals(valueObject?: ValueObject<T>): boolean {
    if (valueObject === null || valueObject === undefined) {
      return false;
    }

    if (this === valueObject) {
      return true;
    }

    return JSON.stringify(this.value) === JSON.stringify(valueObject.value);
  }
}
```

**Example Usage**:

```typescript
// In a domain value object implementation
import { ValueObject } from '@SharedKernel/Domain/DDD/ValueObject';
import { Result, IResult } from '@SharedKernel/Domain/Application/Result';

export class Email extends ValueObject<string> {
  private constructor(email: string) {
    super(email);
  }

  get value(): string {
    return this.value;
  }

  static create(email: string): IResult<Email> {
    if (!email || !email.includes('@')) {
      return Result.fail(new InvalidEmailError());
    }
    
    return Result.ok(new Email(email));
  }
  
  get username(): string {
    return this.value.split('@')[0];
  }
}
```

## Event System

### Event

Base class for all events in the system:

```typescript
// Definition in @SharedKernel/Domain/DDD/Event.ts
export abstract class Event<T = unknown> {
  constructor(public readonly payload: T) {}
}
```

**Example Usage**:

```typescript
// In a domain event implementation
import { Event } from '@SharedKernel/Domain/DDD/Event';

export class NoteCreatedEvent extends Event<{ noteId: string; title: string }> {
  static readonly TYPE = 'note.created';
}
```

### EventHandler

Abstract base class for handling events:

```typescript
// Definition in @SharedKernel/Domain/Application/EventHandler.ts
export abstract class EventHandler<E extends Event> {
  abstract execute(event: E): Promise<void>;
}
```

**Example Usage**:

```typescript
// In an event handler implementation
import { EventHandler } from '@SharedKernel/Domain/Application/EventHandler';
import { NoteCreatedEvent } from '@Contexts/Notes/Domain/Note/Events/NoteCreatedEvent';

export class NoteCreatedHandler extends EventHandler<NoteCreatedEvent> {
  constructor(private notificationService: INotificationService) {
    super();
  }

  async execute(event: NoteCreatedEvent): Promise<void> {
    const { noteId, title } = event.payload;
    await this.notificationService.sendNotification(`New note created: ${title}`);
    // Additional handling logic
  }
}
```

### EventBus

Interface for event publishing and subscription:

```typescript
// Definition in @SharedKernel/Domain/Services/EventBus.ts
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
import { EventBus } from '@SharedKernel/Domain/Services/EventBus';
import { NoteCreatedEvent } from '@Contexts/Notes/Domain/Note/Events/NoteCreatedEvent';

export class CreateNoteCommandHandler extends CommandHandler<CreateNoteCommand> {
  // ...
  
  async execute(command: CreateNoteCommand, eventBus: EventBus): Promise<IResult<string>> {
    // Create and save note
    const note = await this.noteRepository.save(noteEntity);
    
    // Publish event
    await eventBus.publish(new NoteCreatedEvent({
      noteId: note.id, 
      title: note.title
    }));
    
    return Result.ok(note.id);
  }
}
```

### EventEmitter

Interface for event emission and listening:

```typescript
// Definition in @SharedKernel/Domain/Services/EventEmitter.ts
export interface EventEmitter {
  emit(eventName: string, payload: unknown): Promise<void>;
  on(eventName: string, callback: (payload: unknown) => Promise<void>): void;
}
```

**Example Usage**:

```typescript
// In an infrastructure implementation
import { EventEmitter } from '@SharedKernel/Domain/Services/EventEmitter';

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
// Definition in @SharedKernel/Domain/Application/CommandHandler.ts
export abstract class CommandHandler<C extends Event> {
  abstract execute(command: C): Promise<Result<unknown>>;
}
```

**Example Usage**:

```typescript
// In a command handler implementation
import { CommandHandler } from '@SharedKernel/Domain/Application/CommandHandler';
import { Result, IResult } from '@SharedKernel/Domain/Application/Result';
import { EventBus } from '@SharedKernel/Domain/Services/EventBus';
import { CreateNoteCommandEvent } from '@Contexts/Notes/Application/Commands/CreateNote/CreateNoteCommandEvent';

export class CreateNoteCommandHandler extends CommandHandler<CreateNoteCommandEvent> {
  constructor(
    private noteRepository: INoteRepository
  ) {
    super();
  }
  
  async execute({ payload }: CreateNoteCommandEvent, eventBus: EventBus): Promise<IResult<string>> {
    const { title, content } = payload;
    
    // Create domain entity
    const noteResult = Note.create({ title, content });
    if (noteResult.isFailure()) {
      return Result.fail(noteResult.error);
    }
    
    const note = noteResult.data;
    
    // Save entity
    await this.noteRepository.save(note);
    
    // Publish domain event
    await eventBus.publish(new NoteCreatedEvent({
      noteId: note.id,
      title: note.title
    }));
    
    return Result.ok(note.id);
  }
}
```

## Query System

### QueryHandler

Retrieves data without side effects:

```typescript
// Definition in @SharedKernel/Domain/Application/QueryHandler.ts
export abstract class QueryHandler<P, R> {
  abstract execute(params: P): Promise<R>;
}
```

**Example Usage**:

```typescript
// In a query handler implementation
import { QueryHandler } from '@SharedKernel/Domain/Application/QueryHandler';
import { Result } from '@SharedKernel/Domain/Application/Result';

interface GetNotesQueryParams {
  limit?: number;
  offset?: number;
}

interface GetNotesQueryResult {
  notes: Array<{
    id: string;
    title: string;
    content: string;
  }>;
  total: number;
}

export class GetNotesQueryHandler extends QueryHandler<GetNotesQueryParams, GetNotesQueryResult> {
  constructor(private noteQueries: INoteQueries) {
    super();
  }
  
  async execute(params: GetNotesQueryParams): Promise<GetNotesQueryResult> {
    const { limit = 10, offset = 0 } = params;
    const notes = await this.noteQueries.findAll({ limit, offset });
    const total = await this.noteQueries.count();
    
    return {
      notes: notes.map(note => ({
        id: note.id,
        title: note.title,
        content: note.content
      })),
      total
    };
  }
}
```

### QueriesService

Base interface for query services:

```typescript
// Definition in @SharedKernel/Domain/DDD/QueriesService.ts
export interface QueriesService {
  // QueriesService is a marker interface
  // Actual query methods are defined in specific interfaces
}
```

**Example Usage**:

```typescript
// In a domain query service interface
import { QueriesService } from '@SharedKernel/Domain/DDD/QueriesService';

export interface INoteQueries extends QueriesService {
  findAll(options?: { limit?: number; offset?: number }): Promise<NoteDTO[]>;
  findById(id: string): Promise<NoteDTO | null>;
  count(): Promise<number>;
}

// In an infrastructure implementation
import { INoteQueries } from '@Contexts/Notes/Domain/Note/Ports/INoteQueries';

export class InMemoryNoteQueries implements INoteQueries {
  #notes: Map<string, NoteDTO> = new Map();
  
  async findAll(options?: { limit?: number; offset?: number }): Promise<NoteDTO[]> {
    const { limit = 10, offset = 0 } = options || {};
    return Array.from(this.#notes.values())
      .slice(offset, offset + limit);
  }
  
  async findById(id: string): Promise<NoteDTO | null> {
    return this.#notes.get(id) || null;
  }
  
  async count(): Promise<number> {
    return this.#notes.size;
  }
}
```

## Result Pattern

### Result

Represents the outcome of an operation:

```typescript
// Definition in @SharedKernel/Domain/Application/Result.ts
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
import { Result, IResult } from '@SharedKernel/Domain/Application/Result';

export class NoteTitle {
  private constructor(private readonly title: string) {}

  static create(title: string): IResult<NoteTitle> {
    if (!title || title.trim().length === 0) {
      return Result.fail(new InvalidNoteTitleError('Title cannot be empty'));
    }

    return Result.ok(new NoteTitle(title));
  }

  get value(): string {
    return this.title;
  }
}

// Example usage in application layer
const titleResult = NoteTitle.create(titleInput);

if (titleResult.isFailure()) {
  return Result.fail(titleResult.error);
}

const title = titleResult.data;
// Continue with valid title
```

## Module System

### Module

Represents a bounded context with its handlers and services:

```typescript
// Definition in @SharedKernel/Domain/Application/Module.ts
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
import { ModuleBuilder } from '@SharedKernel/Domain/Application/Module';
import { CreateNoteCommandEvent } from '@Contexts/Notes/Application/Commands/CreateNote/CreateNoteCommandEvent';
import { CreateNoteCommandHandler } from '@Contexts/Notes/Application/Commands/CreateNote/CreateNoteCommandHandler';
import { GetNotesQueryHandler } from '@Contexts/Notes/Application/Queries/GetNotes/GetNotesQueryHandler';
import { NoteCreatedEvent } from '@Contexts/Notes/Domain/Note/Events/NoteCreatedEvent';
import { NoteCreatedHandler } from '@Contexts/Notes/Application/Events/NoteCreatedHandler';
import { InMemoryNoteRepository } from '@Contexts/Notes/Infrastructure/Repositories/InMemoryNoteRepository';
import { InMemoryNoteQueries } from '@Contexts/Notes/Infrastructure/Queries/InMemoryNoteQueries';

// Create infrastructure dependencies
const noteRepository = new InMemoryNoteRepository();
const noteQueries = new InMemoryNoteQueries();

// Build and register module
export const notesModule = new ModuleBuilder(Symbol('Notes'))
  .setCommand({
    event: CreateNoteCommandEvent,
    handler: new CreateNoteCommandHandler({ 
      noteRepository
    })
  })
  .setQuery({
    name: 'getNotes',
    handler: new GetNotesQueryHandler(noteQueries)
  })
  .setDomainEvent({
    event: NoteCreatedEvent,
    handlers: [new NoteCreatedHandler()]
  })
  .build();
```

### Application

Main application container that orchestrates modules:

```typescript
// Definition in @SharedKernel/Domain/Application/Application.ts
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
import { Application } from '@SharedKernel/Domain/Application/Application';
import Fastify from 'fastify';
import { localTrackerModule } from '@Contexts/Tracker/module.local';
import { localNotesModule } from '@Contexts/Notes/module.local';
import { noteRoutes } from '@Contexts/Notes/Presentation/API/REST/Routes';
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
  .registerModule(localNotesModule)
  .registerRoutes('/operations', operationRoutes, {
    trackerModule: localTrackerModule,
  })
  .registerRoutes('/notes', noteRoutes, {
    notesModule: localNotesModule,
  })
  .run();
```

## Tracker

### TrackedOperation

Tracks the lifecycle of a command or event:

```typescript
// Definition in @Contexts/Tracker/Domain/TrackedOperation/TrackedOperation.ts
import { Event, Result, IResult, EventBus } from '@SharedKernel/Domain';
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
import { EventBus, Event, EventHandler, CommandHandler } from '@SharedKernel/Domain';
import { Operation, IOperationRepository } from '@Contexts/Tracker/Domain/TrackedOperation';

export class TrackedEventBus implements EventBus {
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
// Definition in @SharedKernel/Domain/DDD/Repository.ts
import { DataSource } from '@SharedKernel/Domain/Services/DataSource';

export abstract class Repository<T> {
  abstract dataSource: DataSource<T>;
}
```

**Example Usage**:

```typescript
// In a domain repository interface
import { Repository } from '@SharedKernel/Domain/DDD/Repository';
import { INote } from '@Contexts/Notes/Domain/Note/DTOs';

export interface INoteRepository extends Repository<INote> {
  nextIdentity(): Promise<string>;
  save(note: INote): Promise<void>;
}

// In a data source definition
import { DataSource } from '@SharedKernel/Domain/Services/DataSource';

export class InMemoryDataSource<Model> extends DataSource<Model> {
  collection = new Map<string, Model>();
  resetCollection = () => (this.collection = new Map<string, Model>());
}

// In an infrastructure implementation
import { INoteRepository } from '@Contexts/Notes/Domain/Note/Ports/INoteRepository';
import { INote } from '@Contexts/Notes/Domain/Note/DTOs';
import { InMemoryDataSource } from '@SharedKernel/Infrastructure/DataSources/InMemoryDataSource';
import { v4 as uuidv4 } from 'uuid';

export class InMemoryNoteRepository implements INoteRepository {
  dataSource: InMemoryDataSource<INote>;

  constructor(dataSource: InMemoryDataSource<INote>) {
    this.dataSource = dataSource;
  }

  async nextIdentity(): Promise<string> {
    return uuidv4();
  }

  async save(note: INote): Promise<void> {
    this.dataSource.collection.set(note._id, note);
  }
}
```

## Data Access

### DataSource

Base abstract class for data source implementations:

```typescript
// Definition in @SharedKernel/Domain/Services/DataSource.ts
export abstract class DataSource<T> {
  abstract collection: Map<string, T>;
  abstract resetCollection(): void;
}
```

**Example Usage**:

```typescript
// In a shared kernel infrastructure implementation
import { DataSource } from '@SharedKernel/Domain/Services/DataSource';

export class InMemoryDataSource<Model> extends DataSource<Model> {
  collection = new Map<string, Model>();
  resetCollection = () => (this.collection = new Map<string, Model>());
}
```

## Exception Handling

### Exception

Base class for application exceptions:

```typescript
// Definition in @SharedKernel/Domain/DDD/Exception.ts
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
import { Exception } from '@SharedKernel/Domain/DDD/Exception';

export class NoteNotFoundException extends Exception {
  constructor(noteId: string) {
    super(`Note with ID ${noteId} not found`);
  }
}

export class InvalidNoteTitleError extends Exception {
  constructor(message: string = 'Note title is invalid') {
    super(message);
  }
}
```

### ExceptionHandler

Abstract base class for handling exceptions:

```typescript
// Definition in @SharedKernel/Domain/Application/ExceptionHandler.ts
import { Exception } from '@SharedKernel/Domain/DDD/Exception';

export abstract class ExceptionHandler<E extends Exception> {
  abstract execute(exception: E): Promise<void>;
}
```

**Example Usage**:

```typescript
// In an exception handler implementation
import { ExceptionHandler } from '@SharedKernel/Domain/Application/ExceptionHandler';
import { NoteNotFoundException } from '@Contexts/Notes/Domain/Note/NoteExceptions';
import { Logger } from '@SharedKernel/Infrastructure/Logger';

export class NoteNotFoundExceptionHandler extends ExceptionHandler<NoteNotFoundException> {
  constructor(private logger: Logger) {
    super();
  }
  
  async execute(exception: NoteNotFoundException): Promise<void> {
    this.logger.warn(`Note lookup failed: ${exception.message}`);
    // Additional handling logic
  }
}
```

## Mapper

Base interface for object mapping between layers:

```typescript
// Definition in @SharedKernel/Domain/DDD/Mapper.ts
export interface Mapper<Domain, DTO> {
  toDomain(dto: DTO): Domain;
  toDTO(domain: Domain): DTO;
}
```

**Example Usage**:

```typescript
// In a domain mapper implementation
import { Mapper } from '@SharedKernel/Domain/DDD/Mapper';
import { Note } from '@Contexts/Notes/Domain/Note/Note';
import { INote } from '@Contexts/Notes/Domain/Note/DTOs';

export class NoteMapper implements Mapper<Note, INote> {
  toDomain(dto: INote): Note {
    return Note.create({
      id: dto._id,
      title: dto.title,
      content: dto.content
    }).data;
  }

  toDTO(domain: Note): INote {
    return {
      _id: domain.id,
      title: domain.title,
      content: domain.content,
      createdAt: domain.createdAt
    };
  }
}
```