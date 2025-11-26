# Todo API - Specification

## Overview

A REST API for managing todo items with full CRUD (Create, Read, Update, Delete) operations and in-memory storage.

**Purpose:** Learn API design and HTTP fundamentals through building a practical backend service.

---

## What Clients Can Do

1. Create new todo items
2. Get all todos (with optional filtering)
3. Get a specific todo by ID
4. Update existing todos
5. Delete todos
6. Filter todos by completion status

---

## API Endpoints

### Base URL
`http://localhost:3000/api/todos`

### 1. Create Todo
- **Method:** POST
- **Path:** `/api/todos`
- **Body:** `{ "title": "Buy groceries", "description": "Milk, bread, eggs" }`
- **Success Response:** 201 Created with todo object including auto-generated ID
- **Error Response:** 400 if title missing or invalid

### 2. Get All Todos
- **Method:** GET
- **Path:** `/api/todos`
- **Query:** Optional `?done=true` or `?done=false` to filter
- **Response:** `{ "todos": [...], "count": 5 }`

### 3. Get Single Todo
- **Method:** GET
- **Path:** `/api/todos/:id`
- **Success:** 200 with todo object
- **Error:** 404 if ID not found

### 4. Update Todo
- **Method:** PUT
- **Path:** `/api/todos/:id`
- **Body:** Any fields to update (partial update allowed)
- **Success:** 200 with updated todo
- **Error:** 404 if not found, 400 if invalid data

### 5. Delete Todo
- **Method:** DELETE
- **Path:** `/api/todos/:id`
- **Success:** 204 No Content
- **Error:** 404 if not found

---

## Data Model

### Todo Object
```json
{
    "id": "uuid-string",
    "title": "Buy groceries",
    "description": "Milk, bread, eggs",
    "done": false,
    "created_at": "2025-01-15T10:30:00Z",
    "updated_at": "2025-01-15T10:30:00Z"
}
```

### Field Requirements
- **id:** Auto-generated UUID, read-only
- **title:** Required, 1-200 characters
- **description:** Optional, max 500 characters
- **done:** Boolean, defaults to false
- **created_at:** Auto-generated timestamp
- **updated_at:** Auto-updated on changes

---

## Behavior Details

### Creating Todos
- Generate unique ID automatically
- Set `done` to false if not provided
- Add current timestamp for created_at and updated_at
- Validate title is present and within length limits

### Updating Todos
- Allow partial updates (only fields provided in request)
- Never allow updating `id` or `created_at`
- Always update `updated_at` to current time
- Validate any provided fields before updating

### Filtering
- `?done=true` returns only completed todos
- `?done=false` returns only incomplete todos
- No query param returns all todos

### Storage
- In-memory storage (JavaScript array or similar)
- Data doesn't persist after server restart
- No database required

---

## Error Handling

### 400 Bad Request
- Title missing when creating
- Title too long (>200 chars)
- Description too long (>500 chars)
- Invalid field type (e.g., done is not boolean)

### 404 Not Found
- Todo ID doesn't exist (for GET, PUT, DELETE)

### Error Response Format
```json
{
    "error": "Clear, descriptive message"
}
```

---

## Success Criteria

Test all these scenarios:

**Test 1: Create todo**
```bash
curl -X POST http://localhost:3000/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "Test", "description": "Testing"}'
→ Returns 201 with todo object containing ID
```

**Test 2: Get all todos**
```bash
curl http://localhost:3000/api/todos
→ Returns { todos: [...], count: N }
```

**Test 3: Get single todo**
```bash
curl http://localhost:3000/api/todos/[id]
→ Returns todo object
```

**Test 4: Update todo**
```bash
curl -X PUT http://localhost:3000/api/todos/[id] \
  -H "Content-Type: application/json" \
  -d '{"done": true}'
→ Returns updated todo with done: true
```

**Test 5: Delete todo**
```bash
curl -X DELETE http://localhost:3000/api/todos/[id]
→ Returns 204, subsequent GET returns 404
```

**Test 6: Filter by done**
```bash
curl http://localhost:3000/api/todos?done=false
→ Returns only incomplete todos
```

**Test 7: Invalid create**
```bash
curl -X POST http://localhost:3000/api/todos \
  -H "Content-Type: application/json" \
  -d '{}'
→ Returns 400 with error about missing title
```

---

## Technical Requirements

**Server:** Express.js (Node.js) or FastAPI (Python)
**Port:** 3000 (Express) or 8000 (FastAPI)
**CORS:** Enabled for all origins
**Storage:** In-memory array/list

**Dependencies:**
- Express.js: `express`, `cors`, `uuid`
- FastAPI: `fastapi`, `uvicorn`, `pydantic`

---

## What Makes This a Good Second Project

- **Real-world pattern:** APIs power modern applications
- **HTTP fundamentals:** Learn methods, status codes, headers
- **CRUD operations:** Universal database pattern
- **Testable:** Easy to verify with curl or Postman
- **Foundation:** Builds to more complex APIs

---

## Tips for AI Agent

**Good message to Windsurf:**
```
Implement this Todo API specification.

Create a REST API with Express.js that:
- Runs on port 3000
- Has 5 endpoints (Create, Read All, Read One, Update, Delete)
- Uses in-memory storage (array)
- Includes CORS support
- Validates input and returns proper status codes

Follow the API design in the specification exactly.
```

**Build incrementally:**
1. Set up server and test it starts
2. Add Create endpoint and test
3. Add Read endpoints and test
4. Add Update endpoint and test
5. Add Delete endpoint and test
6. Add filtering and final tests

**Testing tip:** Use Postman or curl to test each endpoint as it's built.

---

**Remember:** Focus on understanding REST principles and API design, not just getting endpoints that work!