Automated CI/CD Pipeline for Multi-Module Time-Tracker Application


Project Overview

This project demonstrates an end-to-end Continuous Integration and Continuous Deployment (CI/CD) pipeline for a multi-module Java Time-Tracker web application. The pipeline automates source code checkout, Maven builds, unit testing, .war artifact generation, and deployment to an Apache Tomcat server hosted on AWS EC2.

Architecture Workflow

Developer ➔ GitHub (Webhook) ➔ Jenkins CI Server (AWS EC2) ➔ Apache Maven Build ➔ Apache Tomcat Server (AWS EC2)

Tech Stack

• Cloud Infrastructure: AWS EC2 (Linux), Security Groups, IAM
• Version Control: Git, GitHub (Webhooks)
• CI/CD Automation: Jenkins
• Build Tool: Apache Maven
• Application Server: Apache Tomcat

Key Implementation Steps

1. Infrastructure Setup: Provisioned two isolated Linux EC2 instances on AWS—one for the Jenkins Controller and one for the Apache Tomcat deployment server.
2. Continuous Integration: Configured a Jenkins Freestyle/Pipeline job integrated with GitHub Webhooks to trigger builds automatically upon every code push.
3. Build & Packaging: Used Apache Maven (mvn clean package) to resolve multi-module dependencies, run tests, and generate the deployable .war file.
4. Continuous Deployment: Configured Jenkins post-build actions (via SSH / Deploy to Container plugin) to transfer and deploy the .war artifact to the Tomcat webapps directory automatically.
