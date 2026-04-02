# Customer Churn Prediction API (AWS Deployment)

## Project Overview
This project demonstrates an end-to-end Machine Learning workflow, from data analysis and model training to deploying a production-ready API on AWS.

The system predicts customer churn and exposes predictions through a scalable REST API.

---

## Related Repositories
This project is part of a broader portfolio built in sequential stages.

- **Model Development Repository:** [`customer-churn-ml-v1`](https://github.com/ImmaniTr/customer-churn-ml-v1.git)  
  This repository contains the data cleaning, exploratory data analysis, feature preparation, model training, model comparison, and final model selection process.

- **Local API Repository:** [`customer-churn-ml-api-v1`](https://github.com/ImmaniTr/customer-churn-ml-api-v1.git)  
  This repository focuses on exposing the trained churn model through a local API before moving to cloud deployment.

This repository represents the next stage of the project: **containerization and AWS deployment**.


---

## Key Skills Demonstrated
- Machine Learning (classification, imbalance handling)
- API development with FastAPI
- Docker containerization
- AWS cloud deployment (ECR, ECS Fargate)
- Basic MLOps practices

---

## Model Summary
- Dataset: Telco Customer Churn
- Models tested:
  - Logistic Regression
  - Random Forest
- Final model: **Balanced Random Forest**
- Business impact:
  - Improved recall for churn detection
  - Better identification of at-risk customers

---

## API Implementation
- Framework: FastAPI
- Endpoints:
  - GET /
  - POST /predict
- Input: Customer data (JSON)
- Output: Churn prediction

---

## Containerization
```bash
docker build -t churn-api .
docker run -p 8000:8000 churn-api
```

---

## AWS Architecture
- Amazon ECR → Docker image storage
- Amazon ECS Fargate → Container execution
- IAM Roles → Permissions management
- VPC + Security Groups → Networking

---

## Deployment Workflow
1. Train model
2. Build API
3. Dockerize application
4. Push image to ECR
5. Create ECS cluster
6. Define task definition
7. Deploy service

---

## Live API
Swagger UI available at:
http://44.200.113.163:8000/docs

---

## Deployment Evidence

### 🔹 API Documentation
The interactive Swagger UI showing available endpoints and schema validation.
![API Docs](img/api_docs.png)

### 🔹 Prediction Endpoint
Example of the `/predict` endpoint with request body structure for inference.
![Predict Endpoint](img/predict_endpoint.png)

### 🔹 ECS Cluster
Overview of the ECS cluster running the service in AWS.
![ECS Cluster](img/ecs_cluster.png)

### 🔹 ECS Task Running
Active task showing the container running successfully in Fargate.
![ECS Task](img/ecs_task_running.png)

### 🔹 ECR Repository
Docker image stored in Amazon ECR used for deployment.
![ECR](img/ecr_repository.png)

### 🔹 Security Group
Network configuration allowing external access to the API (port 8000).
![Security Group](img/security_group.png)

---

## Future Improvements
- Load Balancer (ALB)
- Auto-scaling
- Monitoring with CloudWatch
- CI/CD with GitHub Actions

---

## Author
Immani Trejo
Data Science | Machine Learning | IT Background

Experience in data analysis, applied statistics, machine learning, and cloud-based deployment.

---

## 📌 Recruiter Note
This project showcases the ability to take a Machine Learning model from development to deployment using modern cloud and container technologies. It connects data science work, API development, Docker packaging, and AWS infrastructure into a single end-to-end workflow.


