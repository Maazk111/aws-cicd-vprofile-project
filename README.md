# 🚀 AWS CI/CD Project — VProfile Application

## 📘 Overview


This repository showcases a **complete, cloud-native CI/CD pipeline on AWS**, automating the end-to-end deployment of the **VProfile web application**.

It demonstrates how to integrate **Bitbucket (Source Control)** with **AWS Developer Tools** — including **CodeBuild**, **CodePipeline**, and **Elastic Beanstalk** — to achieve seamless, automated delivery from commit to production.

The project reflects real-world **DevOps workflows** emphasizing **infrastructure automation**, **continuous integration**, and **continuous deployment** in a scalable, managed AWS environment.

💼 *This project was built as part of my DevOps learning journey to demonstrate real-world AWS CI/CD automation and deployment skills.*

---

## 🏗️ Architecture

<p align="center">
  <img src="images/diagram.png" width="850" alt="AWS CI/CD Pipeline Architecture"/>
</p>

### **Architecture Flow**
1. **Developer** commits source code to **Bitbucket repository**.
2. **AWS CodePipeline** connects via **CodeConnection** to fetch source from Bitbucket.
3. **AWS CodeBuild** compiles, runs unit tests, and generates an artifact (`.war`).
4. **S3** bucket stores build artifacts securely.
5. **AWS CodeDeploy** triggers deployment to **Elastic Beanstalk environment**.
6. **Elastic Beanstalk** hosts the Java app and connects to **RDS MySQL database** backend.

---

## ⚙️ Tech Stack

| **Category** | **Tool / Service** | **Description** |
|---------------|--------------------|-----------------|
| **Version Control** | 🧩 Bitbucket | Hosts source code and triggers pipeline via commit events |
| **Build Automation** | ⚙️ AWS CodeBuild | Compiles code, replaces DB configs, and generates deployable artifacts |
| **Orchestration** | 🔁 AWS CodePipeline | Automates build, test, and deployment workflows |
| **Deployment** | ☁️ AWS Elastic Beanstalk | Deploys and manages the application environment (EC2 + Load Balancer + Auto Scaling) |
| **Database** | 🗄️ Amazon RDS (MySQL) | Backend database for the VProfile application |
| **Storage** | 📦 Amazon S3 | Artifact repository for build outputs |
| **Monitoring** | 📊 Amazon CloudWatch | Captures build and deployment logs |
| **Authentication** | 🔐 IAM Roles & Policies | Manages permissions between AWS services |
| **Language / Platform** | ☕ Java (Tomcat 10 + Corretto 17) | Runtime environment for the application |
| **Build Tool** | 🧰 Maven 3.9 | Java dependency management and artifact packaging |

---

## 🧩 CI/CD Pipeline Flow

### **1️⃣ Source Stage — Bitbucket**
- Developers push commits to the **aws-ci** branch.
- Bitbucket triggers the **AWS CodePipeline** automatically using a webhook.

### **2️⃣ Build Stage — AWS CodeBuild**
- Fetches the source code from Bitbucket.
- Executes the `buildspec.yml` file:
    - Installs JDK 17 and Maven.
    - Replaces database credentials in `application.properties` using `sed`.
    - Builds and packages the `.war` artifact.
    - Uploads the artifact to the S3 bucket.

### **3️⃣ Deploy Stage — AWS Elastic Beanstalk**
- Automatically retrieves the artifact from S3.
- Deploys it to a load-balanced Beanstalk environment with two EC2 instances.
- Uses **Rolling Updates (50%)** to ensure zero downtime.

### **4️⃣ Database Integration — AWS RDS**
- The application connects to **RDS** via JDBC connection properties updated during the build.
- Schema and tables initialized through SQL migration script (`db_backup.sql`).

### **5️⃣ Continuous Delivery**
- Every new commit to Bitbucket triggers the pipeline → rebuilds → redeploys automatically.

---

## 🔗 Source Code
🔹 **Bitbucket Repository:** [VProfile App Source](https://bitbucket.org/aws-cicd-project-devops/aws-cicd-vprofile-project/src/main/)  
Contains the original Java project (`pom.xml`, `src`, and `Jenkinsfile` equivalent build specifications).

---

## 📸 Project Snapshots
<p align="center">
  <img src="images/1.png" width="800" alt="CodeCommit Setup"/>
  <br><em>🧩 CodeBuild Execution & Fix Verification</em>
</p>

<p align="center">
  <img src="images/2.png" width="800" alt="CodeCommit Setup"/>
  <br><em>✅ Successful CodeBuild Execution</em>
</p>

<p align="center">
  <img src="images/3.png" width="800" alt="CodeBuild Configuration"/>
  <br><em>🔁 CodePipeline Configuration & Stage Setup</em>
</p>

<p align="center">
  <img src="images/4.png" width="800" alt="CodePipeline Review"/>
  <br><em>🔁 CodePipeline Configuration & Stage Setup</em>
</p>

<p align="center">
  <img src="images/5.png" width="800" alt="CodePipeline Running"/>
  <br><em>⚙️ End-to-End CI/CD Execution — Source → Build → Deploy</em>
</p>

<p align="center">
  <img src="images/6.png" width="800" alt="CodeBuild Logs"/>
  <br><em>🌐 Deployed Application on AWS Elastic Beanstalk</em>
</p>

<p align="center">
  <img src="images/7.png" width="800" alt="Final Deployment"/>
  <br><em>🚀 Automated Trigger via Bitbucket Commit</em>
</p>

---

## 🧠 Key Learnings & Skill Demonstration

| **Category** | **Skills & Concepts Demonstrated** |
|---------------|----------------------------------|
| **CI/CD Automation** | Designed a fully automated pipeline from code commit to deployment. |
| **AWS Developer Tools** | Integrated CodeCommit, CodeBuild, CodeDeploy, and CodePipeline. |
| **Infrastructure as Code Mindset** | Managed deployments and builds using AWS-managed automation. |
| **Build & Release Engineering** | Automated artifact creation and delivery using CodeBuild + S3. |
| **Application Hosting** | Deployed scalable application using Elastic Beanstalk + RDS. |
| **Security & IAM** | Configured service roles and permissions for secure CI/CD execution. |
| **Troubleshooting** | Debugged build failures, IAM permission issues, and deployment rollbacks. |

---

## 🧰 Tools & Technologies

| **Category** | **Tools / Services** |
|---------------|----------------------|
| **Cloud Platform** | AWS |
| **CI/CD Tools** | CodeCommit, CodeBuild, CodeDeploy, CodePipeline |
| **Application Hosting** | Elastic Beanstalk |
| **Database** | Amazon RDS (MySQL) |
| **Source Control** | Bitbucket |
| **Build Tool** | Maven |
| **Languages** | Java, XML, YAML |
| **Automation Concepts** | Continuous Integration, Continuous Deployment, Artifact Management |

---

## ✅ Key Features

- 🔄 Fully automated CI/CD pipeline (**Bitbucket → CodePipeline → CodeBuild → Beanstalk**)
- ☁️ Managed AWS services — no manual server provisioning
- 🔐 Secure IAM-based integration between all AWS components
- 📦 Artifact versioning and storage in **S3**
- 💾 Persistent database on **Amazon RDS (MySQL)**
- 🧠 Rolling deployment strategy ensuring **zero downtime**
- 🧩 Parameterization through **buildspec.yml** for easy environment updates
- 📊 Comprehensive **CloudWatch logging** for builds and deploys


---
## 🧹 Cleanup & Cost Management

- Deleted RDS, Beanstalk, and S3 artifacts post-verification.
- IAM roles retained for reuse.
- Bitbucket repository remains as source control.

---
## 🏁 Summary

This project reflects **hands-on experience** in building production-level CI/CD pipelines using **AWS-native services**, following **DevOps best practices** — from source control to cloud deployment — enabling recruiters to assess **practical automation** and **AWS expertise**.


