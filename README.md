# MultiEnv Ticket Management System_ test tapas

A full-stack application using Flask for both frontend and backend services, demonstrating environment-specific ticket management.

## Project Structure

```
multienv/
├── docker-compose.yml
├── backend/
│   ├── dev/
│   │   ├── app.py
│   │   ├── requirements.txt
│   │   ├── Dockerfile
│   │   └── .env
│   └── prod/
│       ├── app.py
│       ├── requirements.txt
│       ├── Dockerfile
│       └── .env
└── frontend/
    ├── app.py
    ├── requirements.txt
    ├── Dockerfile
    └── .env
```

## Environment Configuration

### Backend Development Environment (.env)
```
PORT=3001
MONGO_URI=your_dev_mongodb_uri
```

### Backend Production Environment (.env)
```
PORT=3002
MONGO_URI=your_prod_mongodb_uri
```



### Requirements
```
flask==2.0.1
flask-cors==3.0.10
python-dotenv==0.19.0
pymongo==3.12.0
requests==2.26.0
```



### Using Docker Compose
```bash
docker-compose up
```

## Accessing the Application

- Frontend: http://localhost:3000/
- Development Environment: http://localhost:3001/dev
- Production Environment: http://localhost:3002/prod



## Security Considerations

- Never commit `.env` files to version control
- Use different MongoDB databases for dev and prod
- Implement proper authentication
- Use secure headers



---------------------
Problem Statement
You are provided with a multi-environment ticket management application that needs to be deployed on your local computer. The application consists of two Flask services: development backend, production backend, and a frontend service (React) that interacts with both environments.

Task Overview
Your task is to:

Create necessary Docker configurations for each service

Deploy the entire application locally

Ensure proper communication between all services

Document your deployment process

Demonstrate working application in VIVA

Requirements
1. Infrastructure Setup (8 marks)
Launch appropriate EC2 instance (or use local environment)

Configure security groups (if using EC2)

Setup necessary networking components

Document environment specifications

2. Docker Configuration (12 marks)
Create Dockerfile for backend development environment 

Create Dockerfile for backend production environment 

Create Dockerfile for frontend service 

Create docker-compose.yml file 

Ensure proper environment variable configuration

3. Application Deployment (15 marks)
Install required tools (Docker, Docker Compose) 

Deploy application using Docker Compose 

Ensure all services are running correctly 

Verify connectivity between services 

4. Documentation & Testing (10 marks)
Document deployment steps 

Provide testing evidence with screenshots 

List any assumptions made 

Document access URLs and ports 

5. VIVA Assessment (5 marks)
Demonstrate running application 

Explain Docker configurations and deployment process 

Answer questions about troubleshooting and modifications 

Application Structure
multiEnv/
├── docker-compose.yml
├── backend/
│   ├── dev/
│   │   ├── app.py
│   │   ├── requirements.txt
│   │   ├── Dockerfile
│   │   └── .env
│   └── prod/
│       ├── app.py
│       ├── requirements.txt
│       ├── Dockerfile
│       └── .env
└── frontend/
    ├── src/
    ├── public/
    ├── Dockerfile
    └── package.json


Marking Criteria
Infrastructure Setup (8 marks)
EC2 Instance setup with appropriate size OR local environment configuration 

Security group configuration OR local network setup 

Network configuration and documentation 

Docker Configuration (12 marks)
Backend development Dockerfile with proper configuration 

Backend production Dockerfile with proper configuration

Frontend Dockerfile with optimized build process 

Docker Compose configuration with proper service definitions 

Application Deployment (15 marks)
Successful installation and configuration of required tools 

Successful application deployment with all services running 

Proper service connectivity and inter-service communication 

Error handling, logging, and troubleshooting evidence 

Documentation & Testing (10 marks)
Comprehensive deployment documentation with clear steps 

Testing evidence with screenshots of running services

Clear documentation of assumptions and limitations 

Complete access information including URLs and ports 

VIVA Assessment (5 marks)
Live demonstration of fully functional application 

Clear explanation of Docker configurations and deployment choices 

Ability to answer questions about troubleshooting and potential modifications


Deliverables

1. Technical Files
All Docker configuration files (Dockerfiles for all services)

docker-compose.yml with proper service definitions

Environment configuration files

2. Documentation Package
Deployment Guide including:

Environment setup steps (EC2 )

Security group configurations (if applicable)

Docker installation and configuration

Step-by-step deployment commands

Testing procedures and verification steps

Access URLs and port configurations

3. Evidence Package
Screenshots of:

Running Docker containers (docker ps)

Application access on all endpoints

EC2 configuration (if used)

Service logs demonstrating proper functionality

Network connectivity tests

Important Notes
Port Configuration
The application uses the following ports:

Frontend: 3000

Development Backend: 3001

Production Backend: 3002

Required URLs after deployment:
Development Environment: http://[IP]:3000/dev

Production Environment: http://[IP]:3000/prod

Frontend Dashboard: http://[IP]:300

Evaluation Guidelines
Full Marks Criteria
All services running successfully in containers

Frontend successfully connects to both backend environments

Application accessible via configured URLs

All environment variables properly set

Complete and clear documentation

Successful live demonstration in VIVA

Success Criteria
Minimum Passing Requirements
At least 2 out of 3 services running in containers

Basic documentation of deployment process

Evidence of deployment attempts with troubleshooting notes

Excellence Criteria
All services running in containers with proper networking

Frontend successfully connecting to both backend environments

Application accessible via all required URLs

Comprehensive documentation with troubleshooting guides

Clear demonstration of understanding during VIVA

Proper error handling and logging implementation

Submission Guidelines
Repository Submission
Create a public GitHub repository for your project

Repository name format: multienv-deployment-[Name]

Push all project files to the repository following the specified directory structure

Include a comprehensive README.md with:

Quick start instructions

Prerequisites and dependencies

Step-by-step deployment guide

Troubleshooting section

Screenshots and evidence

Final Submission Process
Complete your repository with all files and documentation

Create a text file named submission-info.txt in the submission/ folder containing:

Student Name: [Your Full Name]

Repository URL: [Your GitHub Repository Link]

Deployment Status: [Working/Partial/Issues]

Access URLs:

- Development: http://[IP]:3000/dev

- Production: http://[IP]:3000/prod

- Frontend: http://[IP]:3000

Date of Submission: [DD-MM-YYYY]


Submit the submission-info.txt file through the designated submission link provided by instructor

Ensure repository is public and accessible for evaluation


Time Management Recommendations
Infrastructure Setup: 10 minutes

Docker Configuration: 20 minutes

Application Deployment: 20 minutes

Testing & Verification: 5 minutes

Documentation: 5 minutes

Note: Prioritize getting a working deployment over perfect documentation. A partially documented working application scores higher than a perfectly documented non-working application.


