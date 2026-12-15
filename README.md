Task 3: Infrastructure as Code (IaC) with Terraform and Docker

1. Project Overview

This project demonstrates Infrastructure as Code (IaC) using Terraform to provision and manage a local Docker container.

The Docker container runs an Nginx web server. Terraform is used to create, inspect, and destroy the infrastructure automatically.

2. Objective

To provision a local Docker container using Terraform and understand how Infrastructure as Code works in real-world DevOps environments.

3. Tools and Technologies

Terraform: Infrastructure provisioning and management.

Docker Desktop: Containerization platform.

Docker Provider: Connects Terraform with Docker.

Nginx: Web server running inside the Docker container.

Windows PowerShell: Command-line environment.

Step 3: Initialize Terraform

1.Executed:

terraform init

This command downloaded the required Docker provider and initialized the Terraform working directory.
(https://github.com/saipravallika89/terraform-docker-iac-task/blob/298cf26f8f3a9198df9e6222d1429cb57994a95e/screenshots/01.terraform_init.png)


