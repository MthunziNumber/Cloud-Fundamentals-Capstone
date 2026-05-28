# Foundations Capstone: Complete Cloud System

## Overview
This project is my Tier 1 Foundations Capstone, demonstrating a complete cloud system design. It combines networking, compute, storage, IAM, and Infrastructure as Code (IaC) into one working environment. The goal is to show I can design, explain, and validate a system without notes.

## Architecture
![Architecture Diagram](architecture.png)

**Components:**
- **Public entry path:** Load Balancer handling incoming user traffic.
- **Private compute:** Application VM running in a private subnet, unreachable directly from the internet.
- **Storage component:** Relational Database (e.g., Azure SQL or AWS RDS) storing application data.
- **IAM role:** Least‑privilege identity granting the app only read/write access to its database.

## Request Flow
Seven steps from user request to response:
1. User sends request → Load Balancer  
2. Load Balancer routes traffic → Private VM  
3. VM authenticates → IAM role  
4. VM queries → Database  
5. Database returns data → VM  
6. VM processes response → Load Balancer  
7. Load Balancer sends result → User  

## Validation Checklist
- Public entry is intentionally public  
- Private compute unreachable from internet  
- Storage configured correctly and accessible  
- IAM role scoped least‑privilege  
- Application running and responding  
- System degrades gracefully if one component fails  

## Monitoring
- Dashboard showing CPU usage and request rate  
- Alert configured to fire when CPU exceeds 80%  

## Deployment
Infrastructure defined with IaC (Terraform/ARM/CloudFormation).  
Steps:  
1. Clone repo  
2. Deploy resources with IaC script  
3. Validate system using checklist  

## Lessons Learned
Building this system reinforced key cloud concepts: networking isolation, least‑privilege IAM, monitoring basics, and graceful failure handling. It demonstrates readiness for intermediate cloud engineering work.
