# Student Management REST API

A simple RESTful API built using **Node.js**, **Express.js**, and **MongoDB Atlas**. It performs basic CRUD (Create, Read, Update, Delete) operations for managing student records.

## Features

* Create a new student
* Get all students
* Get a student by ID
* Update student details
* Delete a student
* MongoDB Atlas integration
* RESTful API design
* Mongoose schema validation

## Tech Stack

* Node.js
* Express.js
* MongoDB Atlas
* Mongoose
* Postman (API Testing)

## API Endpoints

| Method | Endpoint            | Description         |
| ------ | ------------------- | ------------------- |
| POST   | `/api/students`     | Create a student    |
| GET    | `/api/students`     | Get all students    |
| GET    | `/api/students/:id` | Get a student by ID |
| PUT    | `/api/students/:id` | Update a student    |
| DELETE | `/api/students/:id` | Delete a student    |

## Run Locally

```bash
npm install
npm run dev
```

Create a `.env` file:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
```
