# [API Name] - API Specification

## 1. Project Overview

### Brief Description
[2-3 sentences describing what this API does and its purpose]

### Target Outcome
[What functionality will this API provide to clients?]

### Key Technologies/Concepts
- **Framework:** [e.g., Express.js, FastAPI, Flask]
- **Language:** [Node.js/TypeScript, Python]
- **Key Concepts:** [e.g., RESTful design, CRUD operations, middleware]

---

## 2. User Stories

### Must-Have Features
1. **As a** client application, **I want** to [action], **so that** [benefit]
2. **As a** client application, **I want** to [action], **so that** [benefit]
3. **As a** API consumer, **I want** to [action], **so that** [benefit]

---

## 3. API Endpoints

### Base URL
```
http://localhost:[PORT]
```

### Endpoint 1: [Purpose]

**Method:** `GET` | `POST` | `PUT` | `DELETE` | `PATCH`

**Path:** `/api/[resource]`

**Description:** [What this endpoint does]

**Query Parameters:**
| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| `param1` | string | Yes | [Description] | `?param1=value` |
| `param2` | number | No | [Description] | `?param2=42` |

**Request Body:** (for POST/PUT/PATCH)
```json
{
    "field1": "string (required) - description",
    "field2": "number (optional) - description",
    "field3": ["array of strings (required) - description"]
}
```

**Response: 200 OK**
```json
{
    "success": true,
    "data": {
        "id": "string - unique identifier",
        "field1": "string - the value",
        "created_at": "string - ISO 8601 timestamp"
    }
}
```

**Response: 400 Bad Request**
```json
{
    "success": false,
    "error": "Error message describing what went wrong"
}
```

**Example Request:**
```bash
curl -X POST http://localhost:3000/api/resource \
  -H "Content-Type: application/json" \
  -d '{"field1": "value", "field3": ["item1", "item2"]}'
```

**Example Response:**
```json
{
    "success": true,
    "data": {
        "id": "abc-123",
        "field1": "value",
        "field3": ["item1", "item2"],
        "created_at": "2025-01-15T10:30:00Z"
    }
}
```

---

### Endpoint 2: [Purpose]
[Follow the same structure as Endpoint 1]

---

### Endpoint 3: [Purpose]
[Follow the same structure as Endpoint 1]

---

## 4. Data Models

### Model 1: [Model Name]
```json
{
    "id": "string (UUID) - unique identifier, auto-generated",
    "field1": "string (required) - description, constraints",
    "field2": "number (optional, default: 0) - description",
    "field3": "boolean (required, default: false) - description",
    "created_at": "string (ISO 8601) - timestamp, auto-generated",
    "updated_at": "string (ISO 8601) - timestamp, auto-updated"
}
```

**Validation Rules:**
- `field1`: Must be 3-50 characters, alphanumeric only
- `field2`: Must be positive integer
- `field3`: Must be `true` or `false`

---

## 5. Technical Specifications

### Tech Stack
- **Framework:** [Express.js 4.18+ / FastAPI 0.100+]
- **Language:** [Node.js 18+ / Python 3.10+]
- **Storage:** In-memory (array/dict) - no database required
- **Libraries:**
  - `[library-name]` - [purpose, e.g., input validation]
  - `[library-name]` - [purpose, e.g., CORS handling]

### File Structure
```
project-folder/
├── server.js / main.py          # Main server entry point
├── routes/
│   └── [resource]-routes.js/py  # Route handlers for each resource
├── models/
│   └── [model].js/py            # Data models and validation
├── utils/
│   └── helpers.js/py            # Helper functions
├── package.json / requirements.txt
└── README.md
```

### Server Configuration
```javascript
// For Express.js
const PORT = 3000;
const HOST = 'localhost';

// Middleware needed:
- express.json() for parsing JSON bodies
- CORS enabled for all origins (development only)
- Error handling middleware
```

```python
# For FastAPI
PORT = 8000
HOST = "localhost"

# Configuration:
- CORS enabled for all origins (development)
- Automatic JSON parsing
- Exception handlers for 400, 404, 500
```

---

## 6. Functional Requirements

### Feature: CRUD Operations

#### Create
- Accept POST request with JSON body
- Validate required fields
- Generate unique ID (UUID)
- Add timestamp
- Store in-memory
- Return created resource with 201 status

#### Read (All)
- Accept GET request
- Support optional query parameters for filtering
- Return array of all resources
- Return 200 status

#### Read (Single)
- Accept GET request with ID parameter
- Find resource by ID
- Return resource if found (200)
- Return 404 if not found

#### Update
- Accept PUT/PATCH request with ID
- Validate fields
- Update only provided fields (PATCH) or all fields (PUT)
- Update `updated_at` timestamp
- Return updated resource with 200 status
- Return 404 if resource not found

#### Delete
- Accept DELETE request with ID
- Remove resource from storage
- Return 204 status (no content)
- Return 404 if not found

### Error Handling
- **400 Bad Request:** Invalid input data, validation errors
- **404 Not Found:** Resource with given ID doesn't exist
- **405 Method Not Allowed:** Invalid HTTP method for endpoint
- **500 Internal Server Error:** Unexpected server errors

**Error Response Format:**
```json
{
    "success": false,
    "error": "Clear, descriptive error message",
    "details": "Additional context if available (optional)"
}
```

---

## 7. Non-Functional Requirements

### Code Quality
- Use async/await for asynchronous operations
- Implement proper error handling with try-catch
- Use meaningful variable and function names
- Add comments for complex logic

### Performance
- Responses should complete in < 100ms (in-memory storage)
- No blocking operations

### Documentation
- **README.md** must include:
  - API description
  - How to install and run
  - List of all endpoints with examples
  - Example curl commands for each endpoint
  - Known limitations

---

## 8. Success Criteria

### Test Cases

#### Test Case 1: Create Resource
```bash
curl -X POST http://localhost:3000/api/resource \
  -H "Content-Type: application/json" \
  -d '{"field1": "test", "field2": 42}'
```
**Expected:** 201 status, resource returned with generated `id` and `created_at`

#### Test Case 2: Get All Resources
```bash
curl http://localhost:3000/api/resource
```
**Expected:** 200 status, array of resources (may be empty)

#### Test Case 3: Get Single Resource
```bash
curl http://localhost:3000/api/resource/[id]
```
**Expected:** 200 status, single resource object

#### Test Case 4: Update Resource
```bash
curl -X PUT http://localhost:3000/api/resource/[id] \
  -H "Content-Type: application/json" \
  -d '{"field1": "updated"}'
```
**Expected:** 200 status, updated resource with new `updated_at`

#### Test Case 5: Delete Resource
```bash
curl -X DELETE http://localhost:3000/api/resource/[id]
```
**Expected:** 204 status, resource removed

#### Test Case 6: Error - Not Found
```bash
curl http://localhost:3000/api/resource/invalid-id
```
**Expected:** 404 status, error message

#### Test Case 7: Error - Invalid Data
```bash
curl -X POST http://localhost:3000/api/resource \
  -H "Content-Type: application/json" \
  -d '{"field2": "invalid"}'
```
**Expected:** 400 status, validation error message

---

## 9. AI Agent Guidance

### Implementation Order

1. **Step 1: Project Setup**
   - Create folder structure as specified
   - Initialize npm/pip project
   - Install dependencies: `[list exact packages]`

2. **Step 2: Create Data Model**
   - File: `models/[model-name].js/py`
   - Define data structure
   - Implement validation function
   - Export model and validator

3. **Step 3: Set Up Server**
   - File: `server.js / main.py`
   - Import framework
   - Configure port and host
   - Enable CORS middleware
   - Enable JSON body parsing
   - Add error handling middleware

4. **Step 4: Implement Routes**
   - File: `routes/[resource]-routes.js/py`
   - Create router
   - Implement POST (create) endpoint
   - Implement GET (read all) endpoint
   - Implement GET (read one) endpoint
   - Implement PUT (update) endpoint
   - Implement DELETE endpoint

5. **Step 5: Connect Routes to Server**
   - Import routes in main server file
   - Mount routes at `/api/[resource]`
   - Add 404 handler for unknown routes

6. **Step 6: Test & Document**
   - Start server
   - Test each endpoint manually
   - Write README with examples

### Specific Instructions

#### Storage Implementation (In-Memory)
```javascript
// For JavaScript/Express
let storage = []; // Array to store resources
let nextId = 1;   // Simple ID counter

// For generating IDs:
const id = `${nextId++}`;  // Or use UUID: require('uuid').v4()
```

```python
# For Python/FastAPI
storage = {}  # Dictionary to store resources by ID

# For generating IDs:
import uuid
id = str(uuid.uuid4())
```

#### Validation Pattern
```javascript
// JavaScript example
function validate(data) {
    if (!data.field1 || typeof data.field1 !== 'string') {
        throw new Error('field1 is required and must be a string');
    }
    // More validation...
    return true;
}
```

### Common Pitfalls to Avoid
- ❌ Don't forget to handle async/await properly
- ❌ Don't skip input validation
- ❌ Don't return inconsistent response formats
- ✅ Always return proper HTTP status codes
- ✅ Always include error handling
- ✅ Always validate input before processing

---

## Notes for Implementation

[Any additional context, API design principles, or clarifications]

---

**Testing Tip:** Use Postman, Insomnia, or curl to test all endpoints before considering the API complete!