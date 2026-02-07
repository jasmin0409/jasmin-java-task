# Java REST API Task – Shaik Jasmin

This is a simple Spring Boot REST API project for managing items.

## Features
- Add new item
- Get all items
- Get item by ID
- Input validation
- In-memory storage using ArrayList

## Technologies Used
- Java
- Spring Boot
- Maven

## How to Run

1. Import project into Eclipse.
2. Open DemoApplication.java.
3. Right click → Run as Java Application.
4. Application runs on:

http://localhost:9096

## API Endpoints

POST /items/add  
Adds a new item.

GET /items  
Returns all items.

GET /items/{id}  
Returns item by id.

## Sample Item

{
 "id":1,
 "name":"Laptop",
 "description":"HP Laptop"
}

## Author

Shaik Jasmin