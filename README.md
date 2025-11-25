# 📘 Onboarding Agent Knowledge Base Documentation


## 🏗️ Project Overview

What the project is about

The Customer Onboarding Portal is an enterprise-grade web application that digitizes and streamlines the process of onboarding new customers for ABC Bank. It enables administrators, approvers, and customers to interact through automated workflows for registration, KYC verification, document approval, and service activation.
The portal is designed to provide end-to-end automation, improved data accuracy, and faster customer activation by integrating with backend services and external systems through APIs.

Key team members and roles

Application Architect: Responsible for the overall design, technical roadmap, and system integration.

Developers (Frontend & Backend): Implement business logic, UI components, APIs, and integrations.

QA/Test Team: Conduct functional, regression, and non-functional testing.

Infra & DevOps Team: Manage environment setup, deployment, and monitoring.

Business Analysts: Define requirements and validate UAT results.

Product Owner / Scrum Master: Prioritize stories, conduct sprints, and manage delivery.

Technologies and frameworks

Frontend: React.js, JavaScript (Dojo for older modules), CKEditor

## Backend: Python (FastAPI), WebSphere (legacy), Java microservices (for external integration)

Database: DB2 with HADR setup

Automation & Tools: Docker, GitHub, SonarQube, Jira, IBM Watsonx Orchestrate

CI/CD: Jenkins or GitHub Actions integrated with Docker Compose

APIs: REST-based integration with JIRA, GitHub, and SonarQube

Project documentation

All official documentation is stored in Box under the folder:
/GlobalDocuments/CustomerOnboardingPortal/Documentation
This includes design documents, installation guides, architecture diagrams, and sprint notes.

High-level architecture

## The solution follows a three-tier architecture:

Frontend layer: React-based SPA hosted via NGINX or WebSphere.

Backend layer: FastAPI backend providing REST endpoints for admin approval, notifications, and API integrations.

Data & Integration layer: DB2 for data persistence; integration modules for external systems like FileNet, email gateway, and Watsonx-powered insights.
All services are containerized and orchestrated through Docker Compose for consistency across environments.

## 🖥️ Environment & Access

Environment access

Development: Full read-write access for developers.

UAT: Read-only access, primarily for testing and validation.
Access requests must be raised through the internal Service Request Portal or via the Infra Team email.

.env.example file

Located in the root directory of the GitHub repository under /customer-onboarding-portal/.env.example.
It contains sample variables such as database URL, API tokens, and SMTP configuration.

DB2 credentials and approvals

Access requires approval from the DBA team. Developers have full DB2 access in Dev, read-only in UAT, and restricted access in Prod.

GitHub repository connection

Repository: https://github.com/org/customer-onboarding-portal
Developers must be added to the GitHub team. Authentication is via a Personal Access Token (PAT) configured in the .env file.

Access issues

Jira/Box: Contact the Project Administrator or Infra Support Team.

GitHub: Raise a request with the DevOps lead for repository access.

## 🧰 Tools & Development Setup

Recommended IDEs and tools

Backend: VS Code or PyCharm

Frontend: Visual Studio Code

Database: DBeaver for DB2

APIs: Postman or cURL for testing endpoints

Containerization: Docker Desktop

Running the portal locally

Clone the repository.

Copy .env.example → .env and update credentials.

Run docker-compose up to start all containers.

Backend runs on port 8080; frontend on 3000.

Docker usage

## Yes — Docker is used for both local and deployment builds.
Run containers via:

docker-compose up --build

Dependencies

Backend dependencies: listed in backend/requirements.txt

Frontend dependencies: listed in frontend/package.json

API integrations setup

Each integration (JIRA, GitHub, SonarQube) uses a base URL and token in .env.
Example keys

JIRA_API_TOKEN=

GITHUB_TOKEN=

SONARQUBE_URL=

SONARQUBE_TOKEN=

## ⚙️ Codebase & Modules

Main modules

Admin Approval Flow: Handles approval/rejection of onboarding requests.

Email Notification Service: Sends notifications for registration and approvals.

Customer Registration Form: Captures applicant details and uploads KYC.

API Integration Layer: Connects with JIRA, GitHub, and SonarQube APIs.

Deployment Configuration: Manages environment variables, Docker setup, and CI/CD.

Suggested module for new developers

Start with Customer Registration Form — simple and UI-driven, helps understand form submission, backend validation, and data flow.

Admin Approval Flow

Implements backend logic (backend/routers/admin.py, approval_service.py) to route onboarding requests to approvers and record decisions in DB2.

Email Notification Service

Uses email_service.py to trigger emails based on workflow events like registration, approval, or rejection.

Frontend-backend communication

Handled through REST APIs.
Frontend components use frontend/src/services/api.js to call backend endpoints exposed via FastAPI.

## 🧪 Testing & Deployment

Testing approach

## Unit and integration tests for backend APIs (pytest)

Frontend UI tests via Jest

Non-functional testing: performance, load, and security via dedicated test suite

Automated testing

Scripts are located in /tests and executed via Docker pipeline (docker-compose -f docker-compose.test.yml up).

Build/deployment logs

Accessible in Jenkins or GitHub Actions under the customer-onboarding-portal pipeline dashboard.

UAT & Production environments

UAT: Hosted on internal staging servers for business validation.

Production: Deployed in QRS Private Cloud (AIX-based).

Monitoring and health

Application health is tracked via custom monitoring endpoints and log dashboards (Elastic Stack or Grafana).

## 📊 Process & Methodology

Development process

Follows Agile Scrum with 2-week sprints.
All work items are tracked in JIRA with linked GitHub commits.

Jira–GitHub linkage

Each GitHub commit message references a JIRA key (e.g., ONB-123: Implement Admin Approval).
This enables traceability between development activity and business requirements.

Sprint cadence

Each sprint includes planning, daily stand-ups, review, and retrospective sessions.

Code review and approval

All commits are reviewed through GitHub Pull Requests, requiring at least one reviewer approval before merging to main.

Sprint board and backlog

Located in JIRA → Boards → Customer Onboarding Portal (COP).
The backlog includes features, bugs, and enhancement stories categorized by module.

## 🧠 Learning & Growth

Documentation to start with

## Project Overview Document (Box/Documentation/Overview.pdf)

## Developer Setup Guide (Box/Documentation/SetupGuide.docx)

## API Integration Handbook (Box/Documentation/APIIntegration.docx)

Training resources

IBM Developer Portal: For WebSphere and FileNet basics

Internal Knowledge Hub: Tutorials on FastAPI, Docker, and CI/CD

New joiner tasks

## New developers are expected to:

Set up their local environment.

Run the onboarding workflow end-to-end in Dev.

Review code style and documentation guidelines.

Mentorship contacts

Technical Mentor: Assigned by team lead during onboarding.

Application Architect: For design clarifications.

BA/QA Leads: For functional context and test data setup.
