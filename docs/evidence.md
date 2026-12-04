
# Project Evidence and Validation

This document lists the screenshots and validation evidence collected for the NTI DevOps project.

## Task 1 - Docker Deployment

- [ ] Docker image build completed successfully.
- [ ] Docker container is running.
- [ ] Application is accessible through the browser.
- [ ] Docker Compose services are running.
- [ ] PostgreSQL data persists after container restart.
- [ ] Environment variables are configured using `.env`.

## Task 2 - AWS Infrastructure

### Networking
- [ ] VPC and CIDR configuration.
- [ ] Public and private subnet configuration across two AZs.
- [ ] Public route table and Internet Gateway.
- [ ] Security Groups and their inbound rules.

### Application Infrastructure
- [ ] Launch Template configuration.
- [ ] Auto Scaling Group showing two healthy instances.
- [ ] Application Load Balancer configuration.
- [ ] Target Group showing healthy targets.
- [ ] HTTP to HTTPS redirect.
- [ ] HTTPS listener configuration.
- [ ] Browser response from the ALB health endpoint.

### Database and Security
- [ ] RDS PostgreSQL instance showing Available.
- [ ] RDS configuration showing Publicly Accessible: No.
- [ ] Secrets Manager secret exists.
- [ ] IAM role and attached permissions.
- [ ] SSM interface endpoints showing Available.
- [ ] Session Manager connection to both EC2 instances.

### Self-Healing Test
- [ ] Original instance termination.
- [ ] Replacement instance launched by Auto Scaling.
- [ ] Replacement instance registered and healthy in Target Group.

## Task 3 - Application Deployment

- [ ] ECR repository containing the application image.
- [ ] Ansible inventory and playbook execution.
- [ ] Docker containers running on EC2.
- [ ] NGINX reverse proxy.
- [ ] HTTPS application access.
- [ ] PostgreSQL application integration.
- [ ] Application data persistence.
- [ ] Runtime secret retrieval.
- [ ] Application logs and health checks.

## Notes

- Screenshots should not expose passwords, private keys, access keys, or secret values.
- The imported self-signed TLS certificate may cause a browser security warning.
- RDS currently uses Single-AZ deployment.
- Task 3 evidence will be added after application deployment.
