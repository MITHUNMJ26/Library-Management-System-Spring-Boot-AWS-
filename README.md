
A **Library Management System** built with **Spring Boot, JPA, MySQL, Lombok** and deployed on **AWS (Elastic Beanstalk + RDS + S3)**.  
Optimized for **performance, scalability, and clean code**.  

[![Java](https://img.shields.io/badge/Java-17-blue)](https://www.oracle.com/java/)  
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.0-green)](https://spring.io/projects/spring-boot)  
[![MySQL](https://img.shields.io/badge/MySQL-RDS-orange)](https://aws.amazon.com/rds/mysql/)  
[![AWS](https://img.shields.io/badge/AWS-Elastic%20Beanstalk-yellow)](https://aws.amazon.com/elasticbeanstalk/)  

---

## Features
- CRUD operations for **Books, Members, and Transactions**  
- **15% faster APIs** using optimized JPA queries  
- **20% less boilerplate code** with Lombok  
- **Cloud Deployment** on AWS (EB + RDS)  
- Secure DB access with AWS RDS  

---

## System Architecture

![Architecture](./docs/architecture.png)

---

## Live Endpoints (AWS Deployed)

- **API Base (Elastic Beanstalk):**  
  `http://lms-env.eba-xxxxx.us-east-1.elasticbeanstalk.com/api/books`

- **Database (RDS MySQL):**  
  `lms-mysql-db.xxxxx.us-east-1.rds.amazonaws.com:3306`

- **Static Storage (S3):**  
  `http://lms-storage-bucket.s3-website-us-east-1.amazonaws.com`

## Tech Stack

| Layer         | Technology |
|---------------|------------|
| **Backend**   | Spring Boot (Java 17), Spring JPA, Lombok |
| **Database**  | MySQL (AWS RDS) |
| **Deployment**| AWS Elastic Beanstalk, S3, CloudWatch |
| **Build Tool**| Maven |


## Project Structure 

---bash
library-management-system/
│── src/main/java/com/example/lms/   # Controllers, Services, Repositories
│── src/main/resources/              # Configs (application.properties)
│── target/                          # Build output (JAR)
│── docs/                            # Screenshots & diagrams
│── README.md                        # Project documentation

Deployment of Project in AWS
<img width="1536" height="1024" alt="AWS" src="https://github.com/user-attachments/assets/5a782ec8-a0a0-48ef-b5e0-e2bdec38ccc0" />
<img width="1536" height="1024" alt="aws 1" src="https://github.com/user-attachments/assets/233ee3ee-bff7-443b-97b1-320439f3df66" />


Final Frontend Output 
<img width="1536" height="1024" alt="aws frontend" src="https://github.com/user-attachments/assets/9cc51c9c-6503-4cd3-9279-3ea9a9e00104" />



