<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=DevOps%20Engineer&fontSize=50&fontColor=00d4ff&animation=fadeIn&fontAlignY=38&desc=Building%20reliable%20infrastructure%2C%20one%20pipeline%20at%20a%20time.&descAlignY=58&descColor=a0c4d8"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1000&color=00D4FF&center=true&vCenter=true&width=700&lines=Microservices+%7C+Containers+%7C+Kubernetes;CI%2FCD+Pipeline+Engineer+%E2%9A%99%EF%B8%8F;Infrastructure+as+Code+%7C+Terraform+%7C+Ansible;Cloud+Architecture+%7C+AWS+%7C+DevSecOps)](https://git.io/typing-svg)

</div>

---

## `$ whoami`

```yaml
name       : "[Aladji Malick LO]"
role       : Junior DevOps/Mlops Engineer
location   : "[Dakar, Senegal]"
focus      : Microservices · Conteneurisation · CI/CD · Cloud · IaC
available  : true
```

> Passionné par l'automatisation et la culture DevOps, j'ai conçu et déployé une architecture microservices complète — de la VM locale jusqu'au cloud AWS — en passant par Docker, Kubernetes (K3s), Terraform et des pipelines CI/CD GitLab. Mon objectif : des infrastructures reproductibles, sécurisées et livrées en continu.

---

## `$ cat tech-stack.yaml`

### ☁️ Cloud & Infrastructure
![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![GCP](https://img.shields.io/badge/Google%20Cloud-%234285F4.svg?style=for-the-badge&logo=google-cloud&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white)

### 🏗️ Infrastructure as Code
![Terraform](https://img.shields.io/badge/Terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-%231A1918.svg?style=for-the-badge&logo=ansible&logoColor=white)

### 🐳 Conteneurisation & Orchestration
![Docker](https://img.shields.io/badge/Docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-%230F1689.svg?style=for-the-badge&logo=helm&logoColor=white)

### ⚙️ CI/CD & Automatisation
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab%20CI-%23181717.svg?style=for-the-badge&logo=gitlab&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-%232C5263.svg?style=for-the-badge&logo=jenkins&logoColor=white)

### 📊 Monitoring & Observabilité
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-%23F46800.svg?style=for-the-badge&logo=grafana&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/ELK%20Stack-%230377CC.svg?style=for-the-badge&logo=elasticsearch&logoColor=white)

### 🖥️ Scripting & OS
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-%23121011.svg?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)

---

## `$ ls -la projects/`

---

### 🧱 [crud-master](https://github.com/Aladjimalicklo/crud-master.git) — Microservices Architecture with API Gateway

> Conception d'une plateforme de streaming composée de 3 services indépendants orchestrés via un API Gateway, avec communication HTTP et messagerie asynchrone RabbitMQ.

**Stack** : `Python` · `Flask` · `PostgreSQL` · `RabbitMQ` · `Vagrant` · `PM2`

```
Architecture :
  Client
    │
    ▼
  API Gateway (port 8080)
    ├──── HTTP ────► Inventory API ◄──► movies_db (PostgreSQL)
    └── RabbitMQ ──► Billing API  ◄──► billing_db (PostgreSQL)
                         │
                    billing_queue (pika)
```

**VMs Vagrant :**
| VM | Rôle |
|---|---|
| `gateway-vm` | API Gateway |
| `inventory-vm` | Inventory API + PostgreSQL |
| `billing-vm` | Billing API + PostgreSQL + RabbitMQ |

- ✅ API RESTful CRUD complète (7 endpoints) avec PostgreSQL et SQLAlchemy
- ✅ Traitement asynchrone des messages via RabbitMQ — résilience au redémarrage
- ✅ Gestion des processus Python via PM2 (start/stop/resilience tests)
- ✅ Configuration 100% via `.env` — zéro credentials en dur
- ✅ Documentation OpenAPI (Swagger) + tests Postman exportés

---

### 🐳 [play-with-containers](https://github.com/Aladjimalicklo/play-with-containers.git) — Containerisation complète avec Docker

> Migration de l'architecture microservices vers Docker : Dockerfiles optimisés, réseau isolé, volumes persistants et orchestration via Docker Compose.

**Stack** : `Docker` · `Docker Compose` · `Alpine/Debian` · `PostgreSQL` · `RabbitMQ`

```
docker-compose up
       │
       ├── api-gateway-app  (port 3000)  ◄── seul point d'entrée externe
       ├── inventory-app    (port 8080)  ◄── réseau interne uniquement
       ├── billing-app      (port 8080)  ◄── réseau interne uniquement
       ├── rabbit-queue                  ◄── réseau interne uniquement
       ├── inventory-db     (port 5432)  ◄── volume persistant
       └── billing-db       (port 5432)  ◄── volume persistant
```

**Volumes Docker :**
| Volume | Contenu |
|---|---|
| `inventory-db` | Données inventaire persistées |
| `billing-db` | Données billing persistées |
| `api-gateway-app` | Logs du gateway |

- ✅ Images construites depuis Alpine/Debian (version stable N-1) — zéro image Docker Hub tierce
- ✅ Réseau Docker isolé : seul le port 3000 (gateway) exposé à l'extérieur
- ✅ Restart policy `on-failure` sur tous les conteneurs
- ✅ Infrastructure gérée entièrement par `docker-compose` (create/delete/manage)
- ✅ Credentials exclusivement dans `.env` (ignoré par `.gitignore`)

---

### ☸️ [orchestrator](https://github.com/Aladjimalicklo/orchestrator.git) — Déploiement Kubernetes avec K3s

> Déploiement de l'architecture microservices sur un cluster K3s (master + agent) via Vagrant, avec auto-scaling horizontal, StatefulSets et secrets Kubernetes.

**Stack** : `Kubernetes (K3s)` · `Vagrant` · `kubectl` · `Docker Hub` · `HPA`

```
Cluster K3s (Vagrant)
  ├── master-node
  └── agent-node
        │
        ├── api-gateway   → Deployment  | HPA: 1-3 replicas @ CPU 60%
        ├── inventory-app → Deployment  | HPA: 1-3 replicas @ CPU 60%
        ├── billing-app   → StatefulSet | Queue processing garanti
        ├── inventory-db  → StatefulSet | PersistentVolume
        ├── billing-db    → StatefulSet | PersistentVolume
        └── rabbitmq      → StatefulSet
```

**Script `orchestrator.sh` :**
```bash
./orchestrator.sh create   # Crée le cluster
./orchestrator.sh start    # Démarre le cluster
./orchestrator.sh stop     # Arrête le cluster
```

- ✅ Auto-scaling horizontal (HPA) sur api-gateway et inventory-app (CPU > 60%)
- ✅ Bases de données en StatefulSet avec volumes persistants (données survivent aux redémarrages)
- ✅ Secrets K8s pour tous les credentials — aucun mot de passe dans les manifests YAML
- ✅ Images Docker publiées sur Docker Hub, référencées dans les manifests
- ✅ Manifests YAML complets : Deployments, Services, Ingress, HPA, PVC, Secrets

---

### ☁️ [cloud-design](https://github.com/Aladjimalicklo/cloud-design.git) — Architecture Microservices sur AWS

> Déploiement de l'architecture microservices sur AWS en appliquant les piliers : scalabilité, haute disponibilité, sécurité (VPC, Cognito) et Infrastructure as Code via Terraform.

**Stack** : `AWS` · `Terraform` · `ECS/EKS` · `Elastic Load Balancer` · `CloudWatch` · `Prometheus` · `Grafana` · `ELK` · `AWS Cognito`

```
Internet
    │
    ▼
AWS Cognito (Auth) ──► ELB (Load Balancer)
                             │
                        [Public Subnet]
                        api-gateway (ECS/EKS)
                             │
                        [Private Subnet — VPC only]
                   ┌─────────┴──────────┐
              inventory-app          billing-app
                   │                     │
             inventory-db (RDS)    billing-db (RDS)
                                         │
                                     RabbitMQ
```

- ✅ Infrastructure 100% provisionnée via Terraform (EC2, VPC, ELB, ECS, RDS, S3)
- ✅ Bases de données et ressources privées accessibles uniquement depuis le VPC
- ✅ Authentification managée via AWS Cognito sur les endpoints publics
- ✅ Auto-scaling policies selon la charge CPU/mémoire
- ✅ Stack de monitoring : CloudWatch + Prometheus + Grafana + ELK
- ✅ Sécurité : HTTPS via ACM, scan de vulnérabilités AWS Inspector

---

### 🚀 [code-keeper](https://github.com/Aladjimalicklo/code-keeper.git) — Pipeline CI/CD complet GitLab

> Conception et déploiement d'un pipeline CI/CD end-to-end sur GitLab auto-hébergé (déployé via Ansible) pour les 3 microservices — de la sécurité du code jusqu'au déploiement en production avec approbation manuelle.

**Stack** : `GitLab CI` · `Ansible` · `Terraform` · `Docker` · `SonarQube/Snyk` · `AWS/GCP/Azure`

```
Code Push / PR
      │
      ▼
┌─────────────── CI Pipeline ───────────────┐
│  Build → Test → Scan (SonarQube/Snyk)     │
│          └──► Docker Image → Registry     │
└────────────────────────────────────────────┘
      │
      ▼
┌─────────────── CD Pipeline ───────────────┐
│  Deploy → Staging                          │
│      └──► ✋ Manual Approval               │
│              └──► Deploy → Production      │
└────────────────────────────────────────────┘

┌─────────────── Infra Pipeline (Terraform) ─┐
│  Init → Validate → Plan                    │
│      └──► Apply Staging                    │
│              └──► ✋ Approval              │
│                      └──► Apply Production │
└────────────────────────────────────────────┘
```

- ✅ GitLab auto-hébergé déployé et configuré via **Ansible playbook** (cloud ou local)
- ✅ Pipeline infrastructure Terraform : Init → Validate → Plan → Staging → Approval → Prod
- ✅ Pipeline CI par service : Build → Test → Scan sécurité → Dockerize → Push registry
- ✅ Pipeline CD : Deploy Staging → Approbation manuelle → Deploy Production (zéro downtime)
- ✅ Cybersécurité : branches protégées, credentials via secrets, principe du moindre privilège
- ✅ Environnements Staging et Production identiques en design et ressources

---

## `$ tail -f learning.log`

```log
[2024] ✔  Docker & Kubernetes — Pratique projet (play-with-containers, orchestrator)
[2024] ✔  Terraform & Ansible — Pratique projet (cloud-design, code-keeper)
[2024] ✔  AWS Cloud — Pratique projet (cloud-design)
[2024] ✔  GitLab CI/CD — Pratique projet (code-keeper)
[2025] ⟳  AWS Solutions Architect Associate — En cours
[2025] ⟳  CKA (Certified Kubernetes Administrator) — Objectif Q4 2025
```

> 🎯 **Actuellement** : Approfondissement GitOps (ArgoCD), pratiques SRE (SLO/Error Budgets) et DevSecOps.

---

## `$ netstat -connections`

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/aladjimalicklo)
[![GitHub](https://img.shields.io/badge/GitHub-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Aladjimalicklo)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](aladjimalick.lo@unchk.edu.sn)

</div>

---

## `$ htop` — GitHub Stats

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=TON-USERNAME&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=00d4ff&icon_color=00d4ff)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=TON-USERNAME&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=00d4ff)

![GitHub Streak](https://streak-stats.demolab.com?user=TON-USERNAME&theme=tokyonight&hide_border=true&background=0D1117&ring=00d4ff&fire=00d4ff&currStreakLabel=00d4ff)

</div>

---

<div align="center">

*"You build it, you run it." — Werner Vogels, AWS CTO*

![Profile views](https://komarev.com/ghpvc/?username=TON-USERNAME&color=00d4ff&style=flat-square&label=Profile+Views)

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=100&section=footer"/>

</div>
