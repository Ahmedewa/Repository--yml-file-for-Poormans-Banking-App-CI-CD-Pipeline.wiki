

1. Repository for "Poormans Bank" App (.yml file)


yaml
name: Poormans Bank CI/CD

on:
  push:
    branches:
      - main

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v1

      - name: Build Docker image
        run: docker build -t poormansbank .

      - name: Run Docker container
        run: docker run -p 8080:8080 poormansbank

      - name: Deploy to Jira Cloud
        run: jira cloud deploy --cluster poormansbank --service poormansbank


2. Infrastructure Repository File (IaC Configuration)
 Configuration files for Terraform, Kubernetes, and CloudFormation:

Terraform
hcl
provider "aws" {
  region = "af-south-los-1a"
}

resource "aws_instance" "poormansbank" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"

  tags = {
    Name = "PoormansBank"
  }
}

Kubernetes
yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: poormansbank
spec:
  replicas: 2
  selector:
    matchLabels:
      app: poormansbank
  template:
    metadata:
      labels:
        app: poormansbank
    spec:
      containers:
      - name: poormansbank
        image: poormansbank:latest
        ports:
        - containerPort: 8080

CloudFormation
yaml
Resources:
  PoormansBankInstance:
    Type: "AWS::EC2::Instance"
    Properties:
      InstanceType: "t2.micro"
      ImageId: "ami-0c55b159cbfafe1f0"
      Tags:
        - Key: "Name"
          Value: "PoormansBank"


3. CI/CD Repository Configuration File (Jenkinsfile)

groovy
pipeline {
  agent any

  stages {
    stage('Build') {
      steps {
        sh 'docker build -t poormansbank .'
      }
    }
    stage('Test') {
      steps {
        sh 'docker run -p 8080:8080 poormansbank'
      }
    }
    stage('Deploy') {
      steps {
        sh 'jira deploy --cluster poormansbank --service poormansbank'
      }
    }
  }
}





4.  A Webhook in GitHub Repository
GitHub repository settings, navigate to "Webhooks", and add a new webhook with the following details:

Payload URL: http://your-jenkins-server/github-webhook/

Content type: application/json

Events: Just the push event.



5. Configure the above Webhook to Send POST Request,
to the Jenkins server , which is configured to receive POST requests from GitHub. This can be done by installing the GitHub plugin in Jenkins and configuring it to handle webhooks.

6. Jenkins Pipeline Execution
The Jenkins pipeline will execute in stages: build, test, and deploy. 

7. Deployment to the Cloud
The deployment stage in the Jenkins file ,  will handle deployment of the application to the cloud , using the jira deploy command.

8. Verify Deployment
After deployment, verify that your application is running as expected by accessing it through the provided endpoint.












  name: Poormans Bank CI/CD

on:
  push:
    branches:
      - main

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v1

      - name: Build Docker image
        run: docker build -t poormansbank .

      - name: Run Docker container
        run: docker run -p 8080:8080 poormansbank

      - name: Deploy to Jira Cloud
        run: jira cloud deploy --cluster poormansbank --service poormansbank
       


provider "aws" {
  region = "us-west-2"
}

resource "aws_instance" "poormansbank" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"

  tags = {
    Name = "PoormansBank"
  }
}



apiVersion: apps/v1
kind: Deployment
metadata:
  name: poormansbank
spec:
  replicas: 2
  selector:
    matchLabels:
      app: poormansbank
  template:
    metadata:
      labels:
        app: poormansbank
    spec:
      containers:
      - name: poormansbank
        image: poormansbank:latest
        ports:
        - containerPort: 8080




Resources:
  PoormansBankInstance:
    Type: "AWS::EC2::Instance"
    Properties:
      InstanceType: "t2.micro"
      ImageId: "ami-0c55b159cbfafe1f0"
      Tags:
        - Key: "Name"
          Value: "PoormansBank"






pipeline {
  agent any

  stages {
    stage('Build') {
      steps {
        sh 'docker build -t poormansbank .'
      }
    }
    stage('Test') {
      steps {
        sh 'docker run -p 8080:8080 poormansbank'
      }
    }
    stage('Deploy') {
      steps {
        sh 'jira deploy --cluster poormansbank --service poormansbank'
      }
    }
  }
}





kindly integrate or Combine the above information given about deployment in Jira ,to create an Exhaustive Code and Methods to Create the neccessary Repositories in my Github for :1)Repository for my "Poormans Bank" App (.yml file)in my .github/workflow directory .Namely: name: Poormans Bank CI/CD on : push: branches: -main jobs: build-and-deploy: runs-on: ubuntu-latest steps - name: Build and deploy run: docker build -t poormans bank . docker run -p 8080: 8080 poormansbank jira cloud deploy --cluster poormansbank --service poormansbank . 2)Infrastructure Repository File (Infrasructure-as-Code<IaC>) Configuration files (for Terraform,Kubernates, formation Templates) . 3)CI/CD Repository Configuration File(For Jenkins , Github Action Workflows ) Jenkinsfile: pipeline { agent any stages { stage ('build') { steps { sh docker build -t poormansbank .' } } stage('Test') { steps { sh 'docker run -b 8080 : 8080 'poormansbank' } } stage('Deploy') { steps { sh 'jira deploy --cluster poormansbank --service poormansbank' } } } } 5)Create a Webhook in the GitHub Repository to trigger the Jenkins pipeline or push events 6)Configure the Webhook(Code) to send POST request to the Jenkins Server with the Repository Details .7)Jenkins Pipeline Execution in stages:including build,test,and Deployment. 8)Deployment to the Cloud Using Jenkins pipeline(Code) 9)Verify Deployment and ensure that the Application is Running as EXpected(Code)
Sure, let's integrate the information to create the necessary repositories and configuration files for your "Poormans Bank" app. Here's a comprehensive guide:

 Repository for "Poormans Bank" App (.yml file)      .YAML file:

yaml
name: Poormans Bank CI/CD

on:
  push:
    branches:
      - main

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v1

      - name: Build Docker image
        run: docker build -t poormansbank .

      - name: Run Docker container
        run: docker run -p 8080:8080 poormansbank

      - name: Deploy to Jira Cloud
        run: jira cloud deploy --cluster poormansbank --service poormansbank



2. Infrastructure Repository File (IaC Configuration)
Configuration files for Terraform, Kubernetes, and Cloud Formation.


Terraform
hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_instance" "poormansbank" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"

  tags = {
    Name = "PoormansBank"
  }
}
Kubernetes
yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: poormansbank
spec:
  replicas: 2
  selector:
    matchLabels:
      app: poormansbank
  template:
    metadata:
      labels:
        app: poormansbank
    spec:
      containers:
      - name: poormansbank
        image: poormansbank:latest
        ports:
        - containerPort: 8080


CloudFormation
yaml
Resources:
  PoormansBankInstance:
    Type: "AWS::EC2::Instance"
    Properties:
      InstanceType: "t2.micro"
      ImageId: "ami-0c55b159cbfafe1f0"
      Tags:
        - Key: "Name"
          Value: "PoormansBank"



3. CI/CD Repository Configuration File (Jenkinsfile)
Create a Jenkinsfile in your repository:

groovy
pipeline {
  agent any

  stages {
    stage('Build') {
      steps {
        sh 'docker build -t poormansbank .'
      }
    }
    stage('Test') {
      steps {
        sh 'docker run -p 8080:8080 poormansbank'
      }
    }
    stage('Deploy') {
      steps {
        sh 'jira deploy --cluster poormansbank --service poormansbank'
      }
    }
  }
}




4. Create a Webhook in GitHub Repository
Go to your GitHub repository settings, navigate to "Webhooks", and add a new webhook with the following details:

Payload URL: http://your-jenkins-server/github-webhook/

Content type: application/json

Events: Just the push event.



5. Configure the Webhook to Send POST Request
Ensure your Jenkins server is configured to receive POST requests from GitHub. This can be done by installing the GitHub plugin in Jenkins and configuring it to handle webhooks.

6. Jenkins Pipeline Execution
Your Jenkins pipeline will execute in stages: build, test, and deploy. The Jenkinsfile provided above outlines these stages.

7. Deployment to the Cloud
The deployment stage in the Jenkinsfile will handle deploying your application to the cloud using the jira deploy command.

8. Verify Deployment
After deployment, verify that your application is running as expected by accessing it through the provided endpoint.

By following these steps, you can set up a robust CI/CD pipeline for your "Poormans Bank" app, leveraging Jira, GitHub, Jenkins, and cloud infrastructure tools. If you need more detailed guidance, you can check out resources like Hatica's guide or .