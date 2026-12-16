<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:0B1020,100:2563EB&height=200&section=header&text=Nour%20El%20Houda%20Ben%20Slim%C3%A8ne&fontSize=34&fontColor=F8FAFC&animation=fadeIn&fontAlignY=38&desc=Data%20Engineering%20%C2%B7%20Cloud%20%C2%B7%20DevOps&descSize=18&descColor=22D3EE&descAlignY=58">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:EFF6FF,100:93C5FD&height=200&section=header&text=Nour%20El%20Houda%20Ben%20Slim%C3%A8ne&fontSize=34&fontColor=1E3A8A&animation=fadeIn&fontAlignY=38&desc=Data%20Engineering%20%C2%B7%20Cloud%20%C2%B7%20DevOps&descSize=18&descColor=2563EB&descAlignY=58" alt="Banner: Nour El Houda Ben Slimène, Data Engineering, Cloud, DevOps">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3000&pause=900&color=22D3EE&center=true&vCenter=true&width=600&lines=Building+resilient+cloud+platforms;Automating+infrastructure+with+IaC;Zero-trust+security+%26+high+availability;Applied+AI+%2F+MLOps">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3000&pause=900&color=2563EB&center=true&vCenter=true&width=600&lines=Building+resilient+cloud+platforms;Automating+infrastructure+with+IaC;Zero-trust+security+%26+high+availability;Applied+AI+%2F+MLOps" alt="Typing animation: resilient cloud platforms, infrastructure as code, zero-trust security and high availability, applied AI and MLOps">
</picture>

![Cloud](https://img.shields.io/badge/☁️_Cloud-2563EB?style=for-the-badge) ![DevOps](https://img.shields.io/badge/🔁_DevOps-0B1020?style=for-the-badge) ![Security](https://img.shields.io/badge/🔐_Security-2563EB?style=for-the-badge) ![MLOps](https://img.shields.io/badge/🧠_MLOps-0B1020?style=for-the-badge)

[👤 About](#about) · [🚀 Projects](#projects) · [🧰 Stack](#stack) · [📊 Activity](#activity) · [✉️ Contact](#contact)

</div>

<a id="about"></a>
## 👤 About

Data Engineering student with a strong interest in **cloud and DevOps**. I build resilient cloud platforms, automated infrastructure, and applied AI systems.

| | |
| :-- | :-- |
| 🎓 **Studying** | Data Engineering · Faculty of Sciences of Sfax |
| ☁️ **Focus** | OpenStack · networking & high availability · IaC · security · MLOps |
| 🌍 **Based in** | Tunisia 🇹🇳 |
| 🎯 **Open to** | Cloud, DevOps, and AI internships |

<a id="projects"></a>
## 🚀 Projects

> 💡 Click **🔍 Architecture** under each project to open its diagram.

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
<img src="https://img.shields.io/badge/OpenStack-ED1944?style=flat-square&logo=openstack&logoColor=white" alt="OpenStack"> <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go"> <img src="https://img.shields.io/badge/Pulumi-8A3391?style=flat-square&logo=pulumi&logoColor=white" alt="Pulumi"> <img src="https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white" alt="Ansible">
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
<img src="https://img.shields.io/badge/mTLS-2563EB?style=flat-square" alt="mTLS"> <img src="https://img.shields.io/badge/SPIFFE-0B1020?style=flat-square" alt="SPIFFE"> <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform"> <img src="https://img.shields.io/badge/WireGuard-88171A?style=flat-square&logo=wireguard&logoColor=white" alt="WireGuard">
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
🚀 FastAPI + Gradio deployment<br><br>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"> <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white" alt="MLflow"> <img src="https://img.shields.io/badge/DVC-945DD6?style=flat-square&logo=dvc&logoColor=white" alt="DVC"> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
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

<table>
<tr>
<td width="42%" valign="top">
<a href="https://github.com/ben-slimene-nour-el-houda/felcloud-ai-support-agent">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/pin/?username=ben-slimene-nour-el-houda&repo=felcloud-ai-support-agent&bg_color=0B1020&title_color=58A6FF&text_color=E6EDF3&icon_color=22D3EE&border_color=1E3A8A">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=ben-slimene-nour-el-houda&repo=felcloud-ai-support-agent&bg_color=F6F8FA&title_color=0969DA&text_color=24292F&icon_color=2563EB&border_color=BFDBFE" alt="Felcloud AI Support Agent repository card" width="100%">
</picture>
</a>
</td>
<td valign="top">
<h3>🤖 Felcloud AI Support Agent</h3>
<b>Python-based AI support agent</b> designed for the Felcloud ecosystem.<br><br>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
</td>
</tr>
</table>

<a id="stack"></a>
## 🧰 Stack

<table>
<tr><th align="left">Domain</th><th align="left">Tools</th><th align="left">Used in</th></tr>
<tr>
<td>☁️ <b>Cloud & IaC</b></td>
<td>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=docker,kubernetes,terraform&theme=dark"><img src="https://skillicons.dev/icons?i=docker,kubernetes,terraform&theme=light" alt="Docker, Kubernetes, Terraform" height="40"></picture><br>
<img src="https://img.shields.io/badge/OpenStack-ED1944?style=flat-square&logo=openstack&logoColor=white" alt="OpenStack"> <img src="https://img.shields.io/badge/Pulumi-8A3391?style=flat-square&logo=pulumi&logoColor=white" alt="Pulumi">
</td>
<td>Felcloud · Zero-Trust</td>
</tr>
<tr>
<td>🌐 <b>Networking & HA</b></td>
<td>
<img src="https://img.shields.io/badge/HAProxy-0B1020?style=flat-square&logo=haproxy&logoColor=white" alt="HAProxy"> <img src="https://img.shields.io/badge/Keepalived%20%C2%B7%20VRRP-2563EB?style=flat-square" alt="Keepalived and VRRP"> <img src="https://img.shields.io/badge/nftables-0B1020?style=flat-square&logo=linux&logoColor=white" alt="nftables"> <img src="https://img.shields.io/badge/WireGuard-88171A?style=flat-square&logo=wireguard&logoColor=white" alt="WireGuard">
</td>
<td>Felcloud · Zero-Trust</td>
</tr>
<tr>
<td>⚙️ <b>Automation</b></td>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ansible,bash,githubactions&theme=dark"><img src="https://skillicons.dev/icons?i=ansible,bash,githubactions&theme=light" alt="Ansible, Bash, GitHub Actions" height="40"></picture></td>
<td>Felcloud · Zero-Trust · MLOps</td>
</tr>
<tr>
<td>💻 <b>Languages</b></td>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=python,go,typescript,javascript&theme=dark"><img src="https://skillicons.dev/icons?i=python,go,typescript,javascript&theme=light" alt="Python, Go, TypeScript, JavaScript" height="40"></picture></td>
<td>All projects</td>
</tr>
<tr>
<td>🧠 <b>AI & MLOps</b></td>
<td>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=pytorch,opencv&theme=dark"><img src="https://skillicons.dev/icons?i=pytorch,opencv&theme=light" alt="PyTorch, OpenCV" height="40"></picture><br>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn"> <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white" alt="MLflow"> <img src="https://img.shields.io/badge/DVC-945DD6?style=flat-square&logo=dvc&logoColor=white" alt="DVC"> <img src="https://img.shields.io/badge/Optuna-2563EB?style=flat-square" alt="Optuna"> <img src="https://img.shields.io/badge/Gradio-F97316?style=flat-square&logo=gradio&logoColor=white" alt="Gradio">
</td>
<td>Brain Tumour MLOps</td>
</tr>
<tr>
<td>🔐 <b>Security</b></td>
<td><img src="https://img.shields.io/badge/Mutual%20TLS-2563EB?style=flat-square" alt="Mutual TLS"> <img src="https://img.shields.io/badge/SPIFFE-0B1020?style=flat-square" alt="SPIFFE"> <img src="https://img.shields.io/badge/Zero%20Trust-2563EB?style=flat-square" alt="Zero Trust"></td>
<td>Zero-Trust</td>
</tr>
<tr>
<td>🗄️ <b>Apps & data</b></td>
<td>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=react,fastapi,postgres,sqlite,redis&theme=dark"><img src="https://skillicons.dev/icons?i=react,fastapi,postgres,sqlite,redis&theme=light" alt="React, FastAPI, PostgreSQL, SQLite, Redis" height="40"></picture><br>
<img src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka">
</td>
<td>Felcloud · MLOps · Zero-Trust</td>
</tr>
</table>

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

<a id="contact"></a>
## ✉️ Contact

<div align="center">

**Looking for a cloud, DevOps, or data intern? Let's talk.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-2563EB?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ben-slimene-nour-el-houda/) [![Email](https://img.shields.io/badge/Email-Contact-0B1020?style=for-the-badge&logo=gmail&logoColor=white)](mailto:benslimenenouralhouda@gmail.com)

<sub>Automating resilient infrastructure and building practical intelligent systems.</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:0B1020,100:2563EB&height=110&section=footer">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:EFF6FF,100:93C5FD&height=110&section=footer" alt="Decorative footer wave">
</picture>

</div>
