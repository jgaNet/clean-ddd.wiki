# Adding New Features

This guide outlines the process for adding new features to the Clean DDD Framework.

## Step-by-Step Guide

### 1. Identify the Bounded Context

Determine which existing context the feature belongs to, or create a new one if needed.

- If the feature is related to note management, add it to `Notes`
- If the feature is related to authentication, add it to `Security`
- If the feature is related to operation tracking, add it to `Tracker`
- If the feature is shared across contexts, add it to `SharedKernel`
- If it's a completely new domain, create a new bounded context

Example: For a "Create Note" feature, use the existing `Notes` context.

### 2. Define Domain Model

Start by defining or updating the domain model. This includes entities, value objects, and domain events.

Example for Note entity:

```typescript
// Domain entity with business logic
export class Note extends Entity {
  #title: string;
  #content: string;
  #active: boolean;

  private constructor(id: string, title: string, content: string, active: boolean) {
    super(id);
    this.#title = title;
    this.#content = content;
    this.#active = active;
  }

  static create(noteDto: INoteDTO): ResultValue<Note> {
    if (!noteDto.title) {
      return Result.fail(new InvalidNoteTitleError());
    }
    
    const id = uuidv4();
    return Result.ok(new Note(id, noteDto.title, noteDto.content || '', false));
  }

  activate(): ResultValue<void> {
    if (this.#active) return Result.fail(new NoteAlreadyActiveError());
    this.#active = true;
    return Result.ok();
  }

  get title(): string { return this.#title; }
  get content(): string { return this.#content; }
  get isActive(): boolean { return this.#active; }
}
```

### 3. Implement Application Layer

Create the necessary command and query handlers in the Application layer.

Example for "Create Note" command:

```typescript
export class CreateNoteCommand extends Event<{ title: string; content: string }> {
  constructor(payload: { title: string; content: string }) {
    super(payload);
  }
}

export class CreateNoteCommandHandler extends CommandHandler<CreateNoteCommand> {
  constructor(private noteRepository: INoteRepository) {
    super();
  }

  async execute(command: CreateNoteCommand): Promise<ResultValue<string>> {
    // Create domain entity
    const noteResult = Note.create({
      title: command.payload.title,
      content: command.payload.content
    });
    if (noteResult.isFailure()) return Result.fail(noteResult.error);
    
    const note = noteResult.data;
    
    // Save entity
    await this.noteRepository.save(note);
    
    // Return ID
    return Result.ok(note.id);
  }
}
```

Example for "Get Notes" query:

```typescript
// Query interface - defined in domain layer
export interface INoteQueries {
  getAll(): Promise<NoteDTO[]>;
  getById(id: string): Promise<NoteDTO | null>;
}

// Query handler - using the query service
export class GetNotesQueryHandler extends QueryHandler<void, NoteDTO[]> {
  constructor(private noteQueries: INoteQueries) {
    super();
  }
  
  async execute(): Promise<NoteDTO[]> {
    return this.noteQueries.getAll();
  }
}
```

### 4. Add Infrastructure Components

Implement any necessary infrastructure components (repositories for write, query services for read).

Example repository interface:

```typescript
// Domain layer - repository interface for writes
export interface INoteRepository {
  findById(id: string): Promise<Note | null>;
  save(note: Note): Promise<void>;
  delete(id: string): Promise<void>;
}

// Infrastructure layer - repository implementation
export class InMemoryNoteRepository implements INoteRepository {
  #notes: Map<string, Note> = new Map();
  
  async findById(id: string): Promise<Note | null> {
    return this.#notes.get(id) || null;
  }
  
  async save(note: Note): Promise<void> {
    this.#notes.set(note.id, note);
  }
  
  async delete(id: string): Promise<void> {
    this.#notes.delete(id);
  }
}

// Infrastructure layer - query service implementation
export class InMemoryNoteQueries implements INoteQueries {
  constructor(private dataSource: DataSource) {}
  
  async getAll(): Promise<NoteDTO[]> {
    const notes = this.dataSource.getCollection<Note>('notes');
    return Object.values(notes).map(note => ({
      id: note.id,
      title: note.title,
      content: note.content,
      isActive: note.isActive
    }));
  }
  
  async getById(id: string): Promise<NoteDTO | null> {
    const notes = this.dataSource.getCollection<Note>('notes');
    const note = notes[id];
    if (!note) return null;
    
    return {
      id: note.id,
      title: note.title,
      content: note.content,
      isActive: note.isActive
    };
  }
}
```

### 5. Create API Endpoints

Define routes and implement controller methods for the new feature.

Example for "Create Note":

```typescript
// Controller method
async createNote(
  request: FastifyRequest<{
    Body: { title: string; content: string };
  }>,
  reply: FastifyReply
): Promise<void> {
  try {
    const command = new CreateNoteCommand({
      title: request.body.title,
      content: request.body.content
    });

    const result = await this.application.getCommandHandlerFor(
      CreateNoteCommand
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
export default function NoteRoutes(
  fastify: FastifyInstance,
  _: FastifyPluginOptions,
  done: (err?: Error) => void
): void {
  fastify.post(
    '/',
    { schema: createNoteSchema },
    noteController.createNote.bind(noteController)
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
const notesModule = new ModuleBuilder(Symbol('Notes'))
  .setCommand({
    event: CreateNoteCommand,
    handlers: [new CreateNoteCommandHandler(noteRepository)]
  })
  .setQuery(new GetNotesQueryHandler(noteQueries))
  .setDomainEvent({
    event: NoteCreatedEvent,
    handlers: [new NoteCreatedHandler()]
  })
  .build();
```

## Testing New Features

1. Write unit tests for domain entities and value objects
2. Write unit tests for command and query handlers
3. Write end-to-end tests for API endpoints
4. Test both success and failure scenarios

Example test for "Create Note":

```typescript
describe('CreateNoteCommandHandler', () => {
  let handler: CreateNoteCommandHandler;
  let noteRepository: MockNoteRepository;
  
  beforeEach(() => {
    noteRepository = new MockNoteRepository();
    handler = new CreateNoteCommandHandler(noteRepository);
  });
  
  it('should create a note when title is valid', async () => {
    // Arrange
    const title = "Test Note";
    const content = "This is a test note";
    jest.spyOn(noteRepository, 'save');
    
    // Act
    const command = new CreateNoteCommand({ title, content });
    const result = await handler.execute(command);
    
    // Assert
    expect(result.isSuccess()).toBe(true);
    expect(noteRepository.save).toHaveBeenCalled();
    expect(typeof result.data).toBe('string'); // ID was returned
  });
  
  it('should fail when title is empty', async () => {
    // Act
    const command = new CreateNoteCommand({ title: '', content: 'Content' });
    const result = await handler.execute(command);
    
    // Assert
    expect(result.isFailure()).toBe(true);
    expect(result.error).toBeInstanceOf(InvalidNoteTitleError);
  });
});
```

## Implementing Cross-Boundary Features

For features that span multiple bounded contexts:

1. Use domain events for communication between bounded contexts
2. Define shared concepts in the `SharedKernel` directory if needed
3. Ensure each context maintains its own domain model integrity
4. Use saga pattern for complex workflows across boundaries

Example: Saga to manage note creation flow with security:

```typescript
// src/Contexts/Notes/Application/Sagas/NoteCreationSaga.ts
export class NoteCreationSaga {
  constructor(
    private commandBus: CommandBus,
    private eventBus: EventBus
  ) {
    // Subscribe to relevant events
    this.eventBus.subscribe(NoteCreatedEvent, this.onNoteCreated.bind(this));
    this.eventBus.subscribe(NoteAssignedEvent, this.onNoteAssigned.bind(this));
  }

  private async onNoteCreated(event: NoteCreatedEvent): Promise<void> {
    // When note is created, log the operation in Tracker
    await this.commandBus.dispatch(
      new TrackOperationCommand({
        traceId: event.metadata.traceId,
        operationType: 'NOTE_CREATED',
        entityId: event.payload.noteId,
        data: {
          title: event.payload.title
        }
      })
    );
  }

  private async onNoteAssigned(event: NoteAssignedEvent): Promise<void> {
    // When note is assigned to user, update permissions
    await this.commandBus.dispatch(
      new UpdatePermissionsCommand({
        userId: event.payload.userId,
        resourceId: event.payload.noteId,
        permission: 'OWNER'
      })
    );
  }
}
```