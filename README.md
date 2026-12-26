# MERN Crash Course

This is a simple project showcasing the MERN (MongoDB, Express.js, React.js, Node.js) stack.

## Features

- **MongoDB**: Database to store application data.
- **Express.js**: Backend framework to handle API routes.
- **React.js**: Frontend library to build the user interface.
- **Node.js**: Runtime environment for executing server-side JavaScript.

---

## Prerequisites

Make sure you have the following installed on your system:

- **Node.js**: [Download](https://nodejs.org/)
- **MongoDB**: [Download](https://www.mongodb.com/try/download/community)
- **npm** or **yarn**: Comes with Node.js.

## Installation Steps and running the app

### 1. Clone the repository

## Run app on local

```Shell
# Command to clone repo
$ git clone git@github.com:iambkv/mern-crash-course.git

# Command to change directory
$ cd mern-crash-course

# Update MongoDB URL in .env file
  MONGO_URI= <Enter MONGODB URL Here>

# Command to set the environment local
$ $env:NODE_ENV="development"

# Command to build app
$ npm run build

# Command to run app
$ npm run start
```


## Run with Docker (manual commands)

Run the commands from the project root, where the `Dockerfile` and `.env` file are located. Make sure `.env` contains a valid `MONGO_URI`. This project connects to that MongoDB URI; it does not start a MongoDB container. If MongoDB is running on your computer, use `host.docker.internal` instead of `localhost` in its URI so the app container can reach it.

```powershell
# Build the image from the Dockerfile. This installs dependencies and builds React,
# but does not start the app.
docker build -t mern-app .

# Run in the foreground. Logs appear here; Ctrl+C stops the container.
# --env-file passes MONGO_URI and other .env variables into the container.
# NODE_ENV=production makes Express serve the built React frontend.
docker run --name mern-app -p 5000:5000 --env-file .env -e NODE_ENV=production mern-app
```

To run it in the background instead, use this run command in place of the one above:

```powershell
# -d runs in the background; --name makes later log/stop commands easier.
docker run -d --name mern-app -p 5000:5000 --env-file .env -e NODE_ENV=production mern-app

# View app logs. Ctrl+C stops following logs, not the container.
docker logs -f mern-app

# Stop and later restart the container.
docker stop mern-app
docker start mern-app
```

Open [http://localhost:5000](http://localhost:5000) in your browser.

## Run with Docker Compose

Compose reads `docker-compose.yml` and applies the build, port, and environment settings declared there. The file uses the Dockerfile to build the image, passes `.env` to the app, and sets `NODE_ENV=production`. It does not start MongoDB; the app connects to the server configured in `MONGO_URI`.

If you started the app using the manual `docker run` command above, stop it first because it is already using port 5000:

```powershell
# Stop the manually-created container if it is running.
docker stop mern-app
```

Then start the application with Compose:

```powershell
# Build the image if needed, then run the app in the foreground.
# Logs appear in this terminal; Ctrl+C stops the Compose app.
docker compose up --build
```

To run in the background and manage it later:

```powershell
# Build if needed and run in the background; the terminal prompt returns.
docker compose up --build -d

# Follow app logs. Ctrl+C stops log-following but leaves the app running.
docker compose logs -f app

# Stop containers but keep them so they can be started again.
docker compose stop
docker compose start

# Stop and remove the Compose containers and its default network.
docker compose down
```

After changing app code, use `docker compose up --build -d` to rebuild and start the updated image. With Compose, you do not need to run a separate `docker build` or type the long `docker run` command; those settings are stored in `docker-compose.yml`.

## Run locally with Kubernetes

Kubernetes manages containers as a cluster. A **Deployment** keeps the requested number of app Pods running, a **Service** gives those Pods a stable network address, and a **Secret** supplies private environment variables. For this project, Kubernetes runs the MERN app container; MongoDB remains at the host/database specified by `MONGO_URI` (this setup does not create a MongoDB Pod).

You do not need a remote server. Install Docker Desktop and `kubectl`, then create a local cluster with [kind](https://kind.sigs.k8s.io/), which runs Kubernetes nodes as Docker containers. From the project root in PowerShell:

```powershell
# Create a local, single-node Kubernetes cluster (run once).
kind create cluster --name mern-local

# Build the app image and make it available to the kind cluster.
docker build -t mern-app:local .
kind load docker-image mern-app:local --name mern-local

# Create/update a Kubernetes Secret from the local .env file.
# Keep .env private; do not commit it to Git.
kubectl create secret generic mern-app-secrets --from-env-file=.env --dry-run=client -o yaml | kubectl apply -f -

# Create the Deployment and Service from the Kubernetes manifests.
kubectl apply -f k8s/

# Wait until the app Pod is ready, then forward local port 5000 to the Service.
kubectl rollout status deployment/mern-app --timeout=180s
kubectl port-forward service/mern-app 5000:5000
```

Keep the `port-forward` command running and open [http://localhost:5000](http://localhost:5000). In another terminal, inspect the running resources and app logs:

```powershell
kubectl get deployments,pods,services
kubectl logs deployment/mern-app
```

After changing application code, rebuild and reload the local image, then restart the Deployment:

```powershell
docker build -t mern-app:local .
kind load docker-image mern-app:local --name mern-local
kubectl rollout restart deployment/mern-app
kubectl rollout status deployment/mern-app --timeout=180s
```

When finished, stop port-forwarding with Ctrl+C. Remove the app resources and local cluster when you no longer need them:

```powershell
kubectl delete -f k8s/
kubectl delete secret mern-app-secrets
kind delete cluster --name mern-local
```

In this local flow, `docker build` creates the app image, kind provides the local Kubernetes cluster, `kubectl apply` tells Kubernetes the desired state, the Deployment keeps the Pod running, and the Service plus `port-forward` makes the app reachable from your browser. If the Pod fails, inspect `kubectl describe pod -l app=mern-app` and `kubectl logs deployment/mern-app`; a MongoDB URI/network issue can stop the backend even when the manifests are valid.
