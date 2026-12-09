<img src="https://socialify.git.ci/khethiwengema04-gif/Code-Collaborative-Review/image?language=1&owner=1&name=1&stargazers=1&theme=Light" alt="Code-Collaborative-Review" width="640" height="320" />


# CODE COLLABORATIVE

### Introduction

Code Collaborative is a backend application developed as an introduction to Node.js and backend development. The project uses Node.js, Express.js and TypeScript to manage users, projects, submissions, comments and reviews.

###  Project Objectives

The main objectives were to:
 Understand the basics of Node.js.
 Create a backend server using Express.js.
 Learn how API routes and controllers work.
 Understand middleware and authentication.
 Connect a backend application to PostgreSQL.
  Use TypeScript in backend development.

###  Technologies Used

 **Node.js:** Runs the backend application.
 **Express.js:** Creates the server and manages routes.
 **TypeScript:** Adds types to the code.


###  Project Structure

The project is organised into the following folders:

 **Controllers:** Handle requests for users, projects, submissions, comments and reviews.
 **Routes:** Define the API endpoints.
 **Services:** Contain reusable functions for application operations.
 **Middleware:** Handles authentication and protects routes.
  **Types:** Defines TypeScript types used in the application.
 **Server.ts:** Starts the Express server and registers the routes.
 **.env**

###  Authentication
 The authentication middleware checks the user's token before allowing access to protected routes. 

###  Server Configuration

The server is built using Express.js and runs on port 4000 by default. It uses JSON middleware to receive request data and registers the different API routes. It also checks the database connection before starting.

###  Running the Application

To run the project:

1. Install Node.js.
2. Open the project in Visual Studio Code.
3. Run `npm install` to install dependencies.
4. Configure the `.env` file with the required environment variables.
5. Ensure the PostgreSQL database is running and accessible.
6. Run the development command specified in `package.json`.

## Repository
https://github.com/khethiwengema04-gif/Code-Collaborative-Review.git
