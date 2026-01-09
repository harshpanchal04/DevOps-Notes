# Class 16: Terraform Fundamentals & Infrastructure as Code
**Topic of Study:** IaC Principles, HCL Syntax, and the Core Workflow

---

## 1. The Era of Infrastructure as Code (IaC)
In the past, SysAdmins clicked buttons in the AWS Console.
*   **Problem:** It's slow, error-prone, and impossible to reproduce exactly.
*   **Solution (IaC):** Treat Infrastructure like Software. Write code to define your servers, networks, and databases.
    *   *Version Control:* You can `git commit` your infrastructure.
    *   *Peer Review:* You can Pull Request changes to your Firewall.
    *   *Automation:* CI/CD pipelines can deploy your cloud.

---

## 2. Why Terraform?
Terraform (by HashiCorp) is the Industry Standard for Cloud Agnostic IaC.
*   **Declarative:** You say "I want 3 Servers". You don't say "Loop 3 times and create server". Terraform figures out the "How".
*   **Stateful:** It remembers what it created. If you remove a server from the code, Terraform knows to *delete* it from AWS.
*   **Provider Ecosystem:** Works with AWS, Azure, GCP, Docker, Kubernetes, GitHub, and 1000+ others.

---

## 3. The Language: HCL (HashiCorp Configuration Language)
HCL is designed to be human-readable. It is not JSON, it is not YAML. It is a structured configuration language.

### 3.1 Structure
```hcl
<BLOCK TYPE> "<BLOCK LABEL>" "<NAME LABEL>" {
  <ARGUMENT> = <VALUE>
}
```

### 3.2 Key Block Types
1.  **Provider:** "Who are we talking to?" (e.g., AWS, Azure).
2.  **Resource:** "What do we want to create?" (e.g., EC2 Instance, S3 Bucket).
3.  **Data:** "Read something that already exists" (e.g., Look up vpc-id).
4.  **Variable:** Input parameters.
5.  **Output:** Return values (e.g., The IP address of the server created).

---

## 4. The Workflow (Memourize This)
Every Terraform project follows this 3-step lifecycle:

### Step 1: Initialize (`terraform init`)
*   **What it does:** Downloads the "Provider Plugins" (e.g., the `aws.exe` binary) into a hidden `.terraform` folder.
*   **When to run:** First time you download the code, or if you add a new Provider.

### Step 2: Plan (`terraform plan`)
*   **What it does:** "Dry Run". It compares your Code (Desired State) vs the Real World (Actual State).
*   **Output:** It tells you exactly what it *will* do (+ Create, - Destroy, ~ Modify).
*   **Safety:** This is your safety net. Always read the plan.

### Step 3: Apply (`terraform apply`)
*   **What it does:** Executes the plan. It calls the AWS APIs to create/delete resources.
*   **State Update:** Writes the new reality to `terraform.tfstate`.

---

## 5. Lab: Docker Provider Example
Instead of needing an AWS account, we can learn Terraform using Docker locally.

```hcl
# 1. Define Provider
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 2.21.0"
    }
  }
}

provider "docker" {}

# 2. Define Image
resource "docker_image" "nginx" {
  name         = "nginx:latest"
  keep_locally = false
}

# 3. Define Container
resource "docker_container" "nginx" {
  image = docker_image.nginx.latest
  name  = "tutorial"
  ports {
    internal = 80
    external = 8000
  }
}
```
**Result:** Running `terraform apply` on this will spin up an Nginx container on `localhost:8000`.

---

## 6. Industry Context: The "State File" Risk
> [!WARNING]
> **The `terraform.tfstate` file is critical.**
> *   It contains the mapping of "Resource Name in Code" -> "Resource ID in AWS".
> *   **Security:** It creates everything in *plaintext*, including Database Passwords.
> *   **Never commit tfstate to Git.** Use a Remote Backend (S3 + Locking) for team collaboration.
