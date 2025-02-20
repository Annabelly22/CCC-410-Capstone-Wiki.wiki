# Milestones

```markdown
| Week      | Activity                          | Percentage | Description                                                                                               |
|-----------|-----------------------------------|------------|-----------------------------------------------------------------------------------------------------------|
| W2 & 3    | Cycle-1                          | 5%         | Integrate website screenshots and expand on functionality. Generic screenshots of tools to be used      |
|           | Progress Report-1                | 5%         |                                                                                                           |
|           | Meeting-1                        |            |                                                                                                           |
| W4 & 5    | Cycle-2                          | 5%         | Different tiers of the API and current industry security methods for layers                              |
|           | Progress Report-2                | 5%         |                                                                                                           |
|           | Presentation-1                   |            |                                                                                                           |
| W6 & 7    | Cycle-3                          | 5%         | Current level of security installation that has been implemented. Tools in use to move API to cloud as well as database in use (MongoDB) |
|           | Progress Report-3                | 5%         |                                                                                                           |
|           | Meeting-2                        |            |                                                                                                           |
| W7 & 8    | Preliminary Results              | 15%        | How security measures installed have been effective in authentication and security of API                |
|           | Midterm Presentation              | 5%         |                                                                                                           |
| W10 & 11  | Cycle-4                          | 5%         | Catalog of security measures API needs at every level and how to implement them. Spreadsheet of these levels and processes. Playbook for enterprise-wide deployment. |
|           | Progress Report-4                | 5%         |                                                                                                           |
|           | Meeting-3                        |            |                                                                                                           |
| W12 & 13  | Cycle-5                          | 5%         | Continuation of above                                                                                     |
|           | Progress Report-5                | 5%         |                                                                                                           |
|           | Presentation-2                   |            |                                                                                                           |
| W14       | Final Paper with Results and Discussion | 25%      | Paper on API Endpoint security at every level                                                             |
| W15       | Final Presentations               | 5%         | Video demo, playbook, spreadsheet as final deliverable                                                   |
```


# API Defender Project Overview
This project involves building a RESTful API for a web application that handles API security checks.

## Tools and Applications for Deployment and Testing

1. **Programming Language**: **JavaScript**
   - **Framework**: **Express.js** (lightweight and flexible for building APIs)

2. **Database**: **MongoDB**
   - A NoSQL database that's easy to use with JSON-like documents, perfect for handling user data.

3. **Authentication**: **JSON Web Tokens (JWT)**
   - For secure user authentication and session management.

4. **Testing Tool**: **Postman**
   - For manual testing of API endpoints.

5. **Version Control**: **Git**
   - For code management and collaboration.

6. **Deployment**: **Heroku**
   - For easy deployment of the API to the cloud.

7. **Documentation**: **Swagger (OpenAPI)**
   - For creating interactive API documentation.

## Practical Approach

### Step 1: Set Up the Development Environment
- Installed Node.js and npm (Node Package Manager) on your machine.
- Set up directory for initializing a new Node.js project using:
  ```bash
  mkdir capstone-api
  cd capstone-api
  npm init -y
  ```

### Step 2: Installed Dependencies
- Installed Express and other necessary libraries:
  ```bash
  npm install express mongoose jsonwebtoken bcryptjs dotenv
  ```

### Step 3: Create the API Structure
- Create a basic folder structure:
  ```
  /capstone-api
  ├── /models
  ├── /routes
  ├── /controllers
  ├── server.js
  └── .env
  ```

### Step 4: Implemented the API Features
1. **Define Models**: Created a user model in the `/models` folder using Mongoose (for MongoDB).
   ```javascript
   const mongoose = require('mongoose');

   const UserSchema = new mongoose.Schema({
       username: String,
       password: String,
   });

   module.exports = mongoose.model('User', UserSchema);
   ```

2. **Set Up Routes**: Created routes in the `/routes` folder for user registration and login.
   ```javascript
   const express = require('express');
   const router = express.Router();
   const UserController = require('../controllers/userController');

   router.post('/register', UserController.register);
   router.post('/login', UserController.login);

   module.exports = router;
   ```

3. **Implemented Controllers**: In the `/controllers` folder, implement the logic for registration and login, including password hashing and JWT issuance.

4. **Connected to MongoDB**: In `server.js`, connect to your MongoDB database using Mongoose.

5. **Set Up Middleware**: Use middleware for error handling and authentication.

### Step 5: Tested the API
- Use Postman to test the endpoints for registration and login.
- Ensure you handle edge cases, such as duplicate users and incorrect passwords.

#### Step 6: Documenting the API
- Use Swagger to document your API by defining endpoints and their expected inputs/outputs.

### Step 7: Deploying the API
- Create a Heroku account and install the Heroku CLI.
- Deploy your application:
  ```bash
  heroku create
  git add .
  git commit -m "Initial commit"
  git push heroku master
  ```

### Step 8: Monitoring and Maintaining
- Setting up logging and error tracking to monitor the API's performance and usage.




