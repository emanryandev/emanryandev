<h1 align="center">Eman Alaa Gebril</h1>

<p align="center">
  <strong>Cloud &amp; DevOps Engineer | IT Infrastructure</strong><br/>
  Beheira, Egypt · Open to remote DevOps, cloud engineering and freelance infrastructure work
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/eman-alaa-685207398/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://www.eman-ryan.com/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-eman--ryan.com-111111?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="mailto:emanlaryan27@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-emanlaryan27@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white"></a>
  <a href="https://wa.me/201006619439"><img alt="WhatsApp" src="https://img.shields.io/badge/WhatsApp-25D366?style=flat-square&logo=whatsapp&logoColor=white"></a>
  <a href="https://github.com/emanryandev"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-emanryandev-181717?style=flat-square&logo=github&logoColor=white"></a>
</p>

<p align="center">
  <img alt="AWS" src="https://img.shields.io/badge/AWS-FF9900?style=flat-square&labelColor=232F3E&logoColor=white">
  <img alt="Terraform" src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img alt="Nginx" src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white">
  <img alt="Jenkins" src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white">
  <img alt="Ansible" src="https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white">
</p>
<p align="center">
  <img alt="Prometheus" src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white">
  <img alt="Grafana" src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white">
  <img alt="Trivy" src="https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=trivy&logoColor=white">
  <img alt="Falco" src="https://img.shields.io/badge/Falco%2FeBPF-2B2B2B?style=flat-square">
  <img alt="gVisor" src="https://img.shields.io/badge/gVisor-4285F4?style=flat-square&logo=google&logoColor=white">
  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white">
  <img alt="Bash" src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white">
  <img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
</p>

## About

Cloud & DevOps engineer with hands-on production experience in Linux services, AWS
infrastructure, containerized applications and CI/CD. I contributed to an AWS-to-Contabo
migration with tested database and storage recovery, and hardened release controls for live
platforms. I care about least privilege, readable documentation and results that can be verified.

## Production architecture

Laravel workload migrated from AWS EC2/RDS to a Contabo Linux VPS, with Docker Compose services
and verified database and storage recovery.

<p align="center">
  <img src="assets/architecture-migration.png" alt="Architecture diagram: users over HTTPS to Nginx on a Contabo Linux VPS running Docker Compose services (Laravel app, queue workers, MySQL, Redis), monitoring with Prometheus and Grafana, migrated from AWS EC2, RDS and EBS with scheduled volume backups" width="900">
</p>

## Release pipeline with security gates

What every change goes through before production: lint, tests, secrets scan, image scan, approval
gate, smoke checks and a tested rollback path.

<p align="center">
  <img src="assets/release-pipeline.png" alt="Release pipeline diagram: push or pull request triggers GitHub Actions checks (lint and build, tests, secrets scan, Trivy image scan), then a release approval gate, staging or canary deploy, verification of HTTPS, routes, metadata, integrity and encryption, rollback on failure and Prometheus and Grafana monitoring on pass" width="1000">
</p>

## Engineering toolbox

<p align="center">
  <img src="assets/engineering-toolbox.png" alt="Engineering toolbox diagram: cloud and infrastructure, systems and networking, delivery and automation, security and reliability, data and observability skills" width="900">
</p>

## Production experience

| Role | Live project | Focus |
|---|---|---|
| Cloud & DevOps Engineer · Technical Office for Landscaping Works Academy<br/>`Jun 2026 – Present` | [landscape-tech-office.com](https://landscape-tech-office.com/) | AWS EC2/RDS to Contabo VPS migration, Docker Compose stack (app, workers, MySQL, Redis, Nginx), HTTPS, restore tests, GitHub Actions checks, Trivy scans and deployment/rollback protections |
| Cloud Security & DevOps Engineer · Hindrah Platform<br/>`Jul 2026 – Present` | [hindrah.com.sa](https://hindrah.com.sa/) | S3/CloudFront and CI/CD audit, staging validation on 54 objects with route rollback across 8 paths, build/lint/security/secrets checks, IAM policy tests and runbooks |
| DevSecOps Engineer · Skill-Up Employee Management API<br/>`Feb 2026 – May 2026` | [skillup01.com](http://skillup01.com/) | Docker Compose for frontend, API and database, Linux Docker daemon fixes, Nginx reverse proxy, removed direct backend exposure and added HTTP 429 rate limiting |

## Engineering projects

| Project | What I did |
|---|---|
| **Z-Chain Ecosystem** (team project) | Coordinated platform and CI/CD workflows across backend, frontend and security contributors; built workload isolation prototypes with Docker and gVisor (`runsc`) plus Falco/eBPF runtime monitoring |
| **E-Commerce API deployment** | Fixed OOM failures with swap tuning, SQL Server to Azure SQL Edge adaptation, Nginx + TLS, AWS network access controls and Bash/cron Docker volume backups |
| **High-availability & incident response lab** | Auto-healing architecture with EC2 Auto Scaling Groups and CloudWatch, Python/Lambda incident-response automation, k6 load testing |

## GitHub engineering labs

| Repository | What it demonstrates |
|---|---|
| [devops-task-1](https://github.com/emanryandev/devops-task-1) | GitHub Actions workflow that builds a Node.js image and pushes it to Docker Hub on pushes to main, authenticating through GitHub Secrets |
| [devops-task-2](https://github.com/emanryandev/devops-task-2) | Declarative Jenkinsfile with SCM checkout and simulated build, test and deploy stages |
| [devops-task-3.](https://github.com/emanryandev/devops-task-3.) | Terraform configuration provisioning an Nginx container with the `kreuzwerker/docker` provider, mapping host port 8080 to container port 80 |

## Additional contributions

| Repository | Contribution |
|---|---|
| [Sip-Snug](https://github.com/nouransherif0/Sip-Snug) | Terraform for EC2, security group and Elastic IP; Nginx/PHP routing updates |
| [Portfolio](https://github.com/emanryandev/Portfolio) | GitHub Actions SSH/Docker deployment workflow for the Laravel backend, Vercel API rewrites |
| [Eman](https://github.com/emanryandev/Eman) | PHP 8.2/Apache Dockerfile, PHP extensions, Composer dependencies, Laravel public routing and storage permissions |

## Application projects

| Repository | Overview |
|---|---|
| [Academy](https://github.com/emanryandev/Academy) | Laravel 13 learning management system with courses, sessions, student progress, admin panel and a desktop plugin licensing API |
| [Portfolio](https://github.com/emanryandev/Portfolio) | React and TypeScript frontend with a Laravel 11 REST API, admin studio and GitHub Actions deployment to EC2 |
| [Mobile-Store](https://github.com/emanryandev/Mobile-Store) | Offline-first point of sale and ERP for multi-branch retail, built with Laravel, Filament and NativePHP (fork) |
| [E-Commerce-API](https://github.com/emanryandev/E-Commerce-API) | ASP.NET Core Web API on Onion Architecture with EF Core, SQL Server, Redis, Stripe and JWT (fork) |
| [multi-cloud-app](https://github.com/emanryandev/multi-cloud-app) | Laravel 13 REST API exercise with a service layer, validation, API resources and Swagger documentation |

## Education & certifications

- **Management Information Systems (MIS)** — Sadat Academy for Management Sciences, Egypt · GPA 3.64
- DevOps Engineer Diploma; Bash Scripting and Automation — Udemy
- Cloud Computing and Computer Networks (CRA) — Huawei ICT Academy
- Computer Network Fundamentals; Web Development (HTML/CSS/JavaScript) — ITI
- Cybersecurity Fundamentals — Sprints; Cyber Job Simulation — Deloitte / Forage

## Notes

- Forked repositories remain credited to their upstream authors; my changes are limited to the work committed in this account.
- No credentials or secrets are stored in any repository.
