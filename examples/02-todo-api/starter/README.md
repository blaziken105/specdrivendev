# Todo API - Starter

Build a REST API with full CRUD operations using the specification.

## Your Mission

Implement the REST API specification in `../SPEC.md` using Windsurf AI agents.

## Getting Started

### Step 1: Read the Spec

Carefully read: `../SPEC.md`

Pay special attention to:
- All 5 API endpoints (GET, POST, PUT, DELETE)
- Request/response formats
- Status codes
- Error handling

### Step 2: Open in Windsurf

```bash
cd examples/02-todo-api/starter
```

Open this folder in Windsurf.

### Step 3: Start AI Agent

Give the AI the spec:

```
Please implement the Todo API specification in ../SPEC.md

Create a REST API with:
- Express.js server on port 3000
- In-memory storage (no database)
- 5 endpoints: Create, Read All, Read One, Update, Delete
- Proper error handling and status codes

File structure:
- server.js (main server)
- routes/todos.js (route handlers)
- models/todo.js (data model and storage)

Follow the spec exactly!
```

### Step 4: Install & Run

Once AI generates the code:

```bash
# Install dependencies
npm install

# Start server
npm start
```

Should see: `Server running on http://localhost:3000`

### Step 5: Test with curl

**Create a todo:**
```bash
curl -X POST http://localhost:3000/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "Test todo", "description": "Testing API"}'
```

**Get all todos:**
```bash
curl http://localhost:3000/api/todos
```

**Update a todo:**
```bash
curl -X PUT http://localhost:3000/api/todos/[id-from-create] \
  -H "Content-Type: application/json" \
  -d '{"done": true}'
```

**Delete a todo:**
```bash
curl -X DELETE http://localhost:3000/api/todos/[id]
```

**Test filtering:**
```bash
curl http://localhost:3000/api/todos?done=false
```

**Test error:**
```bash
curl http://localhost:3000/api/todos/invalid-id
```

### Step 6: Verify Against Spec

Go through each test case in `../SPEC.md` section 7 and verify it works.

## Testing Tools

### Option 1: curl (command line)
Already shown above. Simple and effective.

### Option 2: Postman
1. Download: https://www.postman.com/downloads/
2. Create requests for each endpoint
3. Save as collection for easy re-testing

### Option 3: VS Code REST Client
1. Install "REST Client" extension
2. Create `test.http` file:
```http
### Create Todo
POST http://localhost:3000/api/todos
Content-Type: application/json

{
    "title": "My todo",
    "description": "Test"
}

### Get All Todos
GET http://localhost:3000/api/todos

### Get Single Todo
GET http://localhost:3000/api/todos/{{todoId}}
```
3. Click "Send Request" above each section

## Success Criteria

You're done when:
- ✅ Server starts without errors
- ✅ All 5 endpoints work correctly
- ✅ POST creates todos with proper fields
- ✅ GET returns correct data
- ✅ PUT updates only provided fields
- ✅ DELETE removes todos
- ✅ Filtering by done works
- ✅ 404 returned for invalid IDs
- ✅ Validation rejects invalid data
- ✅ All test cases from spec pass

## Common Issues

**Port already in use:**
```bash
# Find and kill process on port 3000
# Mac/Linux:
lsof -i :3000
kill -9 [PID]

# Windows:
netstat -ano | findstr :3000
taskkill /PID [PID] /F
```

**CORS errors:**
Make sure cors is enabled in server.js.

**JSON parsing errors:**
Ensure express.json() middleware is added.

## Stuck?

- Check `../solution/` for reference
- Review API specification carefully
- Test one endpoint at a time
- Ask for help in workshop Discord

## What You'll Learn

- REST API design principles
- HTTP methods and status codes
- Express.js framework
- Middleware patterns
- In-memory data storage
- CRUD operations
- Request validation
- Error handling in APIs

---

**Pro Tip:** Use Postman or REST Client to save your test requests. Makes iteration much faster!

Good luck! 🚀