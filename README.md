# Book Catalog Orchestration

This repository contains the orchestration layer for the Book Catalog project. It provides the necessary configurations to run the entire application ecosystem locally using both Docker Compose and Kubernetes.

For a complete architectural overview of the project, please see the main hub:
**[➡️ View Main Project Hub: `book-catalog`](https://github.com/DanLearnings/book-catalog)**

---

## 🚀 Getting Started

This guide explains how to run the full application stack on your local machine.

### Prerequisites

-   [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running.
-   For the Kubernetes option, ensure you have **enabled Kubernetes** in Docker Desktop settings.
-   [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/) command-line tool.

---

### Option 1: Running with Docker Compose (Recommended for Local Development)

This is the simplest way to get the entire application running.

1.  **Clone this repository:**
    ```bash
    git clone https://github.com/DanLearnings/book-catalog-orchestration.git
    cd book-catalog-orchestration
    ```

2.  **Start the application:**
    ```bash
    docker-compose up -d
    ```
    This command will pull the latest `:main` images for the API and Frontend from GHCR, start a PostgreSQL database, and connect everything.

3.  **Access the application:**
    -   Frontend: [http://localhost:4200](http://localhost:4200)
    -   Backend API: [http://localhost:8080/api/v1/books](http://localhost:8080/api/v1/books)

4.  **To stop the application:**
    ```bash
    docker-compose down
    ```

---

### Option 2: Running with Kubernetes (Local Simulation)

This method deploys the application to the local Kubernetes cluster provided by Docker Desktop, simulating a production environment.

1.  **Ensure your Kubernetes cluster is running.**

2.  **Install the Nginx Ingress Controller** (only needs to be done once):
    ```bash
    kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
    ```
    Wait a minute for the controller to start. Check its status with `kubectl get pods -n ingress-nginx`.

3.  **Deploy the application manifests in order:**
    ```bash
    # 1. Deploy the Database
    kubectl apply -f k8s/database-manifests.yml

    # 2. Deploy the Backend API
    kubectl apply -f k8s/backend-api-manifests.yml

    # 3. Deploy the Frontend and Ingress
    kubectl apply -f k8s/frontend-manifests.yml
    ```

4.  **Access the application:**
    -   The application will be available at [http://localhost](http://localhost) (no port number).

5.  **To tear down the application:**
    ```bash
    kubectl delete -f k8s/frontend-manifests.yml
    kubectl delete -f k8s/backend-api-manifests.yml
    kubectl delete -f k8s/database-manifests.yml
    ```
