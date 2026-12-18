# Hi, I'm Yanis 👋

**Cloud DevOps Engineer (work-study) at Société Générale** and engineering student at **EPITA** (cybersecurity major).

I build cloud infrastructure, then I break it on purpose and measure what users would see. My recent projects run on real
accounts, and their READMEs say what the tests do not prove.

<a href="https://github.com/YanisRamy/terraform-multicloud">
  <img src="https://raw.githubusercontent.com/YanisRamy/terraform-multicloud/main/docs/screenshots/04-online-aws-down.png" width="720" alt="Live dashboard: AWS is down, Azure and OpenStack serve all the traffic, 0 failed requests">
</a>

## ⭐ Featured projects

### [terraform-multicloud](https://github.com/YanisRamy/terraform-multicloud)
One application on **AWS, Azure and OpenStack**, behind a failover gateway on Cloudflare Workers. 92 resources, all Terraform.
- **48,000 requests at 100 per second while every AWS server was destroyed: 0 failed**
- A load test made the system collapse (91% of requests failed). I found a retry storm, added a retry budget, and measured
  again: 0 failed, median from 940 to 37 ms
- Updated on the three clouds while serving traffic, without a single failed request

### [k8s-security-hardening](https://github.com/YanisRamy/k8s-security-hardening)
Kubernetes secured in depth — **Kyverno** admission policies, **cosign** image signing, NetworkPolicies, least-privilege
RBAC and **Falco** — measured layer by layer on a real AKS cluster.
- **13 malicious pods: default Kubernetes let all 13 in; with these policies, 13 / 13 blocked**, for +20 ms per admission
- The built-in Pod Security Admission alone stopped only 7: the measurement shows exactly which 6 attacks it misses
- 5 dangerous network paths closed; a shell in a running pod detected by Falco **2 ms** after the system call
- The live test caught 2 defects all 24 offline tests had missed, including a signing policy that refused every image

### [aws-security-hardening](https://github.com/YanisRamy/aws-security-hardening)
Terraform baseline for the **CIS AWS Foundations Benchmark v3.0**: CloudTrail, AWS Config rules, 15 alarms, KMS.
- Deployed on a real account: the audit went from **4 failed controls to 0**
- The real deployment found **2 defects** that every mocked test had missed

### [azure-gitops-platform](https://github.com/YanisRamy/azure-gitops-platform)
GitOps platform on Azure: Terraform, AKS, ArgoCD, Prometheus, Grafana, Loki and Chaos Mesh experiments.

<details>
<summary>Earlier projects</summary>

| Project | Description |
| --- | --- |
| [aws-migration-toolkit](https://github.com/YanisRamy/aws-migration-toolkit) | Terraform modules to move an application from EC2 to ECS and EKS |
| [azure-resource-monitor](https://github.com/YanisRamy/azure-resource-monitor) | Python script that scans Azure resources and asks a language model for a report |
| [azure-terraform-platform](https://github.com/YanisRamy/azure-terraform-platform) | Terraform modules for AKS, with ArgoCD and Grafana (archived) |
| [three-tier-aks-devops](https://github.com/YanisRamy/three-tier-aks-devops) | Three-tier web app on AKS with Terraform and CI/CD (archived) |

</details>

## 🛠️ Tech stack

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![OpenStack](https://img.shields.io/badge/OpenStack-ED1944?style=flat&logo=openstack&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat&logo=cloudflare&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat&logo=argo&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

## 🏅 Certifications

- AWS Certified Cloud Practitioner
- Microsoft Certified: Azure Fundamentals
- In preparation: HashiCorp Terraform Associate

## 📫 Get in touch

- 💼 [LinkedIn](https://www.linkedin.com/in/yanis-ramy-oulad-daoud-36940a1bb)
- ✉️ yanisramy4@gmail.com

## ⚡ Fun fact

I speak French and English, and I've worked in Budapest.
