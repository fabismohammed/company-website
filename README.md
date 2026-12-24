
# Company Landing Page

## 1. Project Overview

Company Landing Page is a professional, responsive company website
developed using HTML5 and CSS3.

The website provides information about the company, its services,
business advantages, and contact details.

The application is containerized using Docker and deployed
automatically using Jenkins CI/CD.

## 2. Technologies Used

- HTML5
- CSS3
- Docker
- Nginx
- Jenkins
- GitHub
- Docker Hub

## 3. Project Structure

company-website/
│
├── index.html
├── style.css
├── Dockerfile
├── Jenkinsfile
└── README.md

### File Description

- index.html: Contains the complete website structure.
- style.css: Contains website styling and responsive design.
- Dockerfile: Defines the Docker image using Nginx.
- Jenkinsfile: Defines the automated CI/CD pipeline.
- README.md: Contains project documentation.

## 4. Application Features

- Professional navigation bar.
- Hero section with a call-to-action button.
- About Us section.
- Three service cards.
- Why Choose Us section.
- Contact information.
- Professional footer.
- Responsive desktop, tablet, and mobile layouts.
- CSS hover effects.

## 5. Docker Configuration

The Dockerfile uses the official Nginx Alpine image.

It copies the website files into:

/usr/share/nginx/html/

The application runs inside the container on port 80.

### Build Docker Image

docker build -t company-website .

### Run Docker Container

docker run -d \
  --name company-website \
  -p 9090:80 \
  company-website

### Access Application

http://localhost:9090

## 6. Docker Hub Configuration

Create a Docker Hub repository.

Example:

dockerhub-username/company-website

The Jenkins pipeline builds the Docker image and pushes it
to the configured Docker Hub repository.

## 7. Jenkins Configuration

Create two Jenkins agents.

### Agent 1: Build Server

Label:

build-server

Responsibilities:

- Checkout GitHub source code.
- Build Docker image.
- Login to Docker Hub.
- Push Docker image to Docker Hub.

### Agent 2: Deployment Server

Label:

deploy-server

Responsibilities:

- Login to Docker Hub.
- Pull Docker image.
- Stop previous application container.
- Remove previous application container.
- Start the new application container.
- Verify application deployment.

All deployment stages execute on deploy-server.

## 8. Jenkins Credentials

Create a Jenkins credential:

Kind: Username with password

Username: Your Docker Hub username

Password: Your Docker Hub access token

ID:

dockerhub-credentials

The Jenkinsfile references this credential using:

DOCKERHUB_CREDENTIAL_ID

Never store passwords or access tokens directly in the Jenkinsfile.

## 9. Jenkins Pipeline Process

The pipeline performs these operations:

1. Checkout source code from GitHub.
2. Build Docker image on build-server.
3. Login to Docker Hub using Jenkins credentials.
4. Push the Docker image to Docker Hub.
5. Pull the image on deploy-server.
6. Stop the previous application container.
7. Remove the previous application container.
8. Run the new container.
9. Verify that the application is accessible.

## 10. Deployment Configuration

The application is deployed using:

Host port: 9090

Container port: 80

Container name:

company-website

Access the deployed application using:

http://DEPLOY_SERVER_IP:9090

Replace DEPLOY_SERVER_IP with the actual deployment server IP address.

## 11. Jenkins Agent Requirements

Both agents require:

- Docker CLI installed.
- Access to their respective Docker daemon.
- Correct Jenkins agent labels.
- Required permissions to execute Docker commands.

The deployment agent also requires curl.

The deployment server must allow inbound connections on port 9090.

## 12. CI/CD Architecture

GitHub
   |
   v
Jenkins
   |
   v
Build Server
   |
   v
Docker Build
   |
   v
Docker Hub
   |
   v
Deployment Server
   |
   v
Docker Pull
   |
   v
Docker Run
   |
   v
Application Available on Port 9090

## 13. Expected Result

After successful Jenkins execution:

- Docker image is available in Docker Hub.
- New application container runs on deploy-server.
- Previous application container is replaced.
- Application responds successfully on port 9090.

Application URL:

http://DEPLOY_SERVER_IP:9090

## 14. Conclusion

This project demonstrates a complete CI/CD workflow using
GitHub, Jenkins, Docker, Docker Hub, and Nginx.

The build and deployment processes are separated across
two Jenkins agents, providing a simple and maintainable
container deployment architecture.
