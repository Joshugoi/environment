# Capstone 2: Hair Salon Appointment Scheduler: CI/CD on AWS 

<h2>Project Overview</h2>
This project involved the completion, testing, and full CI/CD pipeline implementation for an existing Python/Django hair salon appointment scheduler application. The primary goal was to establish a robust, scalable, and fully containerized deployment on Amazon Web Services (AWS).

## Architecture Diagram

<img width="1215" height="591" alt="architecture diagram" src="https://github.com/user-attachments/assets/215a48bc-ef17-4f5e-8892-17d8d98e49ca" />

### Image description

The developer makes updates to application code using an AWS supported IDE. They then push the code changes to a Git repository. This initiates a new CI/CD pipeline in AWS CodePipeline, which uses AWS CodeBuild to run unit tests and build the container image for the project. The image is pushed to Amazon ECR. After the image is pushed to Amazon ECR, the final step in the CI/CD pipeline deploys the project to the Amazon EKS cluster. The application frontend runs on containers, and the application is backed by two database services: Amazon Relational Database Service (Amazon RDS) and Amazon DynamoDB.

## Key Technologies Stack ⚙️

| Component | Technology |
| :--- | :--- |
| **Platform** | AWS (Amazon Web Services) |
| **Application** | Python 3, Django |
| **Containerization** | Docker, Amazon ECR |
| **Orchestration** | Amazon EKS (Kubernetes) |
| **CI/CD Pipeline** | AWS CodePipeline, AWS CodeBuild |
| **Networking** | Application Load Balancer (ALB) |


## Key Achievements & Responsibilities
- Code Completion & Quality: Finalized application features and integrated unit testing to ensure code reliability.

- Containerization: Developed Dockerfiles and pushed standardized images to Amazon ECR.

- CI/CD Implementation: Established a fully automated pipeline using AWS CodePipeline and AWS CodeBuild for continuous integration and deployment.

- Orchestration & Scaling: Deployed and managed the application as a scalable service on an Amazon EKS cluster, fronted by an Application Load Balancer (ALB).

- Operational Readiness: Implemented practices for deploying updates, addressing application issues, and executing rollback strategies.


## Real-World Usage Scenario
The application provides a seamless, 24/7 self-service booking experience for customers:

1. Browse & Select: Customers view services, check stylist availability, and select desired time slots.

2. Book & Confirm: After booking, the customer receives immediate confirmation via email/SMS.

3. Manage: Customers can view, reschedule, or cancel upcoming appointments directly through the platform.

This automation enhances the customer experience and eliminates the need for manual scheduling and phone calls for the salon staff.

## 📸 Project Screenshots (Proof of Deployment)

### 1. Source & Artifact Management

AWS CodeCommit Repository - A view of the AWS CodeCommit repository, showing the organized codebase, including the Dockerfile for containerization and the manifests directory containing Kubernetes YAML configurations.

<img width="1512" height="982" alt="Screenshot 2025-09-26 at 11 57 38 AM" src="https://github.com/user-attachments/assets/ae4f1b70-e563-42ad-ba9a-147891dc0370" />

---

Amazon ECR Repositories - The Amazon ECR private registry, confirming that the standardized Docker image (containers-image-repository) is ready for deployment.

<img width="1512" height="982" alt="Screenshot 2025-09-26 at 11 59 31 AM" src="https://github.com/user-attachments/assets/c6f75d22-3f21-4cfa-8021-7bc7201d13f3" />

---

Amazon ECR Image Tags - A look inside the ECR repository, showing the version-controlled images with their unique tags, pushed automatically by the CI/CD pipeline.

<img width="1512" height="982" alt="Screenshot 2025-09-26 at 11 59 36 AM" src="https://github.com/user-attachments/assets/31d10088-24e9-4a0e-94a2-f7d9fc58d256" />

---

### 2. CI/CD Pipeline Automation

AWS CodePipeline - The primary visualization of the automated CI/CD pipeline (Source → UnitTest → BuildImage → DeployPods) in AWS CodePipeline, demonstrating the sequential flow where the BuildImage stage is currently running. The fully successful pipeline view, indicating that the application code has been pulled, tested, containerized, and deployed to the EKS cluster without failure.

<img width="1512" height="982" alt="Screenshot 2025-09-26 at 11 57 20 AM" src="https://github.com/user-attachments/assets/32b46e6e-3c81-4b4f-8506-160fda8908fc" />

---

AWS CodeBuild Projects - The AWS CodeBuild console, confirming the successful execution of individual build projects responsible for running tests (UnitTest), creating the Docker image (BuildImage), and pushing the final deployment to Kubernetes (DeployPods).

<img width="1512" height="982" alt="Screenshot 2025-09-26 at 11 58 35 AM" src="https://github.com/user-attachments/assets/3e2ce2a3-8ead-4d5b-897d-9e3f8cf526a0" />

---

### 3. Kubernetes Orchestration

Amazon EKS Cluster - The Amazon EKS console, confirming the active status and health of the eks-cluster. This cluster serves as the resilient, scalable environment hosting the Django application.

<img width="1512" height="982" alt="Screenshot 2025-09-26 at 11 59 52 AM" src="https://github.com/user-attachments/assets/63132a3f-40b6-49ef-a5f1-b61baf920837" />

## 🧠 Lessons Learned & Challenges
This project highlighted the complexities of managing modern, containerized deployments.

📈 Lessons Learned
- EKS/Kubernetes Fundamentals: Gained critical hands-on experience writing and troubleshooting Kubernetes manifest files (Deployments, Services, Ingress) for a production environment.

- Immutable Infrastructure: Reinforced the importance of using Docker and ECR to ensure the environment packaged and deployed by CodeBuild is identical to the one running in EKS.

- Pipeline Efficiency: Learned to optimize CodeBuild stages to reduce build times, focusing on effective caching of dependencies.

🚧 Challenges Faced
- EKS Ingress/ALB Integration: The most significant challenge was correctly configuring the Application Load Balancer (ALB) Ingress Controller within EKS to route external traffic to the correct service ports and paths, requiring detailed study of Kubernetes annotations.

 - Database Connectivity: Ensuring consistent and secure connection between the EKS Pods and the external Amazon RDS database instances (mentioned in architecture) required careful configuration of VPC security groups and EKS network policies.

 - Rollback Strategy: Initially, rollbacks were manual. Implementing automated rollback triggers within CodePipeline based on deployment health checks proved complex but essential for a truly resilient pipeline.







