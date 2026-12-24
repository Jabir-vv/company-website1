
# Company Landing Page

## 1. Project Overview

Company Landing Page is a modern, professional and responsive
company website developed using HTML5 and CSS3.

The project demonstrates a complete static website deployment
using Docker, Nginx, Jenkins and Docker Hub.

The application uses a simple frontend architecture without
React, Angular, Vue, backend services or databases.

## 2. Website Features

The website includes:

1. Professional navigation bar.
2. Hero section with heading and call-to-action.
3. About Us section.
4. Three service cards.
5. Why Choose Us section.
6. Contact information section.
7. Professional footer.

### Design Features

- Modern corporate design.
- Responsive desktop, tablet and mobile layouts.
- Professional typography.
- Navy blue, white and teal color combination.
- CSS hover effects.
- Smooth scrolling.
- Responsive CSS media queries.

## 3. Project Structure

company-website/
│
├── index.html
├── style.css
├── Dockerfile
├── Jenkinsfile
└── README.md

### File Description

**index.html**

Contains the complete HTML5 website structure and
all website sections.

**style.css**

Contains website styling, colors, layouts, hover
effects and responsive media queries.

**Dockerfile**

Defines the Docker image using the official Nginx
Alpine image.

**Jenkinsfile**

Contains the Jenkins Declarative Pipeline for
automated Docker image building and deployment.

**README.md**

Contains project documentation and deployment
instructions.

## 4. Technologies Used

- HTML5
- CSS3
- Docker
- Docker Hub
- Nginx
- Jenkins
- GitHub
- Linux

## 5. Run the Website Locally

Clone the repository:

git clone GITHUB_REPOSITORY_URL

Navigate to the project directory:

cd company-website

Open index.html in your browser.

Alternatively, use a local development server.

## 6. Docker Configuration

The Dockerfile uses the official Nginx Alpine image.

It copies:

- index.html
- style.css

Into the Nginx directory:

/usr/share/nginx/html/

The application runs inside the container on port 80.

### Build Docker Image

docker build -t company-website .

### Run Docker Container

docker run -d \
  --name company-website \
  -p 9090:80 \
  company-website

### Verify Application

Open:

http://localhost:9090

To check the running container:

docker ps

To view container logs:

docker logs company-website

To stop the container:

docker stop company-website

## 7. Docker Hub Configuration

Create a repository on Docker Hub.

Example repository:

company-website

The Jenkins pipeline builds and pushes two tags:

- Build-number tag
- latest tag

Example:

mydockeraccount/company-website:1

mydockeraccount/company-website:latest

## 8. Jenkins Configuration

The Jenkins pipeline uses two dedicated agents.

### Build Agent

Agent label:

build-server

Required software:

- Git
- Docker Engine or Docker CLI with Docker daemon access

Responsibilities:

1. Fetch source code from GitHub.
2. Build Docker image.
3. Login to Docker Hub.
4. Push Docker image to Docker Hub.

### Deployment Agent

Agent label:

deploy-server

Required software:

- Docker Engine
- Docker CLI
- curl

Responsibilities:

1. Login to Docker Hub.
2. Pull Docker image.
3. Stop previous application container.
4. Remove previous application container.
5. Run new application container.
6. Verify application deployment.

The Jenkins controller only orchestrates the pipeline.
It does not build or deploy the application.

## 9. Jenkins Credentials Configuration

Navigate to:

Jenkins Dashboard
-> Manage Jenkins
-> Credentials
-> System
-> Global credentials
-> Add Credentials

Configure:

Kind: Username with password

Username: Your Docker Hub username

Password: Your Docker Hub access token

ID: dockerhub-credentials

Save the credentials.

Use this credential ID in the Jenkinsfile.

Never hardcode passwords or access tokens.

## 10. Replace Jenkinsfile Placeholders

Before running the pipeline, replace these four
placeholder values in the Jenkinsfile.

### 1. DOCKERHUB_USERNAME

Replace with your Docker Hub username.

Example:

DOCKERHUB_USERNAME = 'mydockeraccount'

### 2. DOCKERHUB_REPOSITORY

Replace with your Docker Hub repository name.

Example:

DOCKERHUB_REPOSITORY = 'company-website'

### 3. DOCKERHUB_CREDENTIAL_ID

Replace with the Jenkins credential ID created
in the credentials section.

Example:

DOCKERHUB_CREDENTIAL_ID = 'dockerhub-credentials'

### 4. GITHUB_REPOSITORY_URL

Replace with your GitHub repository HTTPS URL.

Example:

GITHUB_REPOSITORY_URL =
'https://github.com/username/company-website.git'

Ensure the repository contains the five project files
and the main branch exists.

## 11. Jenkins Pipeline Setup

1. Open Jenkins Dashboard.
2. Select New Item.
3. Enter a job name.
4. Select Pipeline.
5. Click OK.
6. Configure the pipeline to load the Jenkinsfile
   from the GitHub repository.
7. Select the main branch.
8. Save the configuration.
9. Click Build Now.

Ensure Jenkins has access to the GitHub repository.
For a private repository, configure GitHub credentials
in Jenkins.

## 12. Jenkins Pipeline Stages

### Stage 1: Build and Push Docker Image

Runs on:

build-server

Operations:

- Git checkout.
- Docker image build.
- Docker image tagging.
- Docker Hub authentication.
- Docker image push.

### Stage 2: Deploy Application

Runs on:

deploy-server

Operations:

- Docker Hub authentication.
- Pull Docker image.
- Stop previous container.
- Remove previous container.
- Run new container.
- Verify application availability.

## 13. Application Deployment

The new container runs with this port mapping:

9090:80

Host port: 9090

Container port: 80

Application URL:

http://DEPLOY_SERVER_IP:9090

Replace DEPLOY_SERVER_IP with the actual
IP address of the deployment server.

## 14. Important Requirements

- Both Jenkins agents must be online.
- Agent labels must be configured correctly.
- Docker must be installed on both agents.
- Jenkins agent users must have permission to
  execute Docker commands.
- The deployment server must have internet access
  to pull images from Docker Hub.
- Port 9090 must be allowed in the server firewall.
- Jenkins credentials must be configured correctly.
- The deployment agent must have curl installed.
- The GitHub repository must be accessible.
- No SSH deployment is required.

## 15. Expected Result

After successful pipeline execution:

1. Source code is fetched from GitHub.
2. Docker image is built on build-server.
3. Image is pushed to Docker Hub.
4. Image is pulled on deploy-server.
5. Previous application container is removed.
6. New application container starts.
7. Deployment verification succeeds.

The company website becomes accessible at:

http://DEPLOY_SERVER_IP:9090

## 16. Conclusion

This project demonstrates a complete static website
development and automated deployment workflow.

HTML5 and CSS3 are used for frontend development.

Docker and Nginx are used for application packaging
and web hosting.

Jenkins Declarative Pipeline automates the CI/CD
process using two separate agents.

The build server handles image creation and publishing,
while the deployment server handles application deployment.

This architecture keeps application build and deployment
workloads off the Jenkins controller.
