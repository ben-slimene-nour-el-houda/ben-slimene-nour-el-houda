<a id="top"></a>
<div align="center">

<img src="assets/banner.svg" alt="Banner: Nour El Houda Ben Slimène, Data Engineering, Cloud, DevOps" width="100%">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3000&pause=900&color=22D3EE&center=true&vCenter=true&width=600&lines=Building+resilient+cloud+platforms;Automating+infrastructure+with+IaC;Zero-trust+security+%26+high+availability;Applied+AI+%2F+MLOps">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3000&pause=900&color=2563EB&center=true&vCenter=true&width=600&lines=Building+resilient+cloud+platforms;Automating+infrastructure+with+IaC;Zero-trust+security+%26+high+availability;Applied+AI+%2F+MLOps" alt="Typing animation: resilient cloud platforms, infrastructure as code, zero-trust security and high availability, applied AI and MLOps">
</picture>

**Data Engineering student · Strong interest in Cloud & DevOps · Tunisia 🇹🇳**

[![About](https://img.shields.io/badge/👤%20About-1E3A8A?style=for-the-badge)](#about) [![Projects](https://img.shields.io/badge/Projects-1E3A8A?style=for-the-badge)](#projects) [![Stack](https://img.shields.io/badge/🧰%20Stack-1E3A8A?style=for-the-badge)](#stack) [![Activity](https://img.shields.io/badge/📊%20Activity-1E3A8A?style=for-the-badge)](#activity) [![Contact](https://img.shields.io/badge/✉️%20Contact-1E3A8A?style=for-the-badge)](#contact)

![Profile views](https://komarev.com/ghpvc/?username=ben-slimene-nour-el-houda&label=Profile%20views&color=2563EB&style=flat-square)

</div>

<a id="about"></a>
## 👤 About

```yaml
name:     Nour El Houda Ben Slimène
studying: Data Engineering · Faculty of Sciences of Sfax
location: Tunisia 🇹🇳
focus:    [Cloud & IaC, Networking & HA, DevOps, Observability, Security, MLOps]
open_to:  [Internships in Cloud, DevOps, Data & AI]
```

<a id="projects"></a>
## Projects

> 💡 Click **🔍 Architecture** under a project to open its diagram.

<table>
<tr>
<td width="42%" valign="top">
<a href="https://github.com/ben-slimene-nour-el-houda/felcloud">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/pin/?username=ben-slimene-nour-el-houda&repo=felcloud&bg_color=0B1020&title_color=58A6FF&text_color=E6EDF3&icon_color=22D3EE&border_color=1E3A8A">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=ben-slimene-nour-el-houda&repo=felcloud&bg_color=F6F8FA&title_color=0969DA&text_color=24292F&icon_color=2563EB&border_color=BFDBFE" alt="Felcloud repository card" width="100%">
</picture>
</a>
</td>
<td valign="top">
<h3>☁️ Felcloud</h3>
<b>Resilient OpenStack platform</b> for multi-tenant IP routing and automated sandbox lifecycle.<br><br>
🔁 HA gateways: HAProxy + Keepalived, VRRP failover<br>
🧮 Concurrency-safe IP address management<br>
🏗️ Pulumi/Go + Ansible automation<br>
📊 Operator dashboard in React + TypeScript<br><br>
<img src="https://img.shields.io/badge/OpenStack-ED1944?style=flat-square&logo=openstack&logoColor=white" alt="OpenStack"> <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go"> <img src="https://img.shields.io/badge/Pulumi-8A3391?style=flat-square&logo=pulumi&logoColor=white" alt="Pulumi"> <img src="https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white" alt="Ansible"><br>
<a href="https://github.com/ben-slimene-nour-el-houda/felcloud"><img src="https://img.shields.io/badge/View%20repository%20→-2563EB?style=for-the-badge" alt="View the Felcloud repository"></a>
</td>
</tr>
</table>

<details>
<summary>🔍 <b>Architecture</b></summary>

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

</details>

<table>
<tr>
<td width="42%" valign="top">
<a href="https://github.com/ben-slimene-nour-el-houda/zerotrust-cloud">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/pin/?username=ben-slimene-nour-el-houda&repo=zerotrust-cloud&bg_color=0B1020&title_color=58A6FF&text_color=E6EDF3&icon_color=22D3EE&border_color=1E3A8A">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=ben-slimene-nour-el-houda&repo=zerotrust-cloud&bg_color=F6F8FA&title_color=0969DA&text_color=24292F&icon_color=2563EB&border_color=BFDBFE" alt="Zero-Trust Cloud repository card" width="100%">
</picture>
</a>
</td>
<td valign="top">
<h3>🔐 Zero-Trust Cloud</h3>
<b>Bank-style mini-cloud</b> built on default-deny networking and short-lived workload identities.<br><br>
🔑 Mutual TLS across all services<br>
⏱️ SPIFFE short-lived identities<br>
🚫 Fail-closed certificate revocation<br>
🧱 nftables isolation + WireGuard<br><br>
<img src="https://img.shields.io/badge/mTLS-2563EB?style=flat-square" alt="mTLS"> <img src="https://img.shields.io/badge/SPIFFE-1E3A8A?style=flat-square" alt="SPIFFE"> <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform"> <img src="https://img.shields.io/badge/WireGuard-88171A?style=flat-square&logo=wireguard&logoColor=white" alt="WireGuard"><br>
<a href="https://github.com/ben-slimene-nour-el-houda/zerotrust-cloud"><img src="https://img.shields.io/badge/View%20repository%20→-2563EB?style=for-the-badge" alt="View the Zero-Trust Cloud repository"></a>
</td>
</tr>
</table>

<details>
<summary>🔍 <b>Architecture</b></summary>

```mermaid
flowchart LR
    CA[SPIFFE CA] -->|short-lived identity| A[Service A]
    CA -->|short-lived identity| B[Service B]
    A <-->|mTLS over WireGuard| B
    B --> DB[(PostgreSQL)]
    CA -.->|revocation, fail-closed| A
```

</details>

<table>
<tr>
<td width="42%" valign="top">
<a href="https://github.com/ben-slimene-nour-el-houda/sentinel-observability">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/pin/?username=ben-slimene-nour-el-houda&repo=sentinel-observability&bg_color=0B1020&title_color=58A6FF&text_color=E6EDF3&icon_color=22D3EE&border_color=1E3A8A">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=ben-slimene-nour-el-houda&repo=sentinel-observability&bg_color=F6F8FA&title_color=0969DA&text_color=24292F&icon_color=2563EB&border_color=BFDBFE" alt="Sentinel Observability repository card" width="100%">
</picture>
</a>
</td>
<td valign="top">
<h3>📡 Sentinel Observability</h3>
<b>NoSQL observability for microservices</b>: detects an incident, explains it with evidence from four databases, and fixes it with one approval. Academic team project built around the OpenTelemetry Demo.<br><br>
🗄️ Polyglot persistence: Redis, MongoDB, Neo4j, Elasticsearch<br>
📨 Kafka pipeline for metrics, traces, and logs<br>
🔎 Z-score detection + LLM root-cause report<br>
✅ Human-approved rollback with full audit trail<br><br>
<img src="https://img.shields.io/badge/OpenTelemetry-F5A800?style=flat-square&logo=opentelemetry&logoColor=white" alt="OpenTelemetry"> <img src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka"> <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB"> <img src="https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white" alt="Neo4j"> <img src="https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white" alt="Elasticsearch"> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis"><br>
<a href="https://github.com/ben-slimene-nour-el-houda/sentinel-observability"><img src="https://img.shields.io/badge/View%20repository%20→-2563EB?style=for-the-badge" alt="View the Sentinel Observability repository"></a>
</td>
</tr>
</table>

<details>
<summary>🔍 <b>Architecture</b></summary>

```mermaid
flowchart LR
    Shop[OpenTelemetry Demo<br>~15 microservices] --> Kafka[Apache Kafka]
    Kafka --> Redis[(Redis<br>live KPIs)]
    Kafka --> Mongo[(MongoDB<br>history, incidents)]
    Kafka --> Neo[(Neo4j<br>service graph)]
    Kafka --> ES[(Elasticsearch<br>logs)]
    Redis --> Detect[Z-score detector]
    Detect --> Analyze[LLM analyzer<br>evidence from 4 DBs]
    Analyze --> Approve{Operator approval}
    Approve --> Fix[Feature-flag rollback]
```

</details>

<table>
<tr>
<td width="42%" valign="top">
<a href="https://github.com/ben-slimene-nour-el-houda/brain-tumor-mlops">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/pin/?username=ben-slimene-nour-el-houda&repo=brain-tumor-mlops&bg_color=0B1020&title_color=58A6FF&text_color=E6EDF3&icon_color=22D3EE&border_color=1E3A8A">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=ben-slimene-nour-el-houda&repo=brain-tumor-mlops&bg_color=F6F8FA&title_color=0969DA&text_color=24292F&icon_color=2563EB&border_color=BFDBFE" alt="Brain Tumour MLOps repository card" width="100%">
</picture>
</a>
</td>
<td valign="top">
<h3>🧠 Brain Tumour MLOps</h3>
<b>Reproducible pipeline</b> classifying meningioma, glioma, and pituitary tumours from MRI images.<br><br>
🔬 Comparative CNN architecture study<br>
📈 Experiment tracking and model lifecycle<br>
🎛️ Hyperparameter tuning with Optuna<br>
 FastAPI + Gradio deployment<br><br>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"> <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white" alt="MLflow"> <img src="https://img.shields.io/badge/DVC-945DD6?style=flat-square&logo=dvc&logoColor=white" alt="DVC"> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"><br>
<a href="https://github.com/ben-slimene-nour-el-houda/brain-tumor-mlops"><img src="https://img.shields.io/badge/View%20repository%20→-2563EB?style=for-the-badge" alt="View the Brain Tumour MLOps repository"></a>
</td>
</tr>
</table>

<details>
<summary>🔍 <b>Pipeline</b></summary>

```mermaid
flowchart LR
    MRI[MRI data<br>versioned with DVC] --> Train[PyTorch CNNs<br>Optuna tuning]
    Train --> Track[MLflow tracking]
    Track --> Serve[FastAPI + Gradio]
    CI[GitHub Actions] --> Train
```

</details>

<div align="right"><sub><a href="#top">⬆ Back to top</a></sub></div>

<a id="stack"></a>
## 🧰 Stack

<sub>The tools I use to design, automate, secure, and ship.</sub>

<table>
<tr>
<td width="26%" valign="middle"><b>☁️ Cloud & IaC</b><br><sub>Platforms as code</sub></td>
<td valign="middle">
<img src="https://img.shields.io/badge/-OpenStack-1E3A8A?style=flat-square&logo=openstack&logoColor=22D3EE" alt="OpenStack"> <img src="https://img.shields.io/badge/-Docker-1E3A8A?style=flat-square&logo=docker&logoColor=22D3EE" alt="Docker"> <img src="https://img.shields.io/badge/-Kubernetes-1E3A8A?style=flat-square&logo=kubernetes&logoColor=22D3EE" alt="Kubernetes"> <img src="https://img.shields.io/badge/-Terraform-1E3A8A?style=flat-square&logo=terraform&logoColor=22D3EE" alt="Terraform"> <img src="https://img.shields.io/badge/-Pulumi-1E3A8A?style=flat-square&logo=pulumi&logoColor=22D3EE" alt="Pulumi">
</td>
</tr>
<tr>
<td valign="middle"><b>🌐 Networking & HA</b><br><sub>Failover and isolation</sub></td>
<td valign="middle">
<img src="https://img.shields.io/badge/-HAProxy-1E3A8A?style=flat-square&logo=haproxy&logoColor=22D3EE" alt="HAProxy"> <img src="https://img.shields.io/badge/-Keepalived-1E3A8A?style=flat-square" alt="Keepalived"> <img src="https://img.shields.io/badge/-VRRP-1E3A8A?style=flat-square" alt="VRRP"> <img src="https://img.shields.io/badge/-nftables-1E3A8A?style=flat-square&logo=linux&logoColor=22D3EE" alt="nftables"> <img src="https://img.shields.io/badge/-WireGuard-1E3A8A?style=flat-square&logo=wireguard&logoColor=22D3EE" alt="WireGuard">
</td>
</tr>
<tr>
<td valign="middle"><b>⚙️ Automation & CI/CD</b><br><sub>Provisioning, pipelines</sub></td>
<td valign="middle">
<img src="https://img.shields.io/badge/-Ansible-1E3A8A?style=flat-square&logo=ansible&logoColor=22D3EE" alt="Ansible"> <img src="https://img.shields.io/badge/-Bash-1E3A8A?style=flat-square&logo=gnubash&logoColor=22D3EE" alt="Bash"> <img src="https://img.shields.io/badge/-GitHub%20Actions-1E3A8A?style=flat-square&logo=githubactions&logoColor=22D3EE" alt="GitHub Actions">
</td>
</tr>
<tr>
<td valign="middle"><b>📡 Observability & Streaming</b><br><sub>Telemetry, events, load tests</sub></td>
<td valign="middle">
<img src="https://img.shields.io/badge/-OpenTelemetry-1E3A8A?style=flat-square&logo=opentelemetry&logoColor=22D3EE" alt="OpenTelemetry"> <img src="https://img.shields.io/badge/-Apache%20Kafka-1E3A8A?style=flat-square&logo=apachekafka&logoColor=22D3EE" alt="Apache Kafka"> <img src="https://img.shields.io/badge/-Grafana%20k6-1E3A8A?style=flat-square&logo=k6&logoColor=22D3EE" alt="Grafana k6">
</td>
</tr>
<tr>
<td valign="middle"><b>🔐 Security</b><br><sub>Zero-trust identity</sub></td>
<td valign="middle">
<img src="https://img.shields.io/badge/-Mutual%20TLS-1E3A8A?style=flat-square" alt="Mutual TLS"> <img src="https://img.shields.io/badge/-SPIFFE-1E3A8A?style=flat-square" alt="SPIFFE"> <img src="https://img.shields.io/badge/-Zero%20Trust-1E3A8A?style=flat-square" alt="Zero Trust">
</td>
</tr>
<tr>
<td valign="middle"><b>🧠 AI & MLOps</b><br><sub>Models and lifecycle</sub></td>
<td valign="middle">
<img src="https://img.shields.io/badge/-PyTorch-1E3A8A?style=flat-square&logo=pytorch&logoColor=22D3EE" alt="PyTorch"> <img src="https://img.shields.io/badge/-scikit--learn-1E3A8A?style=flat-square&logo=scikitlearn&logoColor=22D3EE" alt="scikit-learn"> <img src="https://img.shields.io/badge/-MLflow-1E3A8A?style=flat-square&logo=mlflow&logoColor=22D3EE" alt="MLflow"> <img src="https://img.shields.io/badge/-DVC-1E3A8A?style=flat-square&logo=dvc&logoColor=22D3EE" alt="DVC"> <img src="https://img.shields.io/badge/-Optuna-1E3A8A?style=flat-square" alt="Optuna"> <img src="https://img.shields.io/badge/-Gradio-1E3A8A?style=flat-square&logo=gradio&logoColor=22D3EE" alt="Gradio">
</td>
</tr>
<tr>
<td valign="middle"><b>💻 Languages</b><br><sub>Systems, web, data</sub></td>
<td valign="middle">
<img src="https://img.shields.io/badge/-Python-1E3A8A?style=flat-square&logo=python&logoColor=22D3EE" alt="Python"> <img src="https://img.shields.io/badge/-Go-1E3A8A?style=flat-square&logo=go&logoColor=22D3EE" alt="Go"> <img src="https://img.shields.io/badge/-TypeScript-1E3A8A?style=flat-square&logo=typescript&logoColor=22D3EE" alt="TypeScript"> <img src="https://img.shields.io/badge/-JavaScript-1E3A8A?style=flat-square&logo=javascript&logoColor=22D3EE" alt="JavaScript">
</td>
</tr>
<tr>
<td valign="middle"><b>🧩 Apps & APIs</b><br><sub>Dashboards, services</sub></td>
<td valign="middle">
<img src="https://img.shields.io/badge/-React-1E3A8A?style=flat-square&logo=react&logoColor=22D3EE" alt="React"> <img src="https://img.shields.io/badge/-FastAPI-1E3A8A?style=flat-square&logo=fastapi&logoColor=22D3EE" alt="FastAPI"> <img src="https://img.shields.io/badge/-Streamlit-1E3A8A?style=flat-square&logo=streamlit&logoColor=22D3EE" alt="Streamlit"> <img src="https://img.shields.io/badge/-REST%20APIs-1E3A8A?style=flat-square" alt="REST APIs">
</td>
</tr>
<tr>
<td valign="middle"><b>🗄️ Data</b><br><sub>Relational, document, graph, search</sub></td>
<td valign="middle">
<img src="https://img.shields.io/badge/-PostgreSQL-1E3A8A?style=flat-square&logo=postgresql&logoColor=22D3EE" alt="PostgreSQL"> <img src="https://img.shields.io/badge/-SQLite-1E3A8A?style=flat-square&logo=sqlite&logoColor=22D3EE" alt="SQLite"> <img src="https://img.shields.io/badge/-Redis-1E3A8A?style=flat-square&logo=redis&logoColor=22D3EE" alt="Redis"> <img src="https://img.shields.io/badge/-MongoDB-1E3A8A?style=flat-square&logo=mongodb&logoColor=22D3EE" alt="MongoDB"> <img src="https://img.shields.io/badge/-Neo4j-1E3A8A?style=flat-square&logo=neo4j&logoColor=22D3EE" alt="Neo4j"> <img src="https://img.shields.io/badge/-Elasticsearch-1E3A8A?style=flat-square&logo=elasticsearch&logoColor=22D3EE" alt="Elasticsearch">
</td>
</tr>
</table>

<div align="right"><sub><a href="#top">⬆ Back to top</a></sub></div>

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
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=ben-slimene-nour-el-houda&bg_color=0B1020&color=E6EDF3&line=2563EB&point=22D3EE&area=true&hide_border=true">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=ben-slimene-nour-el-houda&bg_color=F6F8FA&color=24292F&line=2563EB&point=0969DA&area=true&hide_border=true" alt="Contribution activity graph" width="100%">
</picture>
</div>

<div align="right"><sub><a href="#top">⬆ Back to top</a></sub></div>

<a id="contact"></a>
## ✉️ Contact

<div align="center">

**Looking for a cloud, DevOps, AI, or data intern? Let's talk.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-2563EB?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ben-slimene-nour-el-houda/) [![Email](https://img.shields.io/badge/Email-Contact-1E3A8A?style=for-the-badge&logo=gmail&logoColor=white)](mailto:benslimenenouralhouda@gmail.com)

<sub>Automating resilient infrastructure and building practical intelligent systems.</sub>

</div>
