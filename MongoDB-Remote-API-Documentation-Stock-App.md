# MongoDB Remote API Documentation

Base URL: `http://13.201.91.73/api/api/v1/db`

## Authentication

All API endpoints require Basic Authentication. Use your username and password in the Authorization header.

```http
Headers:
  Authorization: Basic base64(username:password)
```

Example:
- Username: admin
- Password: password123
- Authorization: Basic YWRtaW46cGFzc3dvcmQxMjM=

In Postman:
1. Go to the "Authorization" tab
2. Select "Basic Auth" from the Type dropdown
3. Enter your username and password
4. Postman will automatically generate the correct Authorization header

## Basic CRUD Operations

### Create Documents
```http
POST http://13.201.91.73/api/api/v1/db/{collection}
Headers:
  Content-Type: application/json
  Authorization: Basic YWRtaW46cGFzc3dvcmQxMjM=

# Create single document
Body:
{
  "name": "John Doe",
  "age": 30,
  "email": "john@example.com"
}

# Create multiple documents
Body:
[
  {
    "name": "John Doe",
    "age": 30
  },
  {
    "name": "Jane Doe",
    "age": 25
  }
]
```

### Read Documents
```http
GET http://13.201.91.73/api/api/v1/db/{collection}
Headers:
  Content-Type: application/json
  Authorization: Basic YWRtaW46cGFzc3dvcmQxMjM=

# Request Body
{
  "query": {
    "age": { "$gt": 25 }
  },
  "options": {
    "sort": { "age": -1 },
    "limit": 10,
    "skip": 0,
    "projection": { "name": 1, "email": 1 }
  }
}
```

### Update Documents
```http
PUT http://13.201.91.73/api/api/v1/db/{collection}
Headers:
  Content-Type: application/json
  Authorization: Basic YWRtaW46cGFzc3dvcmQxMjM=

Body:
{
  "query": {
    "age": { "$lt": 30 }
  },
  "update": {
    "status": "young"
  },
  "options": {
    "upsert": false
  }
}
```

### Delete Documents
```http
DELETE http://13.201.91.73/api/api/v1/db/{collection}
Headers:
  Content-Type: application/json
  Authorization: Basic YWRtaW46cGFzc3dvcmQxMjM=

Body:
{
  "query": {
    "age": { "$gt": 60 }
  }
}
```

## Advanced Operations

### Aggregate Documents
```http
POST http://13.201.91.73/api/api/v1/db/{collection}/aggregate
Headers:
  Content-Type: application/json
  Authorization: Basic YWRtaW46cGFzc3dvcmQxMjM=

Body:
[
  {
    "$match": {
      "age": { "$gt": 25 }
    }
  },
  {
    "$group": {
      "_id": "$status",
      "count": { "$sum": 1 },
      "avgAge": { "$avg": "$age" }
    }
  }
]
```

### Get Distinct Values
```http
GET http://13.201.91.73/api/api/v1/db/{collection}/distinct/{field}
Headers:
  Content-Type: application/json
  Authorization: Basic YWRtaW46cGFzc3dvcmQxMjM=

Body:
{
  "query": {
    "age": { "$gt": 25 }
  }
}
```

### List Collections
```http
GET http://13.201.91.73/api/api/v1/db/collections
Headers:
  Authorization: Basic YWRtaW46cGFzc3dvcmQxMjM=
```

### Create Index
```http
POST http://13.201.91.73/api/api/v1/db/{collection}/index
Headers:
  Content-Type: application/json
  Authorization: Basic YWRtaW46cGFzc3dvcmQxMjM=

Body:
{
  "fields": { 
    "name": 1, 
    "age": -1 
  },
  "options": { 
    "unique": true 
  }
}
```

## Code Examples

### JavaScript (fetch)
```javascript
// Setup authentication
const username = 'admin';
const password = 'password123';
const credentials = btoa(`${username}:${password}`);

const headers = {
    'Authorization': `Basic ${credentials}`,
    'Content-Type': 'application/json'
};

// Read documents
fetch('http://13.201.91.73/api/api/v1/db/users', {
    method: 'GET',
    headers,
    body: JSON.stringify({
        query: { age: { $gt: 25 } },
        options: { sort: { age: -1 } }
    })
})
.then(response => response.json())
.then(data => console.log(data));

// Create document
fetch('http://13.201.91.73/api/api/v1/db/users', {
    method: 'POST',
    headers,
    body: JSON.stringify({
        name: 'John Doe',
        age: 30
    })
})
.then(response => response.json())
.then(data => console.log(data));
```

### cURL
```bash
# Read documents
curl -X GET "http://13.201.91.73/api/api/v1/db/users" \
     -H "Authorization: Basic YWRtaW46cGFzc3dvcmQxMjM=" \
     -H "Content-Type: application/json" \
     -d '{
       "query": {"age": {"$gt": 25}},
       "options": {"sort": {"age": -1}}
     }'

# Create document
curl -X POST "http://13.201.91.73/api/api/v1/db/users" \
     -H "Authorization: Basic YWRtaW46cGFzc3dvcmQxMjM=" \
     -H "Content-Type: application/json" \
     -d '{"name": "John Doe", "age": 30}'
```

## Response Formats

### Success Response
```json
{
  "success": true,
  "data": {
    // Returned data
  }
}
```

### Error Response
```json
{
  "success": false,
  "error": "Error message description"
}
```

## Error Codes

- `400` - Bad Request
- `401` - Unauthorized
- `403` - Forbidden
- `404` - Not Found
- `500` - Internal Server Error

## Best Practices

1. Always include proper headers
2. Send complex queries in request body
3. Use projection to limit returned fields
4. Implement proper error handling
5. Use bulk operations for multiple documents
6. Use indexes for frequently queried fields