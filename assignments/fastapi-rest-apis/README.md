# 📘 Assignment: Building REST APIs with FastAPI

## 🎯 Objective

Learn how to build a small REST API with FastAPI by defining endpoints, handling request data, and returning structured responses.

## 📝 Tasks

### 🛠️ Create API Endpoints

#### Description
Create a FastAPI application for managing a collection of books. Add endpoints to list all books and retrieve a book by its ID.

#### Requirements
Completed program should:

- Define a `Book` data model with an ID, title, and author
- Return all books from `GET /books`
- Return one matching book from `GET /books/{book_id}`
- Return an appropriate not-found response when a book ID does not exist

### 🛠️ Add a Book

#### Description
Add an endpoint that accepts book details and adds the new book to the collection.

#### Requirements
Completed program should:

- Accept a book title and author in a `POST /books` request
- Assign each new book a unique ID
- Return the created book in the response
- Verify the endpoints using FastAPI's interactive API documentation
