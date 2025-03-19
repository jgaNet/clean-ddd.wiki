# Request Flow

This document describes how requests flow through the Clean DDD Framework, from the client to the domain layer and back.

## Command Flow

Commands are used to modify state in the system. Here's how a command flows through the system:

```
Client → Controller → Command → Application → CommandHandler → Domain Logic → Repository
                                                               ↓
                                                         Domain Event → EventHandler
```

### Step-by-Step Flow

1. **Client Request**:
   - Client sends an HTTP request to a specific endpoint
   - Request contains data needed for the operation

2. **Controller Processing**:
   - Controller receives the request
   - Validates input data and formats
   - Creates a command with the validated data

3. **Command Dispatch**:
   - Controller dispatches the command to the application
   - Application finds the appropriate command handler

4. **Command Handling**:
   - Command handler executes the business logic
   - Creates or modifies domain entities 
   - Interacts with domain entities through repositories
   - Returns a Result object (success or failure)

5. **Domain Events**:
   - Domain entities may emit domain events
   - Domain events reflect state changes in the system
   - Event bus dispatches these events to relevant handlers

6. **Response**:
   - Controller returns appropriate HTTP response
   - Response typically includes success/failure and relevant data

### Example Command Flow

```typescript
// 1. Client sends HTTP POST to /notes
// Request body: { "title": "My Note", "content": "This is my first note" }

// 2. Controller processes request
async createNote(
  request: FastifyRequest<{
    Body: { title: string; content: string };
  }>,
  reply: FastifyReply
): Promise<void> {
  try {
    // 3. Command dispatch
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

    // 6. Response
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

// 4. Command handling (in CreateNoteCommandHandler)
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
```

## Query Flow

Queries are used to retrieve data from the system. Here's how a query flows:

```
Client → Controller → Application → QueryHandler → Query Service → Data Source → DTOs → Client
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
// 1. Client sends HTTP GET to /notes

// 2. Controller processes request
async getNotes(
  request: FastifyRequest,
  reply: FastifyReply
): Promise<void> {
  try {
    // 3. Query handling
    const notes = await this.application.getQueryHandlerFor<
      void,
      NoteDTO[]
    >('GetNotes').execute();

    // 4. Response formatting
    return reply.code(200).send({
      success: true,
      notes,
    });
  } catch (error) {
    return reply.code(500).send({
      success: false,
      error: (error as Error).message,
    });
  }
}

// Query handler implementation
export class GetNotesQueryHandler extends QueryHandler<void, NoteDTO[]> {
  constructor(private noteQueries: INoteQueries) {
    super();
  }
  
  async execute(): Promise<NoteDTO[]> {
    return this.noteQueries.getAll();
  }
}

// Query service implementation
export class InMemoryNoteQueries implements INoteQueries {
  constructor(private dataSource: DataSource) {}
  
  async getAll(): Promise<NoteDTO[]> {
    const notes = this.dataSource.getCollection<Note>('notes');
    return Object.values(notes).map(note => ({
      id: note.id,
      title: note.title,
      content: note.content,
      createdAt: note.createdAt
    }));
  }
}
```