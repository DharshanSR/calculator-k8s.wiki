# Architecture

## Components

- **Frontend:** React-based user interface for the calculator.
- **Backend:** Node.js and ExpressJS API for calculation logic.
- **Containerization:** Docker used to package both frontend and backend.
- **Orchestration:** Kubernetes (Minikube/Rancher) manages deployment, scaling, and networking.

## Flow

1. User interacts with the React frontend.
2. Requests sent to the ExpressJS backend.
3. Backend responds with calculation results.
4. All components are containerized and managed by Kubernetes.

## Files & Structure

- `frontend/`: React app
- `backend/`: Node.js/ExpressJS API
- `Dockerfile`: Container specification
- `k8s/`: Kubernetes manifests (Deployment, Service, etc.)
