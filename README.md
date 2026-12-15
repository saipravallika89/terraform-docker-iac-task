Task 3: Infrastructure as Code (IaC) with Terraform and Docker

1. Project Overview:

This project demonstrates Infrastructure as Code (IaC) using Terraform to provision and manage a local Docker container.

The Docker container runs an Nginx web server. Terraform is used to create, inspect, and destroy the infrastructure automatically.

2. Objective:

To provision a local Docker container using Terraform and understand how Infrastructure as Code works in real-world DevOps environments.

3. Tools and Technologies

Terraform: Infrastructure provisioning and management.

Docker Desktop: Containerization platform.

Docker Provider: Connects Terraform with Docker.

Nginx: Web server running inside the Docker container.

Windows PowerShell: Command-line environment.

4. Project Architecture:

           Terraform
               |
               |
         Docker Provider
               |
               |
          Docker Engine
               |
               |
         Nginx Container
               |
               |
       localhost:8085
               |
               |
         Nginx Web Page

         
5. Project Implementation – Step by Step

Step 1: Create Project Directory

Created a project directory named terraform-docker-task.

    mkdir terraform-docker-task
    cd terraform-docker-task

Step 2: Create Terraform Configuration

Created main.tf to configure the Docker provider and define the Docker image and container resources.

The configuration includes:

Docker provider configuration.

Nginx Alpine Docker image.

Docker container named terraform-nginx.

Port mapping from container port 80 to local port 8085.

Step 3: Initialize Terraform

1.Executed:

terraform init: This command downloaded the required Docker provider and initialized the Terraform working directory.

![Terraform Initialization](screenshots/01.terraform_init.png)

Step 4: Generate Execution Plan

Executed: terraform plan

Terraform displayed the infrastructure changes before applying them.

Expected result:

Plan: 2 to add, 0 to change, 0 to destroy.

![Terraform plan](screenshots/02.terraform_apply.png)

Step 5: Provision Infrastructure

Executed:

terraform apply

Confirmed the operation by entering yes.

Terraform successfully created the Docker image and Nginx container.

![Terraform Apply](screenshots/03-terraform-apply.png)


Step 6: Verify Docker Container

Executed: docker ps

![Docker_image](screenshots/04-docker-container.png)

Verified that the terraform-nginx container was running.

Step 7: Verify Nginx Application

Opened the following URL in a browser:

http://localhost:8085

Successfully accessed the Nginx welcome page.
![Nginx browser](screenshots/05-nginx-browser.png)

Step 8: Check Terraform State

Executed: terraform state list

Also inspected the container using:

terraform state show docker_container.nginx_container

Terraform state was used to verify the resources managed by Terraform.

![Terraform_state_list ](screenshots/06-terraform-state.png)


Step 9: Destroy Infrastructure

Executed: terraform destroy

Confirmed the operation by entering yes.

Terraform successfully destroyed both managed resources.

Expected result:

Destroy complete! Resources: 2 destroyed.


![Terraform_destroy ](screenshots/07-terraform-destroy.png)

Verified the remaining Docker containers using: docker ps -a

The Terraform-managed Nginx container was successfully removed.

6. Execution Logs

The execution-logs/ directory contains the logs generated during the following operations:

Terraform initialization.

Terraform planning.

Terraform apply.

Terraform state verification.

Terraform destroy.

7. Screenshots

The screenshots/ directory contains practical execution evidence:

Terraform initialization.

Terraform execution plan.

Terraform apply success.

Docker container verification.

Nginx welcome page in the browser.

Terraform state verification.

Terraform destroy success.

8. Key Learnings

Understanding Infrastructure as Code (IaC).

Configuring Terraform providers.

Writing Terraform configuration files.

Provisioning Docker resources using Terraform.

Understanding Terraform init, plan, apply, state and destroy commands.

Verifying infrastructure through Docker.

Managing the infrastructure lifecycle usin7. Screenshots

The screenshots/ directory contains practical execution evidence:

Terraform initialization.

Terraform execution plan.

Terraform apply success.

Docker container verification.

Nginx welcome page in the browser.

Terraform state verification.

Terraform destroy success.


9. Conclusion

Successfully completed the Infrastructure as Code task using Terraform and Docker.

Provisioned an Nginx Docker container, verified the running application, inspected Terraform state, and successfully destroyed the infrastructure using Terraform.

This project demonstrates the basic Terraform infrastructure lifecycle and the practical implementation of IaC in DevOps.

