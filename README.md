# ReactTodoUIMonoliths
Dockerized React Todo Frontend deployed using Nginx with multi-stage Docker build and pushed to DockerHub.
🚀 React Todo Frontend – Dockerized Deployment
📌 Project Overview

This project contains the frontend UI of a Todo Application built using ReactJS.
The application has been containerized using Docker (Multi-Stage Build) and deployed using Nginx as a production web server.

This setup demonstrates a production-ready DevOps workflow.

🛠️ Technologies Used

ReactJS
Docker
Nginx
DockerHub
WSL2 (Ubuntu)
Node 18 Alpine

📂 Project Architecture
React Source Code
        ↓
Docker Multi-Stage Build
        ↓
Production Build (npm run build)
        ↓
Nginx Container
        ↓
Browser (localhost:8900)

⚙️ Step-by-Step Implementation (A to Z)
1️⃣ Clone Repository
git clone https://github.com/devopsinsiders/ReactTodoUIMonolith.git
cd ReactTodoUIMonolith

2️⃣ Create Dockerfile (Multi-Stage)
# Stage 1: Build React app
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Stage 2: Serve with Nginx
FROM nginx:alpine
RUN rm -rf /usr/share/nginx/html/*
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]

3️⃣ Create .dockerignore
node_modules
.git
Dockerfile
README.md

4️⃣ Build Docker Image
docker build -t todo-frontendui .

5️⃣ Run Docker Container
docker run -d -p 8900:80 --name todo-frontendui todo-frontendui


Access the application in your browser:
http://localhost:8900

6️⃣ Verify Container
docker ps
docker logs todo-frontendui

7️⃣ Tag Image for DockerHub
docker tag todo-frontendui pradum9754/todo-frontendui:v1

8️⃣ Push to DockerHub
docker login
docker push pradum9754/todo-frontendui:v1

DockerHub Repository:
https://github.com/Pradum9754/React-Todo-Frontend-Dockerized-Deployment

🧠 What This Demonstrates
Multi-stage Docker build
Production-ready React deployment
Static file serving via Nginx
Docker image versioning
DockerHub integration
Container lifecycle management

🏁 Conclusion

This project demonstrates how to containerize and deploy a React frontend application using Docker and Nginx following production best practices.
