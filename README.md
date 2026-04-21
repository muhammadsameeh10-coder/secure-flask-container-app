# Secure Containerized Flask Application

This project demonstrates a secure containerized Flask application deployed on AWS using Docker, Amazon ECR, and Amazon ECS (Fargate).

## Objective
To build and deploy a secure Docker container using non-root user configuration and cloud services.

## Technologies Used
- Python (Flask)
- Docker
- AWS ECR
- AWS ECS (Fargate)
- AWS CLI

## Features
- Non-root Docker container
- Secure image storage in ECR
- Cloud deployment using ECS
- Public access via ECS networking

## How to Run Locally
docker build -t secure-flask-app .
docker run -p 5000:5000 secure-flask-app

## Deployment
The application is deployed on AWS ECS using Fargate.

