# 2048 on AWS: Terraform, Docker and a Keyless CI/CD Pipeline

[![Build and deploy](https://github.com/Chamini-Nimeshika/2048GameApp/actions/workflows/deploy.yaml/badge.svg)](https://github.com/Chamini-Nimeshika/2048GameApp/actions/workflows/deploy.yaml)

A small web game, delivered the way real teams deliver software: infrastructure defined as code, the app packaged as a container image, and every merge to `main` built, tested and deployed automatically, **with no AWS credentials stored in GitHub**.

The application is the open-source [2048](https://github.com/gabrielecirulli/2048) game, plain HTML, CSS and JavaScript. It is deliberately simple. This project is about everything around the app: provisioning, packaging, delivery and security.

---

## What this project delivers

| Practice | How it appears here |
| --- | --- |
| **Infrastructure as Code** | Terraform creates the EC2 instance, security group, IAM roles and the GitHub OIDC trust |
| **Containerisation** | The game is served by nginx in a Docker image built from `app/Dockerfile` |
| **Automated CI/CD** | GitHub Actions builds, smoke-tests, publishes and deploys on every change to `main` |
| **Keyless cloud authentication** | GitHub's OIDC token is exchanged for temporary AWS credentials that last about an hour |
| **Least privilege** | The deploy role can only run a shell command on the one instance tagged `server_2048` |
| **Agentless deployment** | AWS Systems Manager (SSM) Run Command deploys the new container, so the pipeline needs no SSH access |
| **Safe deploys** | Deploy runs only after the build and smoke test pass, and the new image is pulled before the old container is replaced |
| **Traceability** | Every image is tagged with the commit SHA, and each deploy logs the SHA it shipped |
| **Image scanning** | The image was scanned with Docker Scout and its critical findings removed |
| **Branch workflow** | Changes are made on `dev`, checked by CI, then merged to `main` through a pull request |

---

## Architecture

```mermaid
flowchart LR
  Dev["Developer"] -->|"merge to main"| GH["GitHub repository"]
  GH --> CI["GitHub Actions: build and smoke test"]
  CI -->|"push image tagged with commit SHA"| GHCR[("GitHub Container Registry")]
  CI -->|"OIDC token, no stored keys"| STS["AWS STS"]
  STS -->|"temporary credentials"| CD["Deploy job"]
  CD -->|"SSM Run Command"| EC2["EC2 instance server_2048: Docker + nginx"]
  GHCR -->|"docker pull"| EC2
  User["Browser"] -->|"HTTP port 80"| EC2
```

### Two workflows

| Workflow | Trigger | What it does |
| --- | --- | --- |
| `dev-workflow.yaml` | Push to `dev` | CI only: builds the image and smoke-tests it. Nothing is published or deployed |
| `deploy.yaml` | Push or merge to `main` that changes `app/` or the workflow | Build, smoke test, publish, then deploy to AWS |

### Pipeline on `main`, step by step

1. **Build:** the Docker image is built from `app/Dockerfile`.
2. **Smoke test:** the image runs on the CI runner and must answer an HTTP request, with retries while nginx starts. A broken image stops the pipeline here.
3. **Publish:** the image is pushed to GitHub Container Registry (GHCR), tagged with the commit SHA and `latest`.
4. **Authenticate:** the deploy job exchanges GitHub's short-lived OIDC token for temporary AWS credentials. AWS only accepts the token from this repository's `main` branch.
5. **Deploy:** the job finds the instance by its `server_2048` tag and uses SSM Run Command to pull the new image and replace the running container.
6. **Verify:** the job calls the live site and fails if it does not respond.

A `concurrency` setting makes sure two deploys never run at the same time, and the deploy job only runs on `main` and only after the build job succeeds (`needs` plus a branch condition).

---

## Container image

```dockerfile
FROM nginx:stable-alpine
RUN apk upgrade --no-cache
COPY . /usr/share/nginx/html
```

- **`nginx:stable-alpine`** is a small base image that serves the static game files.
- **`apk upgrade --no-cache`** pulls in security fixes published after the base image was built.
- **`.dockerignore`** keeps unneeded files out of the build.
- **Scanned with Docker Scout:** the base image reported 1 critical and 6 high findings. After adding the upgrade step, the built image reported 0 critical and 2 high.

---

## Tech stack

| Area | Tools |
| --- | --- |
| Cloud | AWS (EC2 `t3.micro`, Amazon Linux 2023, IAM, Systems Manager) in `us-east-1` |
| Infrastructure as Code | Terraform (AWS provider) |
| Containers | Docker, nginx on Alpine |
| CI/CD | GitHub Actions |
| Registry | GitHub Container Registry (GHCR) |
| Auth | OpenID Connect (OIDC) federation between GitHub and AWS |
| Image scanning | Docker Scout |

---

## Repository structure

```text
.
├── app/                         # 2048 game source and its Dockerfile
│   ├── Dockerfile
│   └── .dockerignore
├── .github/workflows/
│   ├── deploy.yaml              # main: build, test, publish, deploy
│   └── dev-workflow.yaml        # dev: build and smoke test only
├── main.tf                      # Provider, default VPC and subnet
├── instance.tf                  # EC2 instance and first-boot script
├── securitygroup.tf             # HTTP from anywhere, SSH from one IP only
├── iam_instance.tf              # Role that lets SSM manage the instance
├── iam_github.tf                # OIDC provider and least-privilege deploy role
└── variable.tf                  # Input variables
```

---

## Security design

This project was built around one rule: **no long-lived cloud secrets in GitHub.**

- **No AWS access keys are stored anywhere.** GitHub issues a signed identity token for each run, and AWS exchanges it for credentials that expire in about an hour.
- **The trust policy is narrow.** The IAM role accepts tokens only from this repository's `main` branch, checked on the OIDC `aud` and `sub` claims. Runs from other branches, forks or repositories are refused.
- **Permissions are minimal.** The role can look up instances and send an SSM shell command, and only to instances tagged `server_2048`.
- **The only value saved in GitHub is the role's ARN**, as a repository variable. It is an address, not a secret.
- **Registry login uses the built-in `GITHUB_TOKEN`**, created for each run and scoped with a job-level `permissions` block.
- **Secrets stay out of git.** `*.tfvars`, Terraform state and `*.pem` files are ignored.
- **SSH is locked down.** Port 22 accepts only the operator's own IP (`/32`), set through the `localIp` variable. Deployments do not use SSH at all.

---

## Getting started

### Prerequisites

- An AWS account and credentials configured for the AWS CLI and Terraform
- Terraform (a recent 1.x release)
- An EC2 key pair named `2048keypair` in `us-east-1` (or change `key_name` in `instance.tf`)
- A GitHub repository containing this code, with Actions enabled

### 1. Provision the infrastructure

Create `terraform.tfvars` (it is git-ignored):

```hcl
localIp         = "<your-public-ip>"
container_image = "ghcr.io/<owner-in-lowercase>/2048-game:latest"
github_repo     = "<Owner>@<owner-id>/<repo>@<repo-id>"
```

GitHub includes numeric owner and repository IDs in the OIDC subject for repositories created after 15 July 2026. Get yours with:

```bash
gh api repos/OWNER/REPO --jq '{owner_id: .owner.id, repo_id: .id}'
```

Then run:

```bash
terraform init
terraform plan
terraform apply
```

### 2. Connect GitHub to AWS

1. Copy the `github_deploy_role_arn` output (`terraform output -raw github_deploy_role_arn`).
2. In the repo, go to **Settings → Secrets and variables → Actions → Variables** and create a repository variable named `AWS_DEPLOY_ROLE_ARN` with that value, without quotes.

### 3. Publish the first image

Push a change under `app/` to `main`. After the first successful run, set the `2048-game` package to **Public** so the instance can pull it without credentials.

### 4. Check the result

Wait a few minutes for the SSM agent to register, then open the `instance_public_ip` output in a browser.

### 5. Clean up

```bash
terraform destroy
```

The instance is billed while it runs, so destroy it when you finish.

---

## Engineering notes: problems hit and fixed

Real problems met while building this, and what each one taught:

- **Container exited immediately with `illegal option --`.** The `docker logs` output showed nginx's entrypoint receiving a stray option, which pointed to a misplaced argument in the `docker run` command. Lesson: read the container's own logs, not only the host's.
- **The workflow never appeared in the Actions tab.** The `.github` folder had been created inside `app/`, and a path filter named `deploy.yml` while the file was `deploy.yaml`. Lesson: GitHub only reads `.github/workflows` at the repository root, and filenames must match exactly.
- **A smoke test that failed with `Connection reset by peer`.** `docker run -d` returns before nginx is ready, and Docker's port proxy accepts the connection and then drops it. `curl --retry` does not retry resets, so the fix was `--retry-all-errors`. Lesson: "container started" does not mean "service ready".
- **`AssumeRoleWithWebIdentity` denied.** Printing the real OIDC token claims showed GitHub's immutable subject format (`repo:Owner@id/Repo@id:...`) and a capitalisation mismatch with the trust policy. Lesson: print the real claims instead of guessing.
- **Deploy script errors.** A malformed `if ... then` test on the instance lookup (`syntax error near unexpected token 'then'`) and a heredoc without its closing `EOF` broke the deploy step. Lesson: validate scripts before trusting a green check.
- **GHCR rejects uppercase image names.** GitHub usernames can contain capitals, so the workflow lowercases the owner name.
- **Vulnerabilities in the base image.** Docker Scout flagged a critical finding, and `apk upgrade --no-cache` in the Dockerfile cleared it. Lesson: scan the image you built, not only the base you started from.

---

## Project history

The project was built in four stages:

1. **Manual:** hosted the 2048 game on an EC2 instance using the AWS console.
2. **Infrastructure as Code:** rebuilt the same setup with Terraform.
3. **Containers:** moved the app into a Docker image served by nginx, running on the same instance.
4. **CI/CD:** automated build, test, publish and deploy with GitHub Actions, using OIDC instead of stored credentials, and worked through a `dev` → pull request → `main` flow.

---

## Credits

The 2048 game was created by [Gabriele Cirulli](https://github.com/gabrielecirulli/2048) and is released under the MIT License. This repository adds the infrastructure, containerisation and delivery pipeline around it.

## Author

Chamini Nimeshika, DevOps engineer. GitHub: [Chamini-Nimeshika](https://github.com/Chamini-Nimeshika)
