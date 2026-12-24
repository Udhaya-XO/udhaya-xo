# Selected project portfolio

These projects are listed with their original source repositories from the earlier GitHub portfolio (`DINO-XO`). The links below point to existing code; the source repositories have not been duplicated or moved. This catalog focuses on cloud/DevOps, business analysis, process design, and technical delivery.

## 1. Node.js CI/CD pipeline

**Focus:** DevOps, automated testing and container delivery  
**Source:** [nodejs-demo-app](https://github.com/DINO-XO/nodejs-demo-app)

**Problem:** A small web application needs a repeatable path from source changes to a tested container image.

**Approach:** A Node.js HTTP server provides a simple application entry point. A GitHub Actions workflow separates testing from the Docker image build and publishing stage. The second job depends on successful completion of the first.

```
Push / manual run → Node.js setup → Automated test command
                                      ↓ on success
                           Docker image build → Registry publishing
```

| Evidence | What it demonstrates |
| --- | --- |
| [Application server](https://github.com/DINO-XO/nodejs-demo-app/blob/main/app.js) | HTTP service and reusable server creation |
| [Package scripts](https://github.com/DINO-XO/nodejs-demo-app/blob/main/package.json) | Local start and test entry points |
| [HTTP response test](https://github.com/DINO-XO/nodejs-demo-app/blob/main/test.js) | Automated status-code and response-body checks |
| [Dockerfile](https://github.com/DINO-XO/nodejs-demo-app/blob/main/Dockerfile) | Container packaging using a Node.js base image |
| [GitHub Actions workflow](https://github.com/DINO-XO/nodejs-demo-app/blob/main/.github/workflows/main.yml) | Test gate, container build and authenticated registry publishing |

**Run locally:** follow the original repository instructions for `npm start` and `npm test`.

**Verification (24 Dec 2026):** the published application, package scripts and test file were retrieved and `npm test` was run against them with Node.js v24.24.0. The single HTTP response test passed (1 passed, 0 failed). The Docker image build, container registry publish and GitHub-hosted Actions run were not executed.

**Scope:** This is a demo pipeline and source-code example, not evidence of a currently running production deployment or an AWS-hosted service. Registry publishing requires owner-configured credentials stored as repository secrets.

## 2. EduDesk – Student Support Ticket System

**Focus:** Business analysis, service operations and reporting  
**Source:** [EduDesk source](https://github.com/DINO-XO/HR)

**Problem:** Student requests across institutional departments need a consistent intake process, clear ownership, priority handling, and visibility into overdue work.

**Approach:** The repository documents ticket categories, statuses, priority/SLA rules, assignment, resolution notes, activity tracking and management reporting. The code includes a React frontend, Node.js/Express API and a SQLite dependency.

| Evidence | What it demonstrates |
| --- | --- |
| [Project requirements and documentation](https://github.com/DINO-XO/HR/blob/main/README.md) | Workflow definitions, SLA rules and operating measures |
| [Frontend package configuration](https://github.com/DINO-XO/HR/blob/main/package.json) | React, routing and charting libraries |
| [Backend entry point](https://github.com/DINO-XO/HR/blob/main/server/index.js) | API routing for tickets, users, statistics, notifications and SLA management |
| [Backend package configuration](https://github.com/DINO-XO/HR/blob/main/server/package.json) | Express, SQLite and authentication libraries |

**Detailed business analysis:** [See the process map, KPI dictionary, user stories and proposed UAT checklist](case-studies/edudesk-business-analysis.md).

**Business-analysis lens:** define the ticket lifecycle, acceptance criteria for status transitions, SLA adherence, ticket age distribution, resolution time, and workload balancing. These are meaningful measures for a support team.

**Scope:** Prototype / development source. The existing README includes demo accounts; never use sample credentials or real student data in a live deployment. Production security and deployment have not been established here.

## 3. Medical Lab Booking Application

**Focus:** Full-stack integration, workflow analysis and data modeling  
**Source:** [Backend](https://github.com/DINO-XO/MEDICAL-LAB-BOOKING) · [Frontend](https://github.com/DINO-XO/MEDICAL-LAB-FRONT)

**Problem:** Patients and technicians need distinct workflows around lab test booking and reports.

**Approach:** The frontend defines login, registration, patient and technician dashboard routes, booking routes and patient report routes. The backend Maven configuration includes Spring Boot web, validation, security, JPA and a MySQL driver.

| Evidence | What it demonstrates |
| --- | --- |
| [Backend Maven configuration](https://github.com/DINO-XO/MEDICAL-LAB-BOOKING/blob/main/pom.xml) | Java 17 and Spring Boot dependencies |
| [Frontend routes](https://github.com/DINO-XO/MEDICAL-LAB-FRONT/blob/main/src/App.jsx) | Role-specific navigation and core user workflows |
| [Frontend package configuration](https://github.com/DINO-XO/MEDICAL-LAB-FRONT/blob/main/package.json) | React, Vite and API client tooling |

**Scope:** Development source; local setup, authentication, data handling and deployment need separate verification before this could be used with real medical records.

## 4. Personal Portfolio Website

**Focus:** Product presentation, UI development and project communication  
**Source:** [Portfolio website](https://github.com/DINO-XO/Portfolio)

**Problem:** Present education, technical skills and project experience to recruiters in a readable portfolio.

**Approach:** A component-based React application using Vite, Tailwind CSS and Framer Motion. The documented sections include skills, projects, education and contact information.

| Evidence | What it demonstrates |
| --- | --- |
| [Project documentation](https://github.com/DINO-XO/Portfolio/blob/main/README.md) | Project structure and setup instructions |
| [Projects component](https://github.com/DINO-XO/Portfolio/blob/main/src/components/Projects.jsx) | Structured presentation of project experience |
| [Package configuration](https://github.com/DINO-XO/Portfolio/blob/main/package.json) | Frontend technology choices and build commands |

**Scope:** Source repository, not a verified live website deployment.

## Further project evidence

The [AWS private-storage architecture and validation plan](case-studies/aws-private-storage.md) documents the learning exercise. The following résumé-listed learning and academic exercises have no verified dedicated source repository in this portfolio yet:

- **Flask CI/CD workflow:** Dockerized Flask, GitHub Actions testing, and planned EC2 deployment checks.
- **Hospital SQL reporting:** relational data across patient, staff, appointment and billing modules, with 8+ tables and 15+ reporting queries; source and results have not been independently checked.
- **Aadhaar awareness portal:** React, Java, Spring Boot and REST integration; investigated a mismatch between API output and frontend consumers.

Original source or deployment artifacts are not linked for these exercises until they become available.

*This portfolio overview describes the linked source and its documented scope. It does not claim production deployments, customer usage, or independently verified build results beyond the specific local test noted above.*
