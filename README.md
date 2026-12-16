<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:0B1020,100:2563EB&height=180&section=header&text=Nour%20El%20Houda%20Ben%20Slim%C3%A8ne&fontSize=34&fontColor=F8FAFC&animation=fadeIn">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:EFF6FF,100:93C5FD&height=180&section=header&text=Nour%20El%20Houda%20Ben%20Slim%C3%A8ne&fontSize=34&fontColor=1E3A8A&animation=fadeIn" alt="Banner with the name Nour El Houda Ben Slimène">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3000&pause=900&color=22D3EE&center=true&vCenter=true&width=600&lines=Cloud+%26+DevOps+Engineer+in+the+making;Security+%26+High+Availability;Applied+AI+%2F+MLOps">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3000&pause=900&color=2563EB&center=true&vCenter=true&width=600&lines=Cloud+%26+DevOps+Engineer+in+the+making;Security+%26+High+Availability;Applied+AI+%2F+MLOps" alt="Typing animation: Cloud and DevOps, security and high availability, applied AI and MLOps">
</picture>

**Data Science Engineering student · Sfax, Tunisia 🇹🇳**

[👤 About](#about) · [🚀 Projects](#projects) · [🧰 Stack](#stack) · [📊 Activity](#activity) · [✉️ Contact](#contact)

</div>

<a id="about"></a>
## 👤 About

I build resilient cloud platforms, automated infrastructure, and applied AI systems.

- 🎓 **Studying:** Data Science Engineering, Faculty of Sciences of Sfax
- ☁️ **Focus:** OpenStack, networking and high availability, DevOps and IaC, security, MLOps
- 🎯 **Open to:** Cloud, DevOps, and AI internships

<a id="projects"></a>
## 🚀 Projects

### ☁️ [Felcloud](https://github.com/ben-slimene-nour-el-houda/felcloud)
Resilient OpenStack platform for multi-tenant IP routing and automated sandbox lifecycle.

![OpenStack](https://img.shields.io/badge/OpenStack-ED1944?style=flat-square&logo=openstack&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![Pulumi](https://img.shields.io/badge/Pulumi-8A3391?style=flat-square&logo=pulumi&logoColor=white) ![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white) ![React](https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white)

<details>
<summary>🔍 Architecture & details</summary>

```mermaid
flowchart LR
    Client[Tenant traffic] --> VIP{{Virtual IP}}
    VIP --> GW1[Active gateway<br>HAProxy + Keepalived]
    VIP -.->|VRRP failover| GW2[Standby gateway<br>HAProxy + Keepalived]
    GW1 --> Cloud[OpenStack]
    GW2 -.-> Cloud
    IaC[Pulumi/Go + Ansible] -->|provisions| Cloud
    Cloud --> IPAM[Concurrency-safe IPAM]
    Cloud --> Sandbox[Sandbox lifecycle]
```

- HAProxy and Keepalived gateways with VRRP failover
- Concurrency-safe IP address management
- Automated infrastructure and sandbox lifecycle
- Operator dashboard in React and TypeScript

</details>

### 🔐 [Zero-Trust Cloud](https://github.com/ben-slimene-nour-el-houda/zerotrust-cloud)
Bank-style mini-cloud built on default-deny networking and short-lived workload identities.

![mTLS](https://img.shields.io/badge/mTLS-2563EB?style=flat-square) ![SPIFFE](https://img.shields.io/badge/SPIFFE-0B1020?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=flat-square&logo=wireguard&logoColor=white) ![nftables](https://img.shields.io/badge/nftables-2563EB?style=flat-square&logo=linux&logoColor=white)

<details>
<summary>🔍 Architecture & details</summary>

```mermaid
flowchart LR
    CA[SPIFFE CA] -->|short-lived identity| A[Service A]
    CA -->|short-lived identity| B[Service B]
    A <-->|mTLS over WireGuard| B
    B --> DB[(PostgreSQL)]
    CA -.->|revocation, fail-closed| A
```

- Mutual TLS across services
- SPIFFE-based, short-lived identities
- Fail-closed certificate revocation
- Terraform and Ansible automation, nftables isolation

</details>

### 🧠 [Brain Tumour MLOps](https://github.com/ben-slimene-nour-el-houda/brain-tumor-mlops)
Reproducible pipeline to classify meningioma, glioma, and pituitary tumours from MRI images.

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white) ![DVC](https://img.shields.io/badge/DVC-945DD6?style=flat-square&logo=dvc&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

<details>
<summary>🔍 Pipeline & details</summary>

```mermaid
flowchart LR
    MRI[MRI data<br>versioned with DVC] --> Train[PyTorch CNNs<br>Optuna tuning]
    Train --> Track[MLflow tracking]
    Track --> Serve[FastAPI + Gradio]
    CI[GitHub Actions] --> Train
```

- Comparative CNN architecture study
- PyTorch and scikit-learn workflows
- Experiment tracking and model lifecycle tooling
- Gradio and FastAPI deployment interfaces

</details>

### 🤖 [Felcloud AI Support Agent](https://github.com/ben-slimene-nour-el-houda/felcloud-ai-support-agent)
Python-based AI support agent designed for the Felcloud ecosystem.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

<a id="stack"></a>
## 🧰 Stack

| | |
| :-- | :-- |
| ☁️ **Cloud & IaC** | ![OpenStack](https://img.shields.io/badge/OpenStack-ED1944?style=flat-square&logo=openstack&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![Pulumi](https://img.shields.io/badge/Pulumi-8A3391?style=flat-square&logo=pulumi&logoColor=white) |
| 🌐 **Networking** | ![HAProxy](https://img.shields.io/badge/HAProxy-0B1020?style=flat-square&logo=haproxy&logoColor=white) ![Keepalived](https://img.shields.io/badge/Keepalived%20·%20VRRP-2563EB?style=flat-square) ![nftables](https://img.shields.io/badge/nftables-0B1020?style=flat-square&logo=linux&logoColor=white) ![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=flat-square&logo=wireguard&logoColor=white) |
| ⚙️ **Automation** | ![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |
| 💻 **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| 🧠 **AI & MLOps** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white) ![DVC](https://img.shields.io/badge/DVC-945DD6?style=flat-square&logo=dvc&logoColor=white) ![Optuna](https://img.shields.io/badge/Optuna-2563EB?style=flat-square) ![Gradio](https://img.shields.io/badge/Gradio-F97316?style=flat-square&logo=gradio&logoColor=white) |
| 🔐 **Security** | ![mTLS](https://img.shields.io/badge/Mutual%20TLS-2563EB?style=flat-square) ![SPIFFE](https://img.shields.io/badge/SPIFFE-0B1020?style=flat-square) ![Zero Trust](https://img.shields.io/badge/Zero%20Trust-2563EB?style=flat-square) |
| 🗄️ **Apps & data** | ![React](https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) |

<a id="activity"></a>
## 📊 Activity

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=ben-slimene-nour-el-houda&show_icons=true&hide_border=true&bg_color=0B1020&title_color=58A6FF&text_color=E6EDF3&icon_color=22D3EE">
  <img src="https://github-readme-stats.vercel.app/api?username=ben-slimene-nour-el-houda&show_icons=true&hide_border=true&bg_color=F6F8FA&title_color=0969DA&text_color=24292F&icon_color=2563EB" alt="GitHub stats" width="49%">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=ben-slimene-nour-el-houda&layout=compact&hide_border=true&bg_color=0B1020&title_color=58A6FF&text_color=E6EDF3">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ben-slimene-nour-el-houda&layout=compact&hide_border=true&bg_color=F6F8FA&title_color=0969DA&text_color=24292F" alt="Most-used languages" width="49%">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=ben-slimene-nour-el-houda&hide_border=true&background=0B1020&ring=2563EB&fire=22D3EE&currStreakLabel=E6EDF3&sideLabels=94A3B8&dates=94A3B8">
  <img src="https://streak-stats.demolab.com?user=ben-slimene-nour-el-houda&hide_border=true&background=F6F8FA&ring=2563EB&fire=22D3EE&currStreakLabel=24292F&sideLabels=57606A&dates=57606A" alt="Contribution streak" width="70%">
</picture>
</div>

<a id="contact"></a>
## ✉️ Contact

<div align="center">

Looking for a cloud, DevOps, or AI intern? Let's talk.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-2563EB?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ben-slimene-nour-el-houda/) [![Email](https://img.shields.io/badge/Email-Contact-0B1020?style=for-the-badge&logo=gmail&logoColor=white)](mailto:benslimenenouralhouda@gmail.com)

<sub>Automating resilient infrastructure and building practical intelligent systems.</sub>

</div>
