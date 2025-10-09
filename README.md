# 🚀 Java Sample Webapp

---

## 📋 Project Overview

This project demonstrates a modern DevOps workflow:
- **Java Servlet Application** 🔵 — A simple HTTP handler that processes GET requests
- **Maven Build** 🏗️ — Compiles and packages the application into a WAR file
- **Docker Container** 🐳 — Multi-stage build with Maven and Tomcat
- **Kubernetes Orchestration** ☸️ — Deploys on Minikube with Service and Namespace

### Project Structure

```
.
├── src/main/java/com/sap/docker/
│   └── MainServlet.java          # Java Servlet handler
├── src/main/webapp/WEB-INF/
│   └── web.xml                   # Deployment descriptor
├── pom.xml                       # Maven configuration
├── Dockerfile                    # Docker multi-stage build
├── namespace.yml                 # Kubernetes Namespace
├── deployment.yml                # Kubernetes Deployment
├── service.yml                   # Kubernetes Service
└── README.md                     # This file
```

---

## 🔧 Prerequisites

Before you begin, ensure you have the following installed:

- **Docker** 🐳 — For building container images
- **Minikube** ☸️ — Local Kubernetes cluster
- **kubectl** — Kubernetes command-line tool
- **Maven** 🔨 — For Java project builds
- **Java 8+** ☕ — JDK for compilation

### Installation Quick Links

- **Docker**: https://docs.docker.com/get-docker/
- **Minikube**: https://minikube.sigs.k8s.io/docs/start/
- **kubectl**: https://kubernetes.io/docs/tasks/tools/
- **Maven**: https://maven.apache.org/download.cgi

---

## 📝 Step-by-Step Deployment Guide

### Step 1️⃣ : Build the WAR Package

First, compile and package your Java application into a WAR (Web Application Archive) file.

```bash
# Navigate to project root directory
cd /path/to/docker-java-sample-webapp

# Clean previous builds and create new WAR
mvn clean package
```

✅ **Expected Output**: `target/docker-java-sample-webapp.war` file is created

---

### Step 2️⃣ : Build the Docker Image

Create a Docker image that packages Tomcat with your WAR file. The Dockerfile uses a multi-stage build for optimization.

```bash
# Build Docker image
docker build -t k8s_java_project:1.0 .

**What the Dockerfile does:**
- **Stage 1**: Uses Maven to build and compile your Java code
- **Stage 2**: Uses Tomcat to run the final application
- **Result**: A lightweight image (~300-400MB) with Tomcat server
```

✅ **Expected Output**: Image `k8s_java_project:1.0` appears in your Docker images list

---

### Step 3️⃣ : Start Minikube

Initialize a local Kubernetes cluster using Minikube.

```bash
# Start Minikube with Docker driver
minikube start --driver=docker

# Verify Minikube is running
minikube status
```

⏳ **Note**: First startup takes 1-2 minutes. Subsequent starts are faster.

---

### Step 4️⃣ : Load Image into Minikube

Transfer your Docker image into Minikube's container registry so the Kubernetes cluster can use it.

```bash
# Load the image into Minikube
minikube image load k8s_java_project:1.0
```

✅ **Expected Output**: `k8s_java_project:1.0` appears in Minikube's image list

---

### Step 5️⃣ : Deploy to Kubernetes

Apply the Kubernetes configuration files in the correct order to create your namespace, deployment, and service.

```bash
# 1. Create the Namespace
kubectl apply -f namespace.yml

# 2. Deploy the application (Tomcat + WAR)
kubectl apply -f deployment.yml

# 3. Create the Service (to expose the app)
kubectl apply -f service.yml

# Verify all resources are created
kubectl get all -n java-app
```

✅ **Expected Output**: 
- Namespace `java-app` created
- Deployment with 1 pod running
- Service `app-service` with NodePort

---

### Step 6️⃣ : Access Your Application

Choose one of the following methods to access your running Java application:

#### **Option A: Port-Forward (Recommended for Local Testing)** ⚡

```bash
# Forward local port 8080 to service port 80
kubectl port-forward svc/app-service 8080:80 -n java-app
```

Then open your browser and visit: **http://localhost:8080/?name=YourName**

#### **Option B: Get Minikube Service URL** 🌐

```bash
# Automatically opens browser or prints the URL
minikube service app-service -n java-app --url

# Example output: http://192.168.49.2:30123
```

Then visit the URL in your browser with: **http://IP:PORT/?name=YourName**

#### **Option C: Direct NodePort Access** 🔌

```bash
# Get the NodePort
kubectl get svc app-service -n java-app

# Get Minikube IP
minikube ip

# Combine both to form: http://<MINIKUBE-IP>:<NODE-PORT>/?name=YourName
```

### 🎯 Test the Application

Visit one of the URLs above with a query parameter:

```
http://localhost:8080/?name=Alice
http://localhost:8080/?name=Docker
```

**Expected Response**: `Hello1 Alice` or `Hello1 Docker`

---

## 🔄 Workflow Summary

```
1. Write Java Code (MainServlet.java)
           ⬇️
2. Build WAR with Maven (mvn clean package)
           ⬇️
3. Build Docker Image (docker build)
           ⬇️
4. Start Minikube (minikube start)
           ⬇️
5. Load Image to Minikube (minikube image load)
           ⬇️
6. Deploy to Kubernetes (kubectl apply)
           ⬇️
7. Access Application (port-forward or service URL)
```

---

## 📚 Useful Commands Reference

```bash
# Build & Deploy
mvn clean package -DskipTests
docker build -t k8s_java_project:1.0 .
minikube image load k8s_java_project:1.0

# Kubernetes Operations
kubectl apply -f namespace.yml
kubectl apply -f deployment.yml
kubectl apply -f service.yml

# Monitoring & Debugging
kubectl get pods -n java-app
kubectl logs <pod-name> -n java-app
kubectl describe pod <pod-name> -n java-app
kubectl port-forward svc/app-service 8080:80 -n java-app

# Cleanup
kubectl delete namespace java-app
minikube delete
```

---

## 🎓 Technology Stack

| Component | Version | Purpose |
|-----------|---------|---------|
| Java | 8 | Backend application language |
| Maven | 3.8.6 | Build tool |
| Tomcat | 9.0 | Application server |
| Docker | Latest | Containerization |
| Kubernetes | Latest | Orchestration |
| Minikube | Latest | Local K8s cluster |

---

## 📧 Support & Resources

- **Docker Docs**: https://docs.docker.com/
- **Kubernetes Docs**: https://kubernetes.io/docs/
- **Minikube Guide**: https://minikube.sigs.k8s.io/
- **Maven Guide**: https://maven.apache.org/

---

**Happy Deploying! 🎉**
