# 🎮 Super Mario – Docker & AWS EC2 Deployment

A hands-on DevOps project demonstrating how to containerize a Super Mario web application using Docker and deploy it on an AWS EC2 Ubuntu instance.

## 🚀 Project Overview

The objective of this project is to understand application containerization and cloud deployment using Docker and AWS.

The application is packaged into a Docker image and deployed inside a container on an AWS EC2 instance. Nginx is used to serve the application.

## 🛠️ Technologies Used

- **AWS EC2** – Cloud hosting
- **Ubuntu Linux** – Server operating system
- **Docker** – Application containerization
- **Dockerfile** – Multi-stage image building
- **Node.js 22 Alpine** – Build environment
- **Nginx** – Web server
- **Git & GitHub** – Version control

## 🏗️ Project Architecture

```text
Developer
   |
   v
GitHub Repository
   |
   v
AWS EC2 Instance (Ubuntu)
   |
   v
Docker Image
   |
   v
Docker Container
   |
   v
Nginx Web Server
   |
   v
Super Mario Web Application
   |
   v
Public Access (Port 8081)
```

## 📂 Project Structure

```text
Super-Mario-DevOps/
│
├── README.md
│
└── Mario/
    ├── Dockerfile
    ├── package.json
    ├── Source/
    ├── Tests/
    └── README.md
```

## ⚙️ Deployment Steps

### 1. Clone the repository

```bash
git clone https://github.com/Venky0426/Super-Mario-DevOps.git
cd Super-Mario-DevOps
```

### 2. Build the Docker image

```bash
sudo docker build -t super-mario ./Mario
```

### 3. Run the Docker container

```bash
sudo docker run -d \
  --name super-mario \
  -p 8081:80 \
  super-mario
```

### 4. Verify the running container

```bash
sudo docker ps
```

### 5. Access the application

Open the following URL in your browser:

```text
http://YOUR_EC2_PUBLIC_IP:8081/
```

Replace `YOUR_EC2_PUBLIC_IP` with your EC2 instance's public IP address.

## 🔐 AWS Security Group Configuration

Configure the EC2 Security Group to allow inbound traffic:

| Type | Protocol | Port |
|---|---|---|
| Custom TCP | TCP | 8081 |

For a production deployment, restrict access appropriately and consider HTTPS.

## 🐳 Useful Docker Commands

```bash
# List running containers
sudo docker ps

# List all containers
sudo docker ps -a

# View container logs
sudo docker logs super-mario

# Stop the container
sudo docker stop super-mario

# Start the container
sudo docker start super-mario

# Remove the container
sudo docker rm -f super-mario

# List Docker images
sudo docker images
```

## 📚 Key Learnings

Through this project, I gained practical experience with:

- Linux commands and Ubuntu server administration.
- Docker image creation and container management.
- Multi-stage Docker builds.
- Nginx web server configuration.
- Docker port mapping and networking.
- AWS EC2 instance deployment.
- AWS Security Group configuration.
- Troubleshooting Docker permissions and connectivity issues.

## 🎯 Future Improvements

- Automate Docker image builds using Jenkins.
- Implement a CI/CD pipeline.
- Push Docker images to Docker Hub or Amazon ECR.
- Configure HTTPS using a domain and SSL certificate.
- Explore deployment using Kubernetes.

## 👨‍💻 Author

**Venky HM**

MCA Student | Aspiring DevOps Engineer

GitHub: [Venky0426](https://github.com/Venky0426)

---

⭐ If you find this project useful, feel free to explore and learn from it!

**Built with curiosity and a passion for learning DevOps.**
