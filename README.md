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


Copy the URL provided in the output (ending in .codeengine.appdomain.cloud) and open it in your browser.
