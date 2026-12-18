# Harish Kumar | DevOps & Cloud Engineering Portfolio

DevOps and IT professional with **10 years of overall experience**, including **3 years of DevOps experience** associated with **Accenture**.

I bring experience across DevOps practices, IT operations, automation, and team coordination, supported by hands-on work with cloud and DevOps tools. I am focused on individual-contributor opportunities in **DevOps, AWS/Cloud Engineering, Platform Engineering, and Infrastructure Engineering**.

This repository is the central place for my professional profile and selected technical projects.

## Career focus

- DevOps Engineer
- AWS DevOps Engineer
- Cloud Engineer
- Platform Engineer
- Infrastructure Engineer

## Technical skills and tools

| Area | Technologies |
|---|---|
| Cloud | Amazon Web Services (AWS), Amazon EKS, Amazon ECR |
| CI/CD | Jenkins, Jenkins Shared Libraries, GitHub Actions |
| Containers | Docker, Docker Compose |
| Orchestration and GitOps | Kubernetes, Argo CD, Helm |
| Infrastructure as Code | Terraform, AWS CloudFormation |
| Configuration management | Ansible |
| Automation and scripting | Linux, Shell, Python |
| Quality and validation | SonarQube, pytest, Flake8, ansible-lint, Kubeconform, Checkov |

## Featured hands-on projects

| Project area | Repository | Work demonstrated |
|---|---|---|
| End-to-end CI/CD and GitOps | [Spring PetClinic — Jenkins, ECR, Argo CD and EKS](https://github.com/RepoforKumar/spring-petclinic-devops) | Built a Jenkins Declarative Pipeline using a reusable Shared Library to build and test a Java application, create a Docker image, push a build-number-tagged image to Amazon ECR, and update a separate GitOps repository. Argo CD automatically synchronized the change to an Amazon EKS workload. Validated a successful deployment with two Ready pods and the application accessible through a Kubernetes Service. |
| Jenkins pipeline engineering | [Jenkins Shared Library](https://github.com/RepoforKumar/jenkins-shared-library) | Created reusable Groovy pipeline steps for Maven build/test, Docker image creation, Amazon ECR authentication and publishing, GitOps checkout, image-tag updates, and secure Git push using Jenkins credentials. |
| Kubernetes GitOps | [Spring PetClinic GitOps](https://github.com/RepoforKumar/spring-petclinic-gitops) | Managed Kubernetes Deployment and ClusterIP Service manifests in Git, with an Argo CD Application configured for automated sync, pruning and self-healing on Amazon EKS. |
| AWS security and Infrastructure as Code | [AWS WAF + ALB with Terraform](https://github.com/RepoforKumar/aws-waf-alb-terraform) | Terraform-managed VPC, EC2 Apache targets, Application Load Balancer, regional AWS WAF Web ACL with AWS Managed Rule Groups, and CloudWatch logging. Includes validation evidence for SQL injection blocking and representative detections observed in COUNT mode, with limitations documented. |
| AI-assisted operations | [AI Self-Healing Docker Monitor](https://github.com/RepoforKumar/ai-self-healing-docker-monitor) | n8n-based incident monitoring workflow with PostgreSQL incident tracking, Confluence runbook lookup, Ollama-assisted diagnosis, and policy-gated recovery design. The workflow is exported inactive; the authorized restart path remains experimental and is not claimed as end-to-end verified. |
| Infrastructure as Code | [Terraform Zero to Hero](https://github.com/RepoforKumar/terraform-zero-to-hero) | Project-based Terraform examples for EC2, VPC with Application Load Balancer, and reusable modules. GitHub Actions runs formatting, initialization, validation, and Checkov scanning (soft-fail). |
| Configuration management | [Ansible Examples](https://github.com/RepoforKumar/ansible-examples) | Linux server baseline using an Nginx role, templates, handlers, and Ansible variables. CI runs syntax validation and ansible-lint. |
| Kubernetes | [Kubernetes Practice](https://github.com/RepoforKumar/kube-main) | Kubernetes workload configuration, health probes, resource controls, autoscaling, Helm, and manifest validation. CI validates manifests and lints the Helm chart. |
| AWS / Kubernetes architecture | [Three-Tier Architecture Demo](https://github.com/RepoforKumar/three-tier-architecture-demo) | Stan's Robot Shop microservices demo with Docker Compose, Kubernetes/Helm, and an AWS EKS walkthrough covering OIDC/IRSA, AWS Load Balancer Controller, ALB Ingress, and EBS CSI-backed Redis storage. CI validates Compose configuration and lints/renders both Helm charts; it does not deploy to AWS. |
| CI/CD | [Jenkins Python Pipeline](https://github.com/RepoforKumar/Jenkins-Python-Pipeline-demo) | Jenkins pipeline with linting, automated tests, coverage reporting, JUnit publishing, and artifact archiving. |
| Containers | [Docker Stack VotingApp](https://github.com/RepoforKumar/Docker-Stack-VotingApp) | Multi-service container application demonstrating Docker Compose, Swarm, and Kubernetes deployment examples. |
| Docker and Python | [Python Docker Demo](https://github.com/RepoforKumar/Python-Docker-Demo) | Standard-library Python HTTP service containerized with a non-root Docker image, health check, hardened Compose configuration, unit tests, and CI container smoke tests. |
| GitHub Actions | [GitHub Actions Demo](https://github.com/RepoforKumar/GithubActionsDemo) | Hands-on GitHub Actions workflow with Bash syntax checks, ShellCheck linting, script execution, and artifact upload. |
| AWS CloudFormation | [CloudFormation Templates](https://github.com/RepoforKumar/Cloud-Formation-Templates) | Navigable AWS CloudFormation reference collection covering compute, networking, containers, storage, databases, messaging, serverless and StackSets. The fork retains AWS/upstream attribution; a focused cfn-lint workflow validates four representative templates. |

## CI validation

The following repositories have successful GitHub Actions runs for their current portfolio workflows:

- [Terraform CI](https://github.com/RepoforKumar/terraform-zero-to-hero/actions) — Terraform formatting, initialization, validation, and Checkov scan. Checkov is configured in soft-fail mode, so a successful workflow does not by itself mean there are no findings.
- [Ansible CI](https://github.com/RepoforKumar/ansible-examples/actions) — playbook syntax check and Ansible lint.
- [Kubernetes CI](https://github.com/RepoforKumar/kube-main/actions) — Kubernetes manifest validation and Helm chart linting.
- [Three-Tier / EKS Demo CI](https://github.com/RepoforKumar/three-tier-architecture-demo/actions) — Docker Compose configuration validation and Helm lint/template rendering for the general Kubernetes and EKS charts.
- [CloudFormation CI](https://github.com/RepoforKumar/Cloud-Formation-Templates/actions) — cfn-lint checks for four representative S3, SQS, API Gateway/Lambda, and ECS templates.
- [GitHub Actions Demo CI](https://github.com/RepoforKumar/GithubActionsDemo/actions) — Bash syntax validation, ShellCheck, script execution, and artifact upload.
- [Python Docker Demo CI](https://github.com/RepoforKumar/Python-Docker-Demo/actions) — Python unit tests, Docker image build, container startup, and HTTP endpoint smoke tests.

The Jenkins Python pipeline has also been run successfully in the Jenkins environment, including lint, test, and report-archiving stages.

These checks validate configuration and pipeline behavior; they do not imply that every example has been deployed to a production environment.

## Engineering approach

- Prefer repeatable automation and infrastructure defined as code.
- Include validation in CI workflows where practical.
- Use example values and avoid committing credentials or local state.
- Document setup, assumptions, limitations, and cleanup considerations.
- Treat learning projects as demonstrations, not production-ready reference architectures.

Some repositories are based on or forked from upstream examples and retain attribution in their respective documentation.

## Resume

The final resume PDF will be added here after the portfolio projects are complete.

- **[Download resume (PDF)](./resume.pdf)** — coming soon.

## Contact

- **Email:** harishkumar.infotech@gmail.com
- **GitHub:** [@RepoforKumar](https://github.com/RepoforKumar)

---

*Open to discussing DevOps, cloud infrastructure, automation, and platform engineering opportunities.*
