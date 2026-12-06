
# A16 - End-to-End Flow

## Project Description
A student registration system that demonstrates how data travels from the frontend to the backend and MongoDB database.

## Technologies Used
- HTML
- CSS
- JavaScript
- Node.js
- Express.js
- MongoDB Atlas
- Mongoose

## Project Structure
- backend/ - Server and database model
- frontend/ - Student registration website
- .gitignore - Excludes private and unnecessary files

## How to Run

1. Open the backend folder in the terminal.
2. Install dependencies using npm install.
3. Configure your MongoDB connection in the .env file.
4. Start the server:

node --env-file=.env server.js

5. Open frontend/index.html in your browser.

## API Endpoints
- GET /api/status - Check server and database status
- POST /api/students - Register a student
- GET /api/students - Retrieve all students

## Data Flow
Frontend → Express Server → Mongoose → MongoDB Atlas
