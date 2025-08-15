# Guide to Launch an EC2 Instance and Install Docker

## 1. Launch an EC2 Instance on AWS

1. **Log in to AWS Console**
   - Go to [https://aws.amazon.com/console/](https://aws.amazon.com/console/)
   - Open the **EC2** service.

2. **Create an Instance**
   - Click **Launch Instance**.
   - Name your instance, e.g., `docker-server`.
   - Choose AMI: **Amazon Linux 2 AMI** (or Ubuntu if preferred).
   - Choose instance type: **t2.micro** (Free Tier eligible).
   - Select a **Key Pair** (create one if you don’t have it and download the `.pem` file).
   - Network settings: Allow **SSH (port 22)**. If you plan to host a web app, also allow **HTTP (80)** and **HTTPS (443)**.
   - Storage: Keep default 8GB or increase if necessary.
   - Click **Launch Instance**.

3. **Connect to the Instance via SSH**
   - On your local machine, open a terminal and run:
     ```bash
     chmod 400 your-key.pem
     ssh -i your-key.pem ec2-user@<Public-IP>
     ```
     > If you are using Ubuntu AMI, replace `ec2-user` with `ubuntu`.

---

## 2. Install Docker on EC2

### For Amazon Linux 2:
```bash
# Update packages
sudo yum update -y

# Install Docker
sudo amazon-linux-extras enable docker
sudo yum install docker -y

# Start and enable Docker
sudo systemctl start docker
sudo systemctl enable docker

# Add ec2-user to docker group (optional, to run docker without sudo)
sudo usermod -aG docker ec2-user

# Verify Docker installation
docker --version
```

### For Ubuntu:
```bash
# Update packages
sudo apt update -y
sudo apt upgrade -y

# Install required packages
sudo apt install apt-transport-https ca-certificates curl software-properties-common -y

# Add Docker’s GPG key and repository
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"

# Install Docker
sudo apt update -y
sudo apt install docker-ce -y

# Start and enable Docker
sudo systemctl start docker
sudo systemctl enable docker

# Add user to docker group
sudo usermod -aG docker $USER

# Verify Docker installation
docker --version
```

---

## 3. Test Docker
Run the hello-world container to check if Docker is working correctly:
```bash
docker run hello-world
```

---

## 4. Notes
- If you added the user to the docker group, log out and log back in for the changes to take effect.
- Always keep your system updated for security patches.

# How to Run the 5G-Core Repository on AWS EC2

## Prerequisites
- You have an AWS EC2 instance running (Amazon Linux 2 or Ubuntu) with Docker installed.
- You can SSH into the EC2 server.
- Git is installed on the EC2 instance.

## 1. Connect to Your EC2 Instance
```bash
ssh -i your-key.pem ec2-user@<EC2_PUBLIC_IP>   # or ubuntu@<IP> if using Ubuntu
```

## 2. Install Git (if not installed)
### On Amazon Linux 2:
```bash
sudo yum install git -y
```
### On Ubuntu:
```bash
sudo apt update -y
sudo apt install git -y
```

## 3. Clone the Repository
```bash
git clone https://github.com/hoangdat12/5g-core.git
cd 5g-core
```

## 4. Review Project Files
You should see folders such as `compose-files`, `configs`, `images`, and files like `docker-bake.hcl`, `.gitignore`, and `README.md`.

## 5. Build and Run with Docker Compose or Docker Bake
### If the repository uses Docker Compose:
```bash
docker-compose up -d
```
### If the repository uses Docker Bake:
```bash
docker buildx bake
docker buildx bake up -d
```
*(Check the configuration files in the repository to determine the correct command.)*

## 6. Check Running Containers
```bash
docker ps
```

## 7. Check Service Logs
```bash
docker logs <container_name>
```

## 8. Open Ports if Necessary
If your services run on a specific port (e.g., 8080), you must:
- In the AWS Console: Go to **Security Groups** → **Edit inbound rules** → Add a rule for the specific port (HTTP, HTTPS, or custom TCP).
- On EC2: Configure iptables or firewall if needed.

## 9. Access the Service from a Browser
Open your browser and go to:
```
http://<EC2_PUBLIC_IP>:<port>
```

---

### Example Workflow
```bash
# Connect to EC2
ssh -i key.pem ec2-user@12.34.56.78

# Install Git if not installed
sudo yum install git -y

# Clone the repository
git clone https://github.com/hoangdat12/5g-core.git
cd 5g-core

# Run with docker-compose
docker-compose up -d

# Check running containers
docker ps

# If running on port 8080, allow inbound traffic:
# - Go to AWS Console > Security Groups
# - Add Inbound Rule: Type HTTP, Port 8080, Source 0.0.0.0/0

# Access in browser:
# http://12.34.56.78:8080
```
