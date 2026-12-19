```console
$ whoami
Odoworitse Afari — Cloud & DevOps Engineer

$ cat ./what-i-do
> Deploy, automate and troubleshoot applications on AWS
> for startups and small engineering teams

$ ./pipeline --status
  PUSH ──▶ BUILD ──▶ TEST ──▶ DEPLOY ──▶ ✔ LIVE

$ terraform apply -auto-approve
Apply complete. Resources: 14 added, 0 changed, 0 destroyed.
```

<div align="center">

**I help startups and small engineering teams deploy, automate, and troubleshoot applications on AWS.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/odoworitse-afari)
[![Upwork](https://img.shields.io/badge/Hire_on_Upwork-6FDA44?style=for-the-badge&logo=upwork&logoColor=white)](https://www.upwork.com/freelancers/~0121603c4d11c8e4e3)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:odoworitse.a@gmail.com)

</div>

---

## What I do

Your application runs fine locally. Then you deploy it to AWS and it breaks — and the error message doesn't tell you why. Or it deploys, but every release is a sequence of manual SSH commands, and one missed step takes production down.

That's the work I do.

**Deployment troubleshooting**
Failed EC2 deployments, containers that won't start, security group and networking issues, pipeline failures, IAM permission errors, RDS connectivity. You send the error and what you expected to happen — I find the cause.

**CI/CD automation**
GitHub Actions pipelines that build your Docker image, test it, and deploy to AWS on every push. Credentials stay in GitHub secrets, never in your repository.

**AWS infrastructure with Terraform**
VPC, ALB, Auto Scaling, RDS across multiple availability zones — provisioned as code so environments are reproducible instead of clicked together in a console.

---

## Work with me

**[AWS deployment troubleshooting](https://www.upwork.com/services/product/development-it-diagnosis-of-why-your-aws-deployment-ec2-or-docker-setup-is-failing-2091317169359509222)** · from $75

Send me the error, your setup, and what you expected to happen. I find the root cause and tell you exactly what to change. EC2, VPC and security groups, Docker, Nginx, GitHub Actions pipelines, IAM, RDS connectivity.

**[CI/CD pipeline with GitHub Actions and Docker](https://www.upwork.com/services/product/development-it-i-will-set-up-a-ci-cd-pipeline-using-github-actions-docker-and-aws-2052198576323835479)** · from $150

Push to main, your application builds, tests and deploys to AWS. Credentials stay in GitHub secrets, never in your repository.

**[Static website hosting on AWS](https://www.upwork.com/services/product/development-it-fast-secure-static-website-hosting-on-aws-with-s3-cloudfront-and-https-1967779749270181872)** · from $100

S3, CloudFront, Route 53 and HTTPS. Live on your own domain, loading fast globally, costing a few dollars a month to run.

---

## How I work

I don't guess at failures.

```
OBSERVE → DEFINE THE FAILURE → FORM HYPOTHESIS → TEST HYPOTHESIS
   → ISOLATE ROOT CAUSE → FIX → VERIFY → DOCUMENT
```

Then I write it down, so the same problem doesn't come back twice.

That discipline came from welding engineering, where a bad weld fails under load and the cost shows up later, not immediately. Infrastructure is the same problem with a faster feedback loop.

---

## Selected work

**[epicbook-ha-infra-terraform](https://github.com/0dow0ri7s3/epicbook-ha-infra-terraform)**
Three-tier, multi-AZ AWS environment provisioned with Terraform. Application servers in private subnets behind an ALB and Auto Scaling Group, RDS MySQL unreachable from the internet. Security groups reference each other rather than CIDR ranges, so nothing between tiers is allowed by IP. GitHub Actions authenticates via OIDC rather than long-lived access keys, and state lives in S3 with locking.

The README includes the full troubleshooting log from a database connection failure that turned out to be two separate bugs — neither of them in the infrastructure.

`Terraform` · `AWS` · `VPC` · `ALB` · `Auto Scaling` · `RDS` · `OIDC`

📄 [One-page case study](https://github.com/0dow0ri7s3/epicbook-ha-infra-terraform/blob/main/docs/epicbook-CASE_STUDY.md) — problem, architecture decisions, and the debugging story, written for non-technical readers too.

---

## Stack

**Cloud** — AWS (EC2, VPC, S3, RDS, ALB, Auto Scaling, Route 53, CloudFront, IAM, CloudWatch, Secrets Manager) · Azure (secondary)

**Infrastructure as Code** — Terraform · CloudFormation

**Containers** — Docker · Docker Compose

**CI/CD** — GitHub Actions · GitLab CI · Jenkins

**Systems** — Linux (Ubuntu, Amazon Linux) · Nginx · Bash · Python

**Databases** — MySQL · Amazon RDS

<div align="center">

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)

</div>

---

## Currently

- Building a Linux permissions and access-control lab on AWS, documenting the architecture decisions and failures as I go
- Taking client work in AWS deployment, CI/CD automation, and infrastructure troubleshooting
---

<div align="center">

**Something broken?** Send me the error and what you expected to happen.
I'll tell you what I think is going on.

[odoworitse.a@gmail.com](mailto:odoworitse.a@gmail.com)

</div>
