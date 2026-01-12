# Class 24: Terraform Capstone Project (AWS)
**Topic of Study:** Building a Production-Ready VPC Stack

---

## 1. Project Overview
We will build a **3-Tier Network Architecture** using Terraform.
*   **VPC:** Custom isolated network (10.0.0.0/16).
*   **Public Subnet:** For Web Servers (IGW attached).
*   **Private Subnet:** For Databases (No Direct Internet).
*   **Security Groups:** Firewall rules.

---

## 2. Infrastructure Code (`main.tf`)

### 2.1 Provider & VPC
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  tags = { Name = "Terraform-VPC" }
}
```

### 2.2 Subnets
```hcl
resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  map_public_ip_on_launch = true
  availability_zone       = "us-east-1a"
}

resource "aws_subnet" "private" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.2.0/24"
  availability_zone = "us-east-1a"
}
```

### 2.3 Connectivity (IGW & Route Table)
Without an Internet Gateway (IGW), a "Public" subnet is actually private.
```hcl
resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id
}

resource "aws_route_table" "public_rt" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }
}

resource "aws_route_table_association" "a" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public_rt.id
}
```

---

## 3. Security (`security.tf`)

### 3.1 Web Server Security Group
```hcl
resource "aws_security_group" "web_sg" {
  name        = "web-server-sg"
  description = "Allow HTTP and SSH"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"] # In prod, restrict to VPN IP
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

---

## 4. Compute (`ec2.tf`)

### 4.1 Launch an Instance
```hcl
resource "aws_instance" "app_server" {
  ami           = "ami-0c55b159cbfafe1f0" # Amazon Linux 2 (us-east-1)
  instance_type = "t2.micro"
  subnet_id     = aws_subnet.public.id
  vpc_security_group_ids = [aws_security_group.web_sg.id]

  user_data = <<-EOF
              #!/bin/bash
              yum install -y httpd
              systemctl start httpd
              echo "Deployed via Terraform" > /var/www/html/index.html
              EOF

  tags = { Name = "Web-Server" }
}
```

---

## 5. Deployment
1.  **Initialize:** `terraform init` (Downloads AWS provider).
2.  **Plan:** `terraform plan` (Shows 7 resources to add).
3.  **Apply:** `terraform apply --auto-approve`.
4.  **Verify:** Visit the Public IP of the EC2 instance. You should see "Deployed via Terraform".
5.  **Destroy:** `terraform destroy` (Clean up to save money).
