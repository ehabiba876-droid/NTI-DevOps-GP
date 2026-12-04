
# AWS Infrastructure Architecture

## 1. Architecture Overview

The NTI DevOps infrastructure is deployed in AWS (us-east-1) using a custom VPC across two Availability Zones.

The architecture separates public access, application workloads, and database resources into dedicated subnets.

## 2. Architecture Diagram

```mermaid
flowchart TB
    Internet((Internet))
    IGW[Internet Gateway]

    subgraph AWS["AWS Cloud - us-east-1"]
      subgraph VPC["NTI-DevOps-VPC - 10.0.0.0/16"]

        subgraph PUBLIC["Public Subnets"]
          ALB["Application Load Balancer<br/>HTTP 80 → HTTPS 443"]
        end

        subgraph AZ1["Availability Zone - us-east-1a"]
          APP1["Private App Subnet<br/>EC2 Instance"]
          DB1["Private DB Subnet"]
        end

        subgraph AZ2["Availability Zone - us-east-1b"]
          APP2["Private App Subnet<br/>EC2 Instance"]
          DB2["Private DB Subnet"]
        end

        ASG["Auto Scaling Group<br/>Desired: 2"]
        RDS["Amazon RDS PostgreSQL<br/>Single-AZ"]
        SSM["SSM Interface Endpoints<br/>SSM / SSMMessages / EC2Messages"]
        SECRET["AWS Secrets Manager"]
      end

      ECR["Amazon ECR<br/>nti-devops-app"]
    end

    Internet --> IGW --> ALB
    ALB --> APP1
    ALB --> APP2
    ASG --> APP1
    ASG --> APP2
    APP1 --> RDS
    APP2 --> RDS
    APP1 --> SSM
    APP2 --> SSM
    APP1 -. "Task 3 integration" .-> SECRET
    APP1 -. "Task 3 image deployment" .-> ECR
    APP2 -. "Task 3 image deployment" .-> ECR
```

## 3. Network Segmentation

| Layer | Subnets | Purpose |
|---|---|---|
| Public | public-a, public-b | Internet-facing ALB |
| Application | app-a, app-b | Private EC2 instances |
| Database | db-a, db-b | Private database networking |

## 4. Traffic Flow

1. External users access the Application Load Balancer.
2. HTTP requests are redirected to HTTPS.
3. HTTPS traffic is forwarded to healthy application instances.
4. Application instances access PostgreSQL through port 5432.
5. Administrative access is provided through AWS Systems Manager Session Manager.
6. Auto Scaling maintains the desired application capacity across two Availability Zones.

## 5. High Availability and Security

- Application instances are distributed across two Availability Zones.
- Auto Scaling replaces unhealthy or terminated instances.
- Application and database instances are not publicly accessible.
- Security Groups restrict communication between infrastructure layers.
- SSM provides administrative access without opening SSH to the internet.
- Database credentials are stored in AWS Secrets Manager.

**Database limitation:** RDS currently uses Single-AZ deployment. Database Multi-AZ failover is not configured.
