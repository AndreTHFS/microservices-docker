# Microservices Architecture with Docker

This project demonstrates a simple microservices architecture using Docker and Docker Compose.

## 📦 Services

- Gateway
- User Service
- Order Service

Each service runs in its own container using official Docker images.

## 🚀 Technologies Used

- Docker
- Docker Compose
- Nginx (official image)

## 🏗 Project Structure

microservices-docker/
│
├── docker-compose.yml
├── gateway/
├── user-service/
└── order-service/


## ▶️ How to Run

1. Clone the repository:

git clone https://github.com/your-username/microservices-docker.git


2. Navigate to the project folder:

cd microservices-docker

3. Run the containers:

docker compose up --build


## 🌐 Access

- Gateway → http://localhost:8080
- User Service → http://localhost:8081
- Order Service → http://localhost:8082

## 🧠 Purpose

This project was created to demonstrate:

- Containerization
- Service isolation
- Basic orchestration with Docker Compose
