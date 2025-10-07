# DevOps Internship Assessment

## Objective
Containerize and deploy a Next.js application using Docker, GitHub Actions, and Kubernetes (Minikube).

---

## 1. Setup Instructions

1. Clone the repository:
```bash
git clone https://github.com/Sathvika2402/devops_assesment.git
cd devops_assesment
Install Node.js dependencies:

bash
Copy code
npm install
Ensure Docker is installed and running.

2. Run Locally
Start the Next.js app locally:

bash
Copy code
npm run dev
Visit: http://localhost:3000

Docker Build and Run
Build the Docker image:

bash
Copy code
docker build -t nextjs-app .
Run the container:

bash
Copy code
docker run -p 3000:3000 nextjs-app
Access the app at: http://localhost:3000

3. GitHub Actions
Automatically builds Docker image on push to main branch.

Pushes image to GitHub Container Registry (GHCR):
ghcr.io/sathvika2402/devops_assesment:latest

4. Kubernetes Deployment (Minikube)
Important: Minikube requires at least 2 CPUs.

On this host (1 CPU), Minikube cannot start, so Kubernetes deployment is not possible locally.

For reference, on a system with 2 or more CPUs:

bash
Copy code
minikube start
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
minikube service nextjs-service
App would then be accessible at: http://<minikube-ip>:32000

5. How to Access the Application
Local Docker: http://localhost:3000

Minikube (2+ CPU host): http://<minikube-ip>:32000

6. Submission Instructions
Create a PUBLIC GitHub repository.

Push all code, Dockerfile, workflows, and Kubernetes manifests:

bash
Copy code
git add .
git commit -m "DevOps assessment submission"
git push -u origin main


7. Notes
Docker-only deployment is fully functional on this host.

Minikube/Kubernetes commands are included for reference but require a host with ≥2 CPUs.

GitHub Actions workflow automatically builds and pushes Docker images on commits to main.
