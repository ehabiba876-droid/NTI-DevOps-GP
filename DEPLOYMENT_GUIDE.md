# Deployment Guide

## 1. Project Overview

This project runs a Python Flask web application connected to a PostgreSQL database using Docker Compose.

The application runs with Gunicorn on port 3000.

## 2. Prerequisites

- Docker Desktop
- Git
- A terminal (PowerShell, Linux, or macOS)

## 3. Clone the Repository

```bash
git clone https://github.com/ehabiba876-droid/NTI-DevOps-GP.git
cd NTI-DevOps-GP
```

## 4. Configure Environment Variables

Create a local `.env` file from the example:

**Linux / macOS:**
```bash
cp .env.example .env
```

**Windows PowerShell:**
```powershell
Copy-Item .env.example .env
```

Make sure the database credentials are configured in `.env`.

Never commit the `.env` file to GitHub.

## 5. Start the Application

Run:

```bash
docker compose up --build -d
```

This command builds the application image and starts both the Flask application and PostgreSQL database.

## 6. Verify the Containers

Run:

```bash
docker compose ps
```

Both services should be running and should report a `healthy` status.

## 7. Access the Application

- Home: http://localhost:3000/
- Application health: http://localhost:3000/healthz
- Database connectivity: http://localhost:3000/db-check

Expected responses:

- `/`: Welcome to the Python App!
- `/healthz`: OK
- `/db-check`: DB connection successful

## 8. Database Persistence

PostgreSQL data is stored in a named Docker volume called `postgres_data`.

The volume preserves database data when containers are removed and recreated.

To stop the containers without deleting the database data:

```bash
docker compose down
```

To start them again:

```bash
docker compose up -d
```

**Warning:** Avoid `docker compose down -v` if you want to preserve database data. The `-v` option removes the named volume.

## 9. Stop the Application

```bash
docker compose down
```

## 10. Configuration and Security

Application configuration is passed through environment variables in `docker-compose.yml`.

Never commit real passwords or secrets to GitHub. The `.env` file is excluded using `.gitignore` and `.dockerignore`.

The `.env.example` file provides a template for local configuration and should contain only placeholder credentials.


## 11. Application Data Persistence Test

The application supports creating and retrieving messages through:

- `POST /messages` - Stores a message in PostgreSQL.
- `GET /messages` - Retrieves stored messages.

Example PowerShell request:

```powershell
Invoke-RestMethod -Uri http://localhost:3000/messages -Method Post -ContentType "application/json" -Body '{"message":"Persistence test"}'
```

Retrieve messages:

```powershell
Invoke-RestMethod http://localhost:3000/messages
```

To verify persistence:

1. Create a message through the application.
2. Run `docker compose down`.
3. Run `docker compose up -d`.
4. Request `GET /messages` again.
5. Confirm that the original message still exists.

The PostgreSQL named volume `postgres_data` preserves database data when containers are removed and recreated.

Do not use `docker compose down -v` when you want to preserve database data.

## 12. Health Checks and Monitoring Strategy

- **Container health check:** Uses `/healthz` to verify that the Flask application is responding.
- **AWS Application Load Balancer:** Uses `/healthz` to check application availability.
- **Monitoring:** Tracks both `/healthz` and `/db-check`.

The `/healthz` endpoint does not depend on PostgreSQL. Therefore, a temporary database outage does not automatically mark the application container or every application instance as unhealthy.

The `/db-check` endpoint monitors database connectivity separately and returns HTTP 500 when the database is unavailable.

This separation helps identify database issues without unnecessarily removing otherwise responsive application instances from service.

## 13. Docker Image Best Practices

- Use `python:3.12-slim` to reduce image size.
- Install dependencies using `pip --no-cache-dir`.
- Use `.dockerignore` to exclude unnecessary files from the build context.
- Run the application as a non-root user (`appuser`).
- Use environment variables for configuration.
- Use Gunicorn with two workers instead of Flask's development server.
- Use Docker Compose health checks for application and database services.


---

# Task 2 – AWS Infrastructure

## 14. Infrastructure Overview

Task 2 focuses on building a secure and highly available AWS infrastructure for the NTI DevOps project.

The infrastructure was deployed in the AWS region `us-east-1` and includes:

- A custom VPC distributed across two Availability Zones.
- Public subnets for the Application Load Balancer.
- Private subnets for application instances.
- Private database subnets for Amazon RDS PostgreSQL.
- An Auto Scaling Group for application instance recovery.
- An Application Load Balancer with HTTPS redirection.
- AWS Systems Manager Session Manager for secure administration.
- Amazon ECR for container image storage.
- AWS Secrets Manager for database credentials.

## 15. VPC and Networking

### 15.1 VPC Configuration

| Property | Value |
|---|---|
| VPC Name | NTI-DevOps-VPC |
| VPC ID | `vpc-0c5793e23fdb11d27` |
| IPv4 CIDR | `10.0.0.0/16` |
| AWS Region | `us-east-1` |
| Internet Gateway | NTI-DevOps-IGW |

### 15.2 Subnet Design

The VPC contains six subnets distributed across two Availability Zones.

| Subnet Name | CIDR Block | Availability Zone | Purpose |
|---|---|---|---|
| public-a | `10.0.1.0/24` | us-east-1a | Public Load Balancer |
| public-b | `10.0.2.0/24` | us-east-1b | Public Load Balancer |
| app-a | `10.0.11.0/24` | us-east-1a | Private Application |
| app-b | `10.0.12.0/24` | us-east-1b | Private Application |
| db-a | `10.0.21.0/24` | us-east-1a | Private Database |
| db-b | `10.0.22.0/24` | us-east-1b | Private Database |

### 15.3 Routing Configuration

- The Internet Gateway is attached to the custom VPC.
- The public route table `NTI-DevOps-Public-RT` contains a default route (`0.0.0.0/0`) pointing to the Internet Gateway.
- Both public subnets are associated with the public route table.
- Private application and database subnets use local VPC routing.
- No NAT Gateway was deployed, in order to avoid additional infrastructure costs.


## 16. Security Groups

The infrastructure uses separate Security Groups to enforce least-privilege network access.

| Security Group | ID | Inbound Rules |
|---|---|---|
| NTI-ALB-SG | `sg-06cc587037483885d` | HTTP 80 and HTTPS 443 from `0.0.0.0/0` |
| NTI-App-SG | `sg-09cd46b1c9b768208` | HTTP 80 from NTI-ALB-SG only |
| NTI-DB-SG | `sg-080cd3f14f5bace36` | PostgreSQL 5432 from NTI-App-SG only |
| NTI-SSM-Endpoint-SG | `sg-023f47f8b64e6be87` | HTTPS 443 from NTI-App-SG only |

Application instances are not directly exposed to public inbound traffic. Database access is restricted to the application Security Group.

## 17. Application Infrastructure

### 17.1 Launch Template

| Property | Value |
|---|---|
| Name | NTI-App-Launch-Template |
| Launch Template ID | `lt-0942de88103051b87` |
| AMI | Amazon Linux 2023 |
| Instance Type | `t3.micro` |
| Root Volume | 8 GB gp3 |
| IAM Instance Profile | NTI-EC2-SSM-Role |
| Metadata Version | IMDSv2 required |
| SSH Key Pair | Not configured |

The launch template uses User Data to initialize a basic HTTP health-check service for the initial infrastructure validation. This temporary service will be replaced by the actual containerized application in Task 3.

### 17.2 Auto Scaling Group

| Property | Value |
|---|---|
| Name | NTI-App-ASG |
| Minimum Capacity | 2 |
| Desired Capacity | 2 |
| Maximum Capacity | 2 |
| Subnets | app-a and app-b |
| Health Checks | EC2 and ELB |
| Health Check Grace Period | 300 seconds |

The Auto Scaling Group maintains two application instances across separate Availability Zones.

### 17.3 Self-Healing Validation

The self-healing mechanism was tested by manually terminating an application instance.

The Auto Scaling Group detected the missing instance and automatically launched a replacement. The replacement instance successfully joined the Target Group and became healthy.


## 18. Application Load Balancer and HTTPS

| Property | Value |
|---|---|
| Load Balancer | NTI-App-ALB |
| DNS Name | `NTI-App-ALB-769070462.us-east-1.elb.amazonaws.com` |
| Target Group | NTI-App-TG |
| Target Type | Instance |
| Target Protocol | HTTP |
| Target Port | 80 |
| Health Check Path | `/` |

### Listener Configuration

- HTTP listener (port 80): Redirects requests to HTTPS using HTTP 301.
- HTTPS listener (port 443): Forwards requests to NTI-App-TG.
- An imported self-signed certificate was configured for HTTPS.

**Note:** The self-signed certificate is intended for demonstration purposes. Browsers may display a security warning because it is not publicly trusted.

The initial health-check response was:

`NTI DevOps App Server - Healthy`

This temporary response will be replaced by the actual application in Task 3.

## 19. Database and Secrets Management

| Property | Value |
|---|---|
| RDS Identifier | `nti-devops-db` |
| Engine | PostgreSQL |
| Instance Class | `db.t4g.micro` |
| Storage | 20 GiB |
| Public Accessibility | Disabled |
| Port | 5432 |
| DB Subnet Group | `nti-devops-db-subnet-group` |
| Security Group | NTI-DB-SG |

Database credentials are managed through AWS Secrets Manager instead of being hardcoded in the application.

**Availability note:** The current RDS deployment is Single-AZ. Application instances are distributed across two Availability Zones, but database Multi-AZ failover is not configured.

## 20. Amazon ECR

A private Amazon ECR repository named `nti-devops-app` was created.

It will store the Docker image built for the application deployment in Task 3.

## 21. IAM and Secure Access

An EC2 IAM role named `NTI-EC2-SSM-Role` was created.

Attached permissions:
- `AmazonSSMManagedInstanceCore`
- Custom inline policy to retrieve the project's database secret from Secrets Manager.

### Systems Manager VPC Endpoints

Three Interface VPC Endpoints were configured:

- `com.amazonaws.us-east-1.ssm`
- `com.amazonaws.us-east-1.ssmmessages`
- `com.amazonaws.us-east-1.ec2messages`

Private DNS is enabled.

### Session Manager Validation

Session Manager connectivity was successfully tested on both private application instances:

- `i-033ce448fdae05067` — Connected
- `i-05c70909ff887a0a2` — Connected

Both instances were accessed without SSH or public IP addresses.


## 22. Validation and Test Results

| Test | Expected Result | Status |
|---|---|---|
| HTTP to HTTPS redirect | HTTP 301 redirect | Passed |
| HTTPS application response | Healthy response | Passed |
| Target Group health | Two healthy targets | Passed |
| Multi-AZ deployment | Instances in two AZs | Passed |
| Auto Scaling recovery | Replacement instance launched | Passed |
| RDS public accessibility | Disabled | Verified |
| Database security | Port 5432 restricted to App SG | Configured |
| SSM Session Manager | Both instances connected | Passed |
| ECR repository | Private repository created | Verified |

## 23. Known Limitations

1. The ALB uses a self-signed certificate, which causes browser trust warnings.
2. RDS is deployed in Single-AZ mode.
3. The ECR repository is ready, but the application image will be pushed in Task 3.
4. The current application endpoint is a temporary health-check service.
5. No NAT Gateway was deployed to avoid additional costs.

## 24. Cleanup Instructions

Project resources must remain available until Task 3 and all evidence collection are completed.

After the entire project is finished, cleanup should be performed in the following order:

1. Delete the Auto Scaling Group.
2. Delete the Application Load Balancer and Target Group.
3. Delete the RDS database after deciding whether a final snapshot is required.
4. Delete the RDS-managed secret when no longer needed.
5. Delete the three SSM Interface VPC Endpoints.
6. Delete the ECR repository after preserving required images.
7. Delete the imported ACM certificate.
8. Delete project-specific IAM roles and policies.
9. Delete project-specific Security Groups, subnets, route tables, and Internet Gateway.
10. Delete the project VPC.

**Important:** Do not delete the default VPC or the unrelated `AWS-Labs-VPC`.

## 25. Next Phase – Task 3

The next phase focuses on automating application deployment using Ansible.

Planned components include:

- Ansible roles and inventory.
- Dockerized Flask/Gunicorn application.
- NGINX reverse proxy and TLS.
- PostgreSQL integration.
- Runtime secrets retrieval.
- Host security hardening.
- Application deployment and validation.


## 26. Task 3 – Configure, Deploy and Operate with Ansible

### 26.1 Overview

Task 3 automates application server configuration and deployment using Ansible.

The objective is to reduce manual configuration and provide a repeatable deployment process for the Flask application running in Docker on AWS infrastructure.

The Ansible project is organized into reusable roles and playbooks.

### 26.2 Ansible Project Structure

The project uses the following components:

- `inventory/`: Defines target hosts and server groups.
- `playbooks/`: Contains the main automation playbooks.
- `roles/`: Contains reusable configuration roles.
- `requirements/`: Defines required Ansible collections and dependencies.
- `ansible`: Contains Ansible configuration.

### 26.3 Playbooks

The project includes the following playbooks:

**Database Configuration**
- Configures the application database user.
- Applies database connection and schema privileges.

**Application Deployment**
- Deploys the Flask application container on application servers.

**Application Server Configuration**
- Applies common, security, Docker, application, and NGINX roles.

**SSM-Based Server Configuration**
- Supports running the configuration locally on an EC2 instance through an AWS Systems Manager-based access workflow.

### 26.4 Reusable Ansible Roles

**Common Role**
- Updates installed operating system packages.
- Installs common utilities.
- Configures and enables Chrony for time synchronization.

**Security Role**
- Included in the application server configuration workflow.
- Detailed security controls should be documented after validation.

**Docker Role**
- Installs Docker and required Python dependencies.
- Configures Docker logging using the local logging driver.
- Limits container logs to 10 MB per file and retains three files.
- Enables Docker and configures live restore.

**Application Role**
- Retrieves database credentials from AWS Secrets Manager.
- Generates the application environment file using an Ansible template.
- Applies restrictive file permissions (`0600`).
- Authenticates with Amazon ECR.
- Pulls the configured application image.
- Runs the Flask container with an automatic restart policy.
- Configures a container health check and memory limit.

**Database Role**
- Retrieves RDS master and application credentials from AWS Secrets Manager.
- Downloads the Amazon RDS CA bundle.
- Creates a restricted application database user.
- Grants database connection and schema privileges.
- Uses SSL certificate verification for database connections.

**NGINX Role**
- Included in the application server configuration workflow.
- Reverse proxy and TLS settings are documented after reviewing and validating the role configuration.

### 26.5 Secrets Management

Sensitive database credentials are retrieved at runtime from AWS Secrets Manager.

Ansible uses `no_log: true` for sensitive tasks to prevent credentials from appearing in task output.

The application environment file is generated using a Jinja2 template and stored with restrictive permissions.

AWS credentials are not intended to be committed to the GitHub repository.

### 26.6 Application Container Configuration

The application image is retrieved from Amazon ECR.

The container configuration includes:

- Automatic restart using `unless-stopped`.
- Localhost-only application port publishing.
- Container memory limit.
- Docker health check using `/healthz`.
- Persistent application configuration through the generated environment file.

### 26.7 Execution and Validation

The playbooks can be executed independently according to their target roles and responsibilities.

Validation should include:

- Successful Ansible playbook execution.
- Successful application container startup.
- Successful application health check.
- Database connectivity.
- Idempotency verification through a second playbook run.
- Security and TLS validation.

### 26.8 Design Decisions

Ansible roles were selected to separate infrastructure configuration into reusable components.

AWS Secrets Manager was selected to retrieve sensitive credentials at runtime instead of storing them in source code.

Amazon ECR was selected as the Docker image registry.

Docker was used to package and run the Flask application consistently.

Amazon RDS PostgreSQL was used as the managed database service, with restricted application database permissions and SSL certificate verification.

### 26.9 Implementation Status

The Ansible playbooks and reusable role configurations are included in the repository.

Features requiring runtime or end-to-end validation are documented separately and should not be considered verified until supporting evidence is collected.
