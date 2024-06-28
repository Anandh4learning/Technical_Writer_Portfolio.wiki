>***Disclaimer: This is example API documentation on GitHub Wiki for Anandha's technical writing portfolio. This is for example purposes only. Content in this guide may be incorrect or outdated.***

# API Documentation

Welcome to the API documentation! This document provides detailed information about the API endpoints, request/response formats, authentication methods, and examples.

## Overview

MyAPI is a RESTful API that allows developers to interact with a fictional service for managing tasks. The API provides endpoints for creating, reading, updating, and deleting tasks.

## Base URL

The base URL for all API requests is:
```
https://api.myapi.com/v1
```

## Authentication

MyAPI uses API keys to authenticate requests. You must include your API key in the `Authorization` header of each request.

### Example

```
Authorization: Bearer YOUR_API_KEY
```

## Endpoints

### 1. Create a Task

**Endpoint:** `POST /tasks`

**Description:** Creates a new task.

**Request:**

- **URL:** `/tasks`
- **Method:** `POST`
- **Headers:**
  - `Content-Type: application/json`
  - `Authorization: Bearer YOUR_API_KEY`
- **Body:**
  ```json
  {
    "title": "Task Title",
    "description": "Task Description",
    "due_date": "2024-07-01"
  }
  ```

**Response:**

- **201 Created**
  ```json
  {
    "id": "12345",
    "title": "Task Title",
    "description": "Task Description",
    "due_date": "2024-07-01",
    "status": "pending",
    "created_at": "2024-06-28T10:00:00Z",
    "updated_at": "2024-06-28T10:00:00Z"
  }
  ```

### 2. Get a Task

**Endpoint:** `GET /tasks/{id}`

**Description:** Retrieves a task by its ID.

**Request:**

- **URL:** `/tasks/{id}`
- **Method:** `GET`
- **Headers:**
  - `Authorization: Bearer YOUR_API_KEY`

**Response:**

- **200 OK**
  ```json
  {
    "id": "12345",
    "title": "Task Title",
    "description": "Task Description",
    "due_date": "2024-07-01",
    "status": "pending",
    "created_at": "2024-06-28T10:00:00Z",
    "updated_at": "2024-06-28T10:00:00Z"
  }
  ```

### 3. Update a Task

**Endpoint:** `PUT /tasks/{id}`

**Description:** Updates an existing task.

**Request:**

- **URL:** `/tasks/{id}`
- **Method:** `PUT`
- **Headers:**
  - `Content-Type: application/json`
  - `Authorization: Bearer YOUR_API_KEY`
- **Body:**
  ```json
  {
    "title": "Updated Task Title",
    "description": "Updated Task Description",
    "due_date": "2024-07-02",
    "status": "completed"
  }
  ```

**Response:**

- **200 OK**
  ```json
  {
    "id": "12345",
    "title": "Updated Task Title",
    "description": "Updated Task Description",
    "due_date": "2024-07-02",
    "status": "completed",
    "created_at": "2024-06-28T10:00:00Z",
    "updated_at": "2024-06-28T11:00:00Z"
  }
  ```

### 4. Delete a Task

**Endpoint:** `DELETE /tasks/{id}`

**Description:** Deletes a task by its ID.

**Request:**

- **URL:** `/tasks/{id}`
- **Method:** `DELETE`
- **Headers:**
  - `Authorization: Bearer YOUR_API_KEY`

**Response:**

- **204 No Content**

## Error Handling

MyAPI uses standard HTTP status codes to indicate the success or failure of an API request. Here are some common status codes:

- **200 OK:** The request was successful.
- **201 Created:** The resource was successfully created.
- **204 No Content:** The resource was successfully deleted.
- **400 Bad Request:** The request was invalid or cannot be served.
- **401 Unauthorized:** Authentication is required and has failed or has not been provided.
- **404 Not Found:** The requested resource could not be found.
- **500 Internal Server Error:** An error occurred on the server.

### Error Response Example

```json
{
  "error": {
    "code": 400,
    "message": "Invalid request",
    "details": "The 'due_date' field is required."
  }
}
```

## Rate Limiting

To ensure the API remains available for all users, rate limiting is enforced. You can make up to 100 requests per minute.

### Rate Limit Headers

- `X-RateLimit-Limit`: The maximum number of requests allowed.
- `X-RateLimit-Remaining`: The number of requests remaining in the current rate limit window.
- `X-RateLimit-Reset`: The time at which the current rate limit window resets.

## Example Code

### cURL

```sh
curl -X POST https://api.myapi.com/v1/tasks \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "title": "Task Title",
    "description": "Task Description",
    "due_date": "2024-07-01"
  }'
```

### Python

```python
import requests

url = "https://api.myapi.com/v1/tasks"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer YOUR_API_KEY"
}
data = {
    "title": "Task Title",
    "description": "Task Description",
    "due_date": "2024-07-01"
}
response = requests.post(url, json=data, headers=headers)
print(response.json())
```

---