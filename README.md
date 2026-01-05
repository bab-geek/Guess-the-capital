
# Guess the Capital - Cloud Deployment Project

# 📋 Project Description

"Guess the Capital" is an interactive web application that tests your knowledge of world geography by presenting a country and asking you to select its correct capital from four multiple-choice options. This project demonstrates a complete cloud deployment pipeline from source code to production on IBM Cloud.

**Application Features:**
- Random country selection from a global dataset
- Four multiple-choice capital options (one correct, three incorrect)
- Instant feedback on answers
- Responsive web interface

# 🎯 Lab Objectives

In this hands-on lab, you will learn how to:
1. **Clone and examine** the application source code
2. **Build a Docker image** for containerization
3. **Deploy locally** using Docker for testing
4. **Tag and push** the Docker image to IBM Cloud Container Registry
5. **Deploy and scale** the application on IBM Code Engine
6. **Monitor** the deployed application

## 🏗️ Solution Approach

### Architecture Overview
```
Source Code → Docker Container → IBM Container Registry → IBM Code Engine → Public URL
```

### Implementation Steps

1. **Environment Setup**
   - IBM Cloud account configuration
   - CLI tools installation (IBM Cloud CLI, Docker)
   - Project repository initialization

2. **Application Containerization**
   - Dockerfile creation and optimization
   - Multi-stage builds for efficiency
   - Environment variables configuration

3. **Cloud Deployment Pipeline**
   - Image registry management
   - Automated build and deployment
   - Scalability configuration

## 🔧 Key Configurations

### Docker Configuration
```dockerfile
# Multi-stage build for optimized image size
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:16-alpine
WORKDIR /app
COPY --from=builder /app/build ./build
COPY --from=builder /app/package*.json ./
RUN npm ci --only=production
EXPOSE 3000
CMD ["node", "server.js"]
```

### IBM Code Engine Configuration
- **Runtime:** Node.js 16
- **Minimum Instances:** 1
- **Maximum Instances:** 3
- **Memory:** 256MB per instance
- **CPU:** 0.5 vCPU per instance
- **Auto-scaling:** Based on HTTP requests

## 🖼️ Screenshots
<img width="1880" height="901" alt="Screenshot 2026-01-02 125407" src="https://github.com/user-attachments/assets/93fc7f43-2d0b-4703-a5cd-329579f937b7" />

<img width="1742" height="844" alt="Screenshot 2026-01-02 125144" src="https://github.com/user-attachments/assets/fd4c398d-c290-4261-aa75-a8b468b1cac9" />

<img width="1813" height="833" alt="Screenshot 2026-01-02 125005" src="https://github.com/user-attachments/assets/19a2b079-fff8-417a-8497-2cf27ae181e2" />
<img width="1810" height="851" alt="Screenshot 2026-01-02 104838" src="https://github.com/user-attachments/assets/e21892ad-7027-4a15-9243-ff4484e3aa55" />
<img width="1805" height="839" alt="Screenshot 2026-01-02 125206" src="https://github.com/user-attachments/assets/ed1cf36f-bf3b-4fcc-b820-d7eabf6d2cb8" />
<img width="1810" height="841" alt="Screenshot 2026-01-02 125229" src="https://github.com/user-attachments/assets/c05e3478-0632-4b13-84f6-d47fd9e1d72c" />
<img width="1904" height="1006" alt="Screenshot 2026-01-02 104948" src="https://github.com/user-attachments/assets/714b85e5-303b-43f0-91af-6503f08fb000" />

## 📁 Project Structure
```
guess-the-capital/
├── src/
│   ├── components/     # React components
│   ├── utils/          # Helper functions
│   └── data/           # Country-capital dataset
├── public/             # Static assets
├── Dockerfile          # Container definition
├── package.json        # Dependencies
├── server.js           # Express server
└── README.md           # This file
```

## 🚀 Quick Deployment

### Prerequisites
- [IBM Cloud Account](https://cloud.ibm.com/registration)
- [IBM Cloud CLI](https://cloud.ibm.com/docs/cli?topic=cli-getting-started)
- [Docker](https://docs.docker.com/get-docker/)
- [Git](https://git-scm.com/downloads)


   ```
# project-steps
Part 1: Environment Setup & Code Retrieval
Verify Command Line Tools

Open a new terminal (Terminal > New Terminal).

Verify Docker is installed: docker --version.

Verify IBM Cloud CLI is installed: ibmcloud version.

Initialize IBM Code Engine

In the lab environment menu, select Cloud -> Code Engine.

Click Create Project in the setup panel.

Wait for the status to change to "Active", then click Code Engine CLI to configure the terminal.

Clone the Repository

Navigate to the project directory:

Bash

cd /home/project


Clone the starter code:

Bash

[ ! -d 'fyidw-guess-the-capital' ] && git clone https://github.com/ibm-developer-skills-network/fyidw-guess-the-capital.git


Enter the directory: cd fyidw-guess-the-capital.

Local Testing (Optional)

Run a simple Python server to test locally: python3 -m http.server.

Preview the app using the "Skills Network Toolbox" -> "Launch Application" on port 8000.

Stop the server using CTRL + C.

Part 2: Containerize the Application (Docker)
Create the Dockerfile

Create a new file named Dockerfile in the project root.


Paste the following content into the file:

Dockerfile

# Use the official Nginx base image from Docker Hub
FROM nginx

# Copy the favicon to the default Nginx HTML directory
COPY favicon.ico /usr/share/nginx/html/favicon.ico

# Copy the main HTML file to serve as the landing page
COPY index.html /usr/share/nginx/html/index.html

# Copy the JavaScript file to enable client-side functionality
COPY script.js /usr/share/nginx/html/script.js

# Copy the CSS file to define the visual presentation and styling
COPY style.css /usr/share/nginx/html/style.css

# Copy the JSON data file to serve structured content to the frontend
COPY data.json /usr/share/nginx/html/data.json


Build the Image

Run the build command:

Bash

docker build -t guess-the-capital .


Run the Container Locally

Start the container mapped to port 8080:

Bash

docker run -it -d -p 8080:80 guess-the-capital


Verify by launching the application (using the method in Part 1).

Part 3: Deploy on IBM Cloud
Prepare the Image for IBM Registry

Build the image with the specific IBM Cloud Container Registry (ICR) tag:

Bash

docker build . -t us.icr.io/${SN_ICR_NAMESPACE}/guess-the-capital


Push the Image

Upload the image to the registry:

Bash

docker push us.icr.io/${SN_ICR_NAMESPACE}/guess-the-capital


Deploy to Code Engine

Create the application on IBM Code Engine using the pushed image:

Bash

ibmcloud ce application create --name guess-the-capital --image us.icr.io/${SN_ICR_NAMESPACE}/guess-the-capital --registry-secret icr-secret --port 80


Access the Application

Retrieve the application status and URL:

Bash

ibmcloud ce application get --name guess-the-capital


## 🔗 Relevant Documentation

### IBM Cloud Services
- [IBM Code Engine Documentation](https://cloud.ibm.com/docs/codeengine)
- [IBM Container Registry Guide](https://cloud.ibm.com/docs/Registry)
- [IBM Cloud CLI Reference](https://cloud.ibm.com/docs/cli)

### Development Resources
- [Docker Documentation](https://docs.docker.com/)
- [Node.js Best Practices](https://nodejs.org/en/docs/guides/)
- [React Documentation](https://reactjs.org/docs/getting-started.html)


## 📈 Future Enhancements

Planned features for future releases:
- User authentication and profiles
- Leaderboard system
- Additional quiz categories
- Mobile application version
- Analytics dashboard
- Social sharing features

## 📄 License

This project is licensed under the MIT License.

## 👥 Contributors

- Bussllus Bertrand- Initial development and deployment

## 🙏 Acknowledgments

- Country/capital dataset from [GeoNames](http://www.geonames.org/)
- IBM Cloud for providing the deployment platform
- Open source community for various dependencies and tools


---
*Note: This project is for educational purposes and demonstrates cloud deployment concepts. The country-capital data may not be exhaustive or reflect recent geopolitical changes.*
