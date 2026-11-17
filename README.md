<h1 align="center">Hi, I'm Debiprasad Biswal 👋</h1>
<h3 align="center">Cloud & DevOps Engineer · I build .NET microservice platforms and ship them to AWS with Terraform, Kubernetes and GitOps</h3>

<p align="center">
  <a href="https://github.com/PrasadBiswal?tab=repositories"><img src="https://img.shields.io/badge/GitHub-PrasadBiswal-181717?style=for-the-badge&logo=github" alt="GitHub repositories"/></a>
  <img src="https://img.shields.io/badge/Focus-Platform%20Engineering-0A66C2?style=for-the-badge" alt="Focus"/>
  <img src="https://img.shields.io/badge/Cloud-AWS%20%7C%20Azure-FF9900?style=for-the-badge&logo=amazonwebservices" alt="Cloud"/>
</p>

---

### 🧑‍💻 About me

- 🔭 **Building [Orbitcart](https://github.com/PrasadBiswal/orbitcart-commerce)**: 12 .NET microservices delivered to AWS EKS with GitOps, split the way real platform teams do it: app code, reusable pipelines, Terraform modules, live environments and ArgoCD state each in their own repo.
- ⚙️ **Built [AegisFlow](https://github.com/PrasadBiswal/aegisflow-microservices-monorepo)**: a 10-service .NET monorepo with database-per-service, per-service CI, Trivy image scanning, GitHub OIDC to AWS, Terraform (VPC/EKS/RDS/ECR), Helm and ArgoCD.
- 🌱 **Focus areas:** CI/CD, infrastructure as code, Kubernetes, DevSecOps, cloud-native .NET.
- 💬 **Ask me about:** GitHub Actions, Terraform on AWS, EKS, Docker, Jenkins pipelines, ArgoCD.

---

### 🛠️ Tech stack

**Cloud & IaC**
<p>
  <img src="https://skillicons.dev/icons?i=aws,azure,terraform,ansible" alt="AWS, Azure, Terraform, Ansible"/>
</p>

**Containers, CI/CD & GitOps**
<p>
  <img src="https://skillicons.dev/icons?i=docker,kubernetes,githubactions,jenkins,git,github" alt="Docker, Kubernetes, GitHub Actions, Jenkins, Git, GitHub"/>
  <img src="https://img.shields.io/badge/Argo%20CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white" alt="Argo CD"/>
  <img src="https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white" alt="Helm"/>
</p>

**Languages & backend**
<p>
  <img src="https://skillicons.dev/icons?i=dotnet,cs,python,bash,powershell,linux" alt=".NET, C#, Python, Bash, PowerShell, Linux"/>
</p>

---

### 🚀 Featured projects

| Project | What it is | Stack |
|---|---|---|
| [**AegisFlow**](https://github.com/PrasadBiswal/aegisflow-microservices-monorepo) | 10 .NET microservices (users, catalog, inventory, cart, orders, payments, shipping, notifications, reviews, reporting), each with its own SQL Server database, EF Core migrations, health checks and tests | .NET · Docker Compose · GitHub Actions · Trivy · Terraform · EKS · RDS · ECR · Helm · ArgoCD |
| [**Orbitcart**](https://github.com/PrasadBiswal/orbitcart-commerce) 🚧 | 12-service e-commerce platform on AWS EKS, built as a multi-repo platform: [pipelines](https://github.com/PrasadBiswal/orbitcart-platform-pipelines) · [Terraform modules](https://github.com/PrasadBiswal/orbitcart-terraform-modules) · [live envs](https://github.com/PrasadBiswal/orbitcart-infra-live) · [GitOps](https://github.com/PrasadBiswal/orbitcart-gitops) | .NET 10 · GitHub Actions · gitleaks · Terraform/Terragrunt · Ansible · ArgoCD · EKS |
| [**Enterprise Order Management**](https://github.com/PrasadBiswal/enterprise-order-management-platform) | Order lifecycle backend with Clean Architecture and tests for every layer, deployed by CI/CD to Azure | .NET 8 · GitHub Actions · Azure App Service |
| [**OrionOps Platform**](https://github.com/PrasadBiswal/orionops-platform) | Secure, cloud-ready backend API with layered architecture and EF Core migrations | .NET · EF Core |
| [**SRE Heartbeat API**](https://github.com/PrasadBiswal/sre-heartbeat-api) | Containerised Python health-check service with a Jenkins pipeline and tests | Python · Docker · Jenkins |

---

### 🧱 How I ship

```mermaid
flowchart LR
  A[Push / Pull request] --> B[GitHub Actions<br/>build · test · scan]
  B --> C[(Amazon ECR)]
  B --> D[GitOps repo<br/>Helm values + image tags]
  D --> E[Argo CD]
  E --> F[AWS EKS]
  G[Terraform / Terragrunt] --> H[VPC · EKS · RDS · ECR · OIDC]
  H -.-> F
```

---

### 📈 GitHub activity

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=PrasadBiswal&hide_border=true&area=true" alt="Contribution graph"/>
</p>

---

### 📫 Connect with me

<p>
  <a href="https://github.com/PrasadBiswal"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
</p>
