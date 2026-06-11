# Online Judge Project Overview

## 1. Project Description
The Online Judge is a full-stack web application that allows users to practice coding by solving algorithmic problems. It features a complete end-to-end system where users can view problems, write and submit code in various languages (C, C++, Java, Python), and get instant feedback on their solutions (e.g., Accepted, Wrong Answer, Time Limit Exceeded). The platform also provides user authentication, submission history, and a dashboard for performance statistics.

The application adopts a service-oriented architecture, separating the client interface, business logic backend, and the code execution engine to ensure scalability and security.

## 2. End-to-End Flow (How It Works)
Here is the step-by-step flow of how the application functions in simple language:

1. **User Access & Authentication:** 
   - A user visits the website and signs up or logs in. 
   - The React frontend sends the credentials to the Spring Boot backend server, which validates them against the MongoDB database and returns a secure token (JWT).

2. **Browsing Problems:**
   - The user browses the problem set. The frontend requests the list of problems from the Spring Boot backend, which fetches them from the database.

3. **Writing & Submitting Code:**
   - The user selects a problem, reads the statement, and writes their solution in the integrated code editor.
   - When the user clicks **Submit**, the frontend sends the code, the chosen programming language, and the problem ID directly to the **Judge Server** (Node.js).

4. **Code Evaluation (The Judge):**
   - The Judge Server receives the code and uses **Docker** to spin up an isolated container. Running the code inside a container ensures that the main system is secure from malicious code.
   - Inside the container, the code is compiled (if necessary) and run against hidden test cases. 
   - The Judge evaluates the output, execution time, and memory used. It determines a verdict (e.g., *Accepted*, *Wrong Answer*, *Compilation Error*, *Time Limit Exceeded*).

5. **Displaying Results & Saving Submission:**
   - The Judge Server sends the evaluation results back to the frontend.
   - The frontend immediately displays the verdict to the user.
   - Simultaneously, the frontend sends a record of this submission (including the code and the verdict) to the Spring Boot backend server, which saves it in the MongoDB database for the user's history and dashboard statistics.

## 3. Technologies and Languages Used
The project is divided into four main components. Here are the technologies used for each functionality:

### Frontend (Client)
Responsible for the User Interface, routing, and displaying information.
- **Language:** JavaScript, HTML, CSS
- **Framework:** React.js
- **Key Libraries:** 
  - `axios` (for API communication)
  - `react-ace` (for the code editor interface)
  - `react-router-dom` (for page navigation)
  - `react-bootstrap` & `styled-components` (for styling and UI components)

### Backend API Server
Responsible for business logic, user management, authentication, and managing problems/submissions.
- **Language:** Java (Java 17)
- **Framework:** Spring Boot
- **Key Libraries/Tools:** 
  - `Spring Web` (for REST APIs)
  - `Spring Security` & `jjwt` (for secure authentication using JSON Web Tokens)
  - `Spring Data MongoDB` (for database communication)
  - `Maven` (for dependency management)

### Judge Server (Code Execution Engine)
Responsible exclusively for compiling, running, and evaluating user-submitted code securely.
- **Language:** JavaScript
- **Environment:** Node.js, Express.js
- **Execution Environment:** Docker (provides isolated, sandboxed environments to run untrusted code safely).
- **Key Libraries:**
  - `shelljs` (for executing shell commands like spinning up Docker containers)
  - `mongoose` (to connect to the database to fetch test cases)

### Database
Responsible for persistent data storage.
- **Technology:** MongoDB
- **Functionality:** Stores user profiles, coding problems, test cases, and historical code submissions.

## 4. How to Create a New Problem
The platform provides a dedicated interface (accessible by authorized users) to create new coding problems. The flow works as follows:

1. **Filling out the Problem Details:**
   - The user opens the **Add Problem** page in the frontend and fills out a comprehensive form.
   - Information includes: **Problem Name**, **Problem Statement** (using a rich text editor supporting mathematical formulas via `react-quill` and `mathquill4quill`), **Explanation**, **Tags** (e.g., Dynamic Programming, Graphs), **Time/Memory limits**, and **Sample Testcases**.
   
2. **Uploading Files:**
   - The user must upload a **Testcase File** (a `.txt` file containing the secret inputs and expected outputs following a specific format).
   - A **Solution File** (the official code solution in C, C++, Java, or Python) must also be uploaded to validate the problem.

3. **Submission & Processing:**
   - Upon clicking **Submit**, the React frontend first sends all data (including the uploaded files) as a `multipart/form-data` request directly to the **Judge Server**.
   - The Judge Server processes the test cases and the solution file, storing the test cases on its end for future code evaluation. It returns the processed metadata.
   - Finally, the frontend automatically takes this metadata and sends a second request to the **Spring Boot API Server**, which permanently saves the problem's descriptive details (statement, tags, sample test cases, limits) into the **MongoDB database**.
   - The problem now becomes visible in the global problem set for all users to solve!

## 5. Detailed Judge & Docker Execution Flow
The true heart of the Online Judge is how it safely compiles and runs untrusted user code. This is handled by the **Judge Server** (written in Node.js) and isolated using **Docker**.

### A. When You Submit Code (Code Evaluation)
When a user clicks "Submit" or "Run" on the frontend, here is exactly what happens behind the scenes:

1. **Receiving the Code:** The Judge Server (`judge/judge.js`) receives the user's code, the chosen language, and the problem details.
2. **Preparing the Environment:** 
   - Inside the `judge/submissions/` folder, a temporary unique directory is created for this specific execution.
   - Four files are prepared in this folder: 
     - `solution.[ext]` (The user's code)
     - `testcase.txt` (The secret inputs for the problem)
     - `output.txt` (An empty file to catch the code's output)
     - `timeMemory.txt` (An empty file to record execution time and memory usage)
3. **Spinning up Docker:**
   - The Judge Server uses `shelljs` to run a `docker run` command. 
   - It starts a temporary, sandboxed container using the custom `online-judge` Docker image.
   - It attaches the temporary files we created into the container using "Volume Mounts" (`-v`).
4. **Inside the Docker Container (`judge/docker/run.sh`):**
   - As soon as the container boots, it automatically executes the `run.sh` script.
   - `run.sh` checks the language. If it's C/C++ or Java, it first attempts to compile the code (e.g. `javac solution.java`).
   - If compilation fails, it writes "COMPILATION ERROR" to `output.txt`.
   - If it succeeds, it feeds the `testcase.txt` into the compiled program using the Linux `time` and `timeout` commands to restrict how long the program can run and to measure memory.
   - Any output generated by the user's code is pushed into `output.txt`.
5. **Evaluating the Verdict (`judge/judge.js`):**
   - The Docker container shuts down and destroys itself automatically.
   - The Node.js Judge Server reads the newly populated `output.txt` and `timeMemory.txt` files on the host machine.
   - It compares `output.txt` against the expected correct output for that test case.
   - It compares the time and memory against the limits set for the problem.
   - It generates the final verdict (e.g., `AC` for Accepted, `WA` for Wrong Answer, `TLE` for Time Limit Exceeded) and sends it back to the React frontend.
   - The temporary folder in `submissions/` is completely deleted to save space.

### B. When You Create a New Problem
When an admin creates a new problem, the flow also utilizes the Judge:
1. The frontend uploads the `testcases.txt` and a `solution.[ext]` file to the Judge Server.
2. The Judge Server temporarily runs the *Author's Solution File* through the exact same Docker process as above.
3. This is done to process the test cases into an array format and verify that the problem is completely solvable without errors before it's officially saved into the MongoDB database.

### Key Files Involved (File-by-File Submission Flow):
Here is the exact journey your code takes across the codebase when you click "Submit":

1. **`client/src/components/problem/Problem.jsx` (Frontend)**
   - Takes your code from the code editor and makes an HTTP POST request to the Judge Server (`/api/evaluate`).
2. **`judge/routes/evaluate.js` (Judge Server Router)**
   - Receives the request.
   - Makes an HTTP GET request to the Spring Boot Server (`/api/problem/{id}`) to fetch the problem's hidden expected outputs from the MongoDB database.
   - Passes the code and expected outputs into the core evaluation engine.
3. **`judge/judge.js` (Judge Core Engine)**
   - Maps over the test cases.
   - Creates a temporary local directory in `judge/submissions/`.
   - Writes the user's code to `solution.[ext]` and the current testcase's input to `testcase.txt`.
   - Constructs and executes the `docker run` command using `shelljs`.
   - Once Docker finishes, it reads the generated `output.txt` and compares it to the database's expected output to determine the final verdict (`AC`, `WA`, `TLE`, etc.).
4. **`judge/docker/run.sh` (The Docker Sandbox)**
   - A shell script that runs completely isolated inside the Alpine Linux container.
   - Compiles the code using `gcc`, `g++`, or `javac`.
   - Runs the compiled binary passing `testcase.txt` to it, while tracking memory and time using Linux's `/usr/bin/time` and `timeout`.
   - Dumps the execution output to `output.txt`.
5. **Back to `client/src/components/problem/Problem.jsx` (Frontend)**
   - Receives the final verdicts back from the Judge Server and displays the Results Table to the user.
   - Immediately makes a final HTTP POST request to the Spring Boot API Server (`/api/submission`) to permanently save the submission record.
6. **`server/src/main/java/com/onlinejudge/controller/SubmissionController.java` (Backend Server)**
   - Receives the final submission record (including the code, language, and final verdict) and saves it permanently into the MongoDB database for the user's history and dashboard charts.

## 6. Resume Point-wise Description
*If you are adding this project to your resume, here is a standard, impactful way to describe it to catch the attention of recruiters and hiring managers:*

**Project Name:** Algorithmic Online Judge Platform
**Tech Stack:** React.js, Node.js, Express, Spring Boot, Java, MongoDB, Docker, Bash

* **Microservices Architecture:** Architected a scalable backend system using a dual-server microservices pattern, separating a Spring Boot (Java) REST API for core data persistence and a Node.js server for intensive execution tasks.
* **Isolated Code Execution Engine:** Engineered a secure, sandboxed code execution environment utilizing Docker and Alpine Linux to safely compile and evaluate untrusted user code submissions (C, C++, Java, Python) in real-time.
* **Automated Evaluation & Resource Limiting:** Developed a robust evaluation engine in Node.js, integrating shell automation and custom Bash scripts to accurately measure process execution time, enforce strict memory limits, and mitigate infinite loop vulnerabilities.
* **Asynchronous System Integration:** Handled complex file I/O operations and asynchronous process management on the host machine to manage concurrent test case evaluations and safely route final verdicts.
* **Database & API Design:** Designed an optimized MongoDB schema to persist complex entities including multi-case test arrays and historical submission metrics, exposed via secure, asynchronous RESTful APIs.
