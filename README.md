# Task 5 – Build a Kubernetes Cluster Locally with Minikube

## 🎯 Objective
Deploy and manage applications in Kubernetes using:
- **Minikube** – Local Kubernetes cluster
- **kubectl** – Kubernetes command-line tool
- **Docker** – Container image builder

This guide is designed for running Minikube on an **EC2 instance** with `--driver=none` so NodePort services are directly reachable from your browser.

---

## 📦 Prerequisites
- AWS EC2 instance running **Ubuntu 22.04 LTS**
- Instance type: **t2.medium** or bigger (2 vCPUs, 2GB RAM)
- Security Group: allow:
  - SSH (22)
  - NodePort range **30000–32767** (or specific port you choose)

---

## 🛠 1. Install Dependencies
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io conntrack curl apt-transport-https

# Enable Docker
sudo systemctl enable docker
sudo systemctl start docker

📥 2. Install kubectl

curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/kubectl
kubectl version --client
📥 3. Install Minikube

curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
🚀 4. Start Minikube with --driver=none

sudo minikube start --driver=none
🔧 5. Fix Permissions

sudo chown -R $USER $HOME/.kube $HOME/.minikube
✅ 6. Verify Cluster

kubectl get nodes
kubectl get pods -A
📂 7. Clone Your Application Repo

git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
🐳 8. Build Docker Image Inside Minikube
Skip if using a public image from Docker Hub

docker build -t myapp:1.0 .
Update deployment.yaml:

image: myapp:1.0
imagePullPolicy: IfNotPresent
📜 9. Example deployment.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 1
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp-container
        image: myapp:1.0               # Use local image built inside Minikube
        imagePullPolicy: IfNotPresent  # Avoid pulling from remote registry
        ports:
        - containerPort: 80
📜 10. Example service.yaml

apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  type: NodePort
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080  # Fixed NodePort for easy access
🚢 11. Deploy App

kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
🔍 12. Check Resources

kubectl get deployments
kubectl get pods
kubectl get svc
📈 13. Scale Deployment

kubectl scale deployment myapp --replicas=3
kubectl get pods
📝 14. Describe and Logs

kubectl describe pod <pod-name>
kubectl logs <pod-name>
🌐 15. Access Application
In AWS Security Group → open TCP port 30080

Visit in browser:

http://<EC2_PUBLIC_IP>:30080
🛑 16. Stop Cluster (optional)

minikube stop
⚠️ Notes
--driver=none runs Kubernetes directly on the EC2 host network → NodePorts are accessible without SSH tunnels.

If using --driver=docker, services may only be reachable inside the EC2 instance unless you set up port forwarding.
