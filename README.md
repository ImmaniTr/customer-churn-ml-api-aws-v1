# Customer Churn Prediction API - Initial AWS Deployment v1

## Project Overview

This repository represents the third stage of a multi-stage end-to-end Machine Learning project focused on customer churn prediction.

The objective of this phase is to:
- Containerize the machine learning API
- Deploy the service on AWS
- Create a scalable cloud-based inference service
- Introduce deployment-oriented MLOps practices

This repository demonstrates the transition from a local machine learning API into a cloud-deployed inference service using Docker and AWS infrastructure.

---

# Project Ecosystem

This repository is part of a complete Machine Learning deployment workflow.

## Repository Flow

| Stage | Repository | Purpose |
|---|---|---|
| 1 | [customer-churn-ml-v1](https://github.com/ImmaniTr/customer-churn-ml-v1) | Data analysis, preprocessing, modeling and evaluation |
| 2 | [customer-churn-ml-api-v1](https://github.com/ImmaniTr/customer-churn-ml-api-v1) | Local FastAPI implementation for real-time predictions |
| 3 | [customer-churn-ml-api-aws-v1](https://github.com/ImmaniTr/customer-churn-ml-api-aws-v1) | Initial AWS deployment using Docker and ECS |
| 4 | [customer-churn-aws-deployment-v1](https://github.com/ImmaniTr/customer-churn-aws-deployment-v1) | Production-oriented deployment with ALB, monitoring and CI/CD |

---

# Project Evolution

This repository introduces the first cloud deployment stage of the project.

The project later evolved into:
- Application Load Balancer integration
- CloudWatch monitoring
- CI/CD automation with GitHub Actions
- More production-oriented deployment workflows

---

## Relationship with Previous Repositories

### Modeling Repository
[customer-churn-ml-v1](https://github.com/ImmaniTr/customer-churn-ml-v1)

Includes:
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Model Training
- Model Evaluation
- Final Pipeline Packaging

### API Repository
[customer-churn-ml-api-v1](https://github.com/ImmaniTr/customer-churn-ml-api-v1)

Includes:
- FastAPI implementation
- Local inference service
- Structured JSON validation
- Swagger documentation
- Real-time prediction endpoints

This repository extends those previous stages into AWS cloud deployment.

---

## Key Skills Demonstrated

- Machine Learning deployment
- API development with FastAPI
- Docker containerization
- AWS cloud deployment
- Amazon ECS Fargate
- Amazon ECR
- Basic MLOps workflows

---

## Model Summary

### Dataset
Telco Customer Churn Dataset

### Models Evaluated
- Logistic Regression
- Random Forest

### Final Selected Model
**Balanced Random Forest**

### Business Impact
- Improved churn recall
- Better identification of at-risk customers
- More retention-oriented predictions

---

## API Implementation

### Framework
FastAPI

### Available Endpoints
- `GET /`
- `POST /predict`

### Input
Structured customer data (JSON)

### Output
Churn prediction and probability.

---

## Containerization

Docker was used to package the API and machine learning pipeline into a portable deployment artifact.

### Build Image

```bash
docker build -t churn-api .
```

### Run Container

```bash
docker run -p 8000:8000 churn-api
```

---

## AWS Architecture

This repository introduces the first AWS deployment layer of the project.

### AWS Services Used

- Amazon ECR → Docker image storage
- Amazon ECS Fargate → Container execution
- IAM Roles → Permissions management
- VPC + Security Groups → Networking

---

## Deployment Workflow

1. Train model
2. Build FastAPI service
3. Dockerize application
4. Push image to Amazon ECR
5. Create ECS cluster
6. Configure task definition
7. Deploy ECS service

---

## Live API

### Swagger Documentation

```bash
http://44.200.113.163:8000/docs
```

---

## Deployment Evidence

### API Documentation
Interactive Swagger UI showing endpoint testing and schema validation.

![API Docs](img/api_docs.png)

---

### Prediction Endpoint
Example request structure used for real-time inference.

![Predict Endpoint](img/predict_endpoint.png)

---

### ECS Cluster
Overview of the ECS cluster running the service.

![ECS Cluster](img/ecs_cluster.png)

---

### ECS Task Running
Active ECS Fargate task executing the API container.

![ECS Task](img/ecs_task_running.png)

---

### Amazon ECR Repository
Docker image registry used for deployment.

![ECR](img/ecr_repository.png)

---

### Security Group Configuration
Networking configuration allowing external access to the API.

![Security Group](img/security_group.png)

---

## Implemented Extensions

The project later evolved into a more production-oriented deployment architecture through:

[customer-churn-aws-deployment-v1](https://github.com/ImmaniTr/customer-churn-aws-deployment-v1)

Implemented additions:
- Application Load Balancer
- CloudWatch monitoring
- CI/CD with GitHub Actions
- Improved deployment architecture

---

## Technologies Used

- Python
- FastAPI
- Scikit-learn
- Docker
- Amazon ECS Fargate
- Amazon ECR
- AWS IAM
- AWS VPC

---

## Key Insight

This repository demonstrates the transition from:

**Local Machine Learning API → Cloud-Deployed ML Service**

It introduces:
- containerization
- cloud deployment
- scalable inference services
- infrastructure-oriented machine learning workflows

---

## Author

**Immani Trejo**  
Data Science | Machine Learning | Cloud Deployment

Background in:
- IT consulting
- machine learning
- cloud deployment
- infrastructure management
- end-to-end ML workflows

---

## Recruiter Note

This repository demonstrates the first cloud deployment stage of an end-to-end Machine Learning project.

It showcases the ability to:
- package machine learning services with Docker
- deploy inference APIs on AWS
- work with ECS Fargate and Amazon ECR
- transition from local experimentation into cloud infrastructure

This repository represents the bridge between:
- machine learning experimentation
- API serving
- cloud deployment
- production-oriented machine learning engineering
