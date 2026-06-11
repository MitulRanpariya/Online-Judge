# Algorithmic Online Judge Platform

An Online-judge system based on Node.js, React (MERN Stack), and Spring Boot (Java).

## 📖 Project Overview
The Online Judge is a full-stack web application that allows users to practice coding by solving algorithmic problems. It features a complete end-to-end system where users can view problems, write and submit code in various languages (C, C++, Java, Python), and get instant feedback on their solutions. The platform also provides user authentication, submission history, and a dashboard for performance statistics.

The application adopts a service-oriented microservices architecture, separating the client interface, business logic backend, and the code execution engine to ensure scalability and security.

## ✨ Features
- **Authentication and Authorization**: Secure JWT-based login/signup.
- **Code Submission & Evaluation**: Write code in C, C++ 11/14/17, Java 8, or Python 3.
- **Sandboxed Execution**: Isolated code execution engine utilizing Docker and Alpine Linux to safely compile and evaluate untrusted user code submissions.
- **Verdicts & Results**: Shows Execution Time (Sec) and Memory (MB). Supports standard verdicts: Time Limit Exceeded (TLE), Memory Limit Exceeded (MLE), Compilation Error (CE), Runtime Error (RTE), Wrong Answer (WA), Accepted (AC).
- **Submission History**: Track past submissions and verdicts.
- **Problem Filtering & Search**: Filter problems based on tags or search by name.
- **Interactive Dashboard**: View individual statistics and charts.
- **Problem Creation**: Admins/Authorized users can create custom coding problems with test cases.

## 💻 Tech Stack
- **Frontend (Client):** React.js, JavaScript, HTML, CSS, axios, react-bootstrap, styled-components, react-ace
- **Backend API Server:** Java 17, Spring Boot, Spring Security, MongoDB
- **Judge Server (Execution Engine):** Node.js, Express.js, Docker, shelljs

## 🛠️ Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (must be running before starting the Judge server)
- [Node.js](https://nodejs.org/)
- [Java 17](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html) & Maven (for the Spring Boot server)
- [MongoDB](https://www.mongodb.com/) (running locally or cloud instance)

## 🚀 Setup & Installation (Running Locally)

### 1. Clone the repository
```bash
git clone https://github.com/MitulRanpariya/Online-judge.git
cd Online-judge
```

### 2. Client (React Frontend)
Navigate to the `client` directory and configure the environment:
1. In `client/src/config/config.js` (or `.env` if applicable), make sure to configure:
   - `BACK_SERVER_URL="http://localhost:8080"` (Spring Server Port)
   - `JUDGE_URL="http://localhost:5000"` (Judge Server Port)
2. Install dependencies and start the React app:
```bash
cd client
npm install
npm start
```
The client will run on `http://localhost:3000`.

### 3. Backend API Server (Spring Boot)
Navigate to the `server` directory:
1. Update your MongoDB connection string in `server/src/main/resources/application.properties` if necessary (look for `spring.data.mongodb.uri`).
2. Start the Spring Boot server using Maven:
```bash
cd server
mvn spring-boot:run
```
The Spring server will run on `http://localhost:8080`.

### 4. Judge Server (Node.js & Docker)
Navigate to the `judge` directory. Make sure **Docker Desktop is running**.

1. Configure the environment variables. Update `judge/config/config.js` or `judge/config/config.env`:
```env
PORT=5000
JWT_PRIVATE_KEY=<Your_JWT_Token>
BACK_SERVER_URL=http://localhost:8080
```
2. Update the absolute path to your submissions directory. Look for `let PATH_INIT = ...` in `judge/judge.js` and set it to your absolute path (e.g. `C:/Projects/Online_Judge/Online-judge/judge/submissions/`).
3. Prepare the environment, build the Docker image, and start the server:
```bash
cd judge
mkdir submissions
npm install

# Build the execution sandbox docker image
cd docker
docker build -t online-judge .
cd ..

# Start the Judge Server
npm start
```
The Judge Server will run on `http://localhost:5000`.

🎉 **And that's it!** You can now visit `http://localhost:3000` to see your application up and running locally.

## 📝 License
[MIT](http://opensource.org/licenses/MIT)
