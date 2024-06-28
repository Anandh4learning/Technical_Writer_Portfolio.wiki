# MyProject API Technical Specifications

## Overview
The MyProject API allows developers to interact with MyProject, enabling integration with other tools and automation of tasks.

## Authentication
- **Method:** API Key
- **Header:** `Authorization: Bearer YOUR_API_KEY`

## Endpoints

### Create a Task
- **URL:** `/api/tasks`
- **Method:** `POST`
- **Headers:** `Content-Type: application/json`
- **Body:**
  ```json
  {
    "title": "Task Title",
    "description": "Task Description",
    "due_date": "2024-07-01"
  }
