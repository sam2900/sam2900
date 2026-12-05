# 👋 Hi, I'm Saksham Mathur

**Software Development Engineer @ AB InBev GCC** · Bengaluru, India

I build and ship production systems end to end: Java/Spring Boot and Python backends, React and React Native clients, and the Kubernetes and CI/CD plumbing that gets them to users reliably. I like work where performance, reliability and developer experience all matter.

---

## 🔧 Tech Stack

| Area | Tools |
|---|---|
| **Languages** | Java, Python, JavaScript, TypeScript, Bash |
| **Backend** | Spring Boot, FastAPI, Node.js, Express |
| **Frontend / Mobile** | React, React Native (offline-first) |
| **Data** | PostgreSQL, MongoDB, MySQL |
| **Cloud & DevOps** | Azure (AKS, Blob Storage), Docker, Kubernetes, GitHub Actions, Azure DevOps, Jenkins, Ansible |
| **Security in CI/CD** | SonarQube, Snyk, GitGuardian, Orca, Apiiro |
| **Observability** | Datadog, Firebase Analytics |
| **Currently refreshing** | Terraform, AWS |

---

## 🚀 What I've Built

### 🎓 Enterprise Learning & Assessment Platform
*React · FastAPI · Spring Boot · Azure*

- **Problem:** Video playback required downloading the whole file to the browser first, which took about a minute and generated roughly 10 support tickets a day. Uploads routed through the backend kept timing out.
- **Solution:** First tried chunked streaming through the backend, but it bottlenecked the server. I switched to direct Blob Storage streaming and uploads using short-lived SAS URLs, so the backend only issues access and never touches the bytes.
- **Impact:** Playback tickets dropped to zero, large (1 GB) videos start quickly, upload timeouts disappeared, and the platform handles hundreds of concurrent users.
- **Learned:** Keep heavy data off your application servers. Measure the bottleneck before adding complexity, because my first fix moved the problem instead of removing it.

### 💼 Sales Promotions & Payments Platform
*Node.js · ERP integration*

- **Problem:** Promo deals were raised in Excel, and payments were processed through thousands of manual journal entries. It was slow, error-prone and hard to audit.
- **Solution:** Built a web app for raising SKU-level promotions, tracking actual sales volume against targets, and automatically triggering payments in the ERP through an integration.
- **Impact:** Eliminated thousands of manual entries and rolled out nationwide.
- **Learned:** Integrating with systems owned by other teams means designing around contracts, failure handling and reconciliation, not just the happy path.

### 📱 Offline-First Field & Event Management Apps
*React Native · Spring Boot*

- **Problem:** Field teams in low-connectivity areas couldn't reliably plan events, assign tasks or track productivity.
- **Solution:** Built offline-first mobile apps that work without a connection and sync when it returns, backed by a Spring Boot service.
- **Impact:** Reliable use in the field and visibility into roughly $500K of event budgets.
- **Learned:** Offline-first changes the whole design: local state, sync and conflict handling come first, and the UI follows.

### ⚙️ Platform, DevSecOps & Internal Tooling
*AKS · GitHub Actions · Azure DevOps · Datadog*

- **Problem:** Manual deployments, scattered security checks and fragile script chains slowed teams down.
- **Solution:** Designed microservice architecture and infra diagrams for AKS, added automated scanning (SAST, dependency, secrets and container checks) to CI/CD, and built CLI tools and a heartbeat and log-shipping agent.
- **Impact:** A recurring manual workflow dropped from about a week to about a day, security checks now run on every pipeline, and services have observability from day one.
- **Learned:** Good tooling removes steps people have to remember. Automate the boring parts and make the secure path the easy one.
---

## 📂 Open Source & Side Projects

*(Add your new public repos here. Ideas below.)*

---

## 📫 Let's Connect
- 💼 [LinkedIn](https://www.linkedin.com/in/saksham-mathur-91b832251/)
- 📧 sakshammathur0829@gmail.com

---

<!-- Optional: keep or drop the stats cards -->
![GitHub stats](https://github-readme-stats.vercel.app/api?username=sam2900&show_icons=true&theme=radical)