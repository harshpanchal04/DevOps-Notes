# Class 17: Terraform State, Modules, and Best Practices
**Topic of Study:** Managing Infrastructure at Scale and Collaboration

---

## 1. The State File (`terraform.tfstate`)
Terraform is "Stateful". It needs to know: "I created EC2 instance `i-12345` corresponding to the resource `aws_instance.web`".
This mapping is stored in the **State File**.

### 1.1 Why is it needed?
1.  **Mapping:** Connects config to real-world resources.
2.  **Performance:** Caches attribute values so we don't query API for everything every time.
3.  **Dependencies:** Tracks output variables between resources.

### 1.2 Remote Backends (Team Collaboration)
By default, Terraform saves state locally (`local` backend).
*   **Problem:** If my laptop dies, the state is lost. If my teammate runs `apply`, they overwrite my changes.
*   **Solution:** **Remote Backend** (S3 Bucket + DynamoDB).
    *   **S3:** Stores the state file safely in the cloud.
    *   **DynamoDB:** Provides **State Locking**.
        *   *Scenario:* Alice runs `apply`. Terraform writes a "Lock" to DynamoDB.
        *   Bob runs `apply`. Terraform sees the Lock and tells Bob "Wait, Alice is deploying".

---

## 2. Modules: Don't Repeat Yourself (DRY)
A **Module** is just a folder with Terraform files.
*   **Why use them?**
    *   You don't want to copy-paste the code for "Secure Web Server" 50 times.
    *   You write it *once* as a Module, and call it 50 times.

### 2.1 Anatomy of a Module
```text
/modules/web-server
  ├── main.tf      (The Resources)
  ├── variables.tf (The Inputs)
  └── outputs.tf   (The Values returned to the caller)
```

### 2.2 Calling a Module
```hcl
module "marketing_website" {
  source = "./modules/web-server"
  
  # Inputs
  instance_size = "t3.small"
  environment   = "prod"
}
```

---

## 3. Provisioners (The "Last Resort")
Provisioners allow you to run Bash/PowerShell scripts *during* Terraform apply.
1.  **local-exec:** Run a script on *your laptop* (e.g., `echo "Done" >> log.txt`).
2.  **remote-exec:** SSH into the server and run a script (e.g., `apt-get update`).

### 3.1 Why Avoid Them?
*   **Not Declarative:** Terraform cannot check if the script ran successfully or if it is already in the desired state.
*   **Better Alternative:** Use **User Data** (Cloud-Init) or **Packer** to bake images with software pre-installed.

---

## 4. Industry Context: Folder Structure
> [!TIP]
> **How to structure a real project:**
> Do NOT put everything in `main.tf`. Split it up logically:
> *   `provider.tf`: AWS/Azure configuration.
> *   `variables.tf`: Input variable definitions.
> *   `outputs.tf`: Output value definitions.
> *   `vpc.tf`: Networking resources.
> *   `compute.tf`: EC2/Lambda resources.
> *   `terraform.tfvars`: The actual values for variables (e.g., `env="prod"`).

> [!NOTE]
> **Variable vs tfvars:**
> *   `variable` defines the *Type* (String, Number).
> *   `tfvars` defines the *Value* ("Blue", 5).
