# Multi-Container DevOps: Node.js & MongoDB Todo API

[![DevOps Config & API Syntax Checks](https://github.com/sharanrenukeshbharmshetty/Multi_container_DevOps/actions/workflows/ci.yml/badge.svg)](https://github.com/sharanrenukeshbharmshetty/Multi_container_DevOps/actions/workflows/ci.yml)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white)
![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB)

A robust, multi-container DevOps project demonstrating the integration of a **Node.js/Express REST API** with a **MongoDB** database. The entire infrastructure is containerized using Docker and orchestrated with Docker Compose, ensuring a seamless, reproducible development and deployment environment.

## 🏗️ Architecture

The architecture relies on two connected containers running in an isolated Docker network:
1. **API Service (`app`)**: A Node.js container exposing a RESTful Express server on Port 3000.
2. **Database Service (`mongodb`)**: A MongoDB container exposing Port 27017, utilizing a persistent Docker volume (`mongo-data`) to prevent data loss across container restarts.

## ⚙️ How It Works

```mermaid
flowchart LR
    U[Client<br/>curl / Postman] -- "HTTP :3000" --> A[app container<br/>Node.js + Express]
    A -- "mongodb:27017" --> D[mongodb container<br/>MongoDB]
    D --> V[(mongo-data volume)]
```

1. **Build:** `docker compose up --build` builds the API image from the `Dockerfile` (Node.js 20 Alpine) and pulls the official MongoDB image.
2. **Start:** Compose creates the `todo-network` bridge network and the `mongo-data` volume, starts the `mongodb` container, then starts the `app` container.
3. **Connect:** The API reads `MONGO_URI` and reaches the database using the service name `mongodb` as its hostname. Docker's built-in DNS resolves that name.
4. **Handle requests:** A client calls an endpoint such as `POST /todos`. Express checks the input, Mongoose reads or writes the todo in MongoDB, and the API replies with JSON (a successful delete returns `204` with no body).
5. **Keep the data:** Todos are stored in the `mongo-data` volume, so they are still there after `docker compose down` and a restart. Running `docker compose down -v` deletes them.
6. **Recover:** Both services use `restart: unless-stopped`, so Docker restarts a container if it crashes.

## ✨ Features
- **Full CRUD Operations**: Create, Read, Update, and Delete Todos.
- **Persistent Storage**: Data survives container teardowns via Docker Volumes.
- **Container Networking**: Services communicate securely over a custom bridge network.
- **Optimized Builds**: Multi-stage-ready Node.js Alpine images with `.dockerignore` for minimal footprint.

## 🚀 Getting Started

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running.

### Installation & Execution
1. Clone this repository.
2. Navigate to the project directory:
   ```bash
   cd Multi_container_DevOps
   ```
3. Build and start the infrastructure:
   ```bash
   docker compose up --build
   ```

## 📡 API Endpoints

| Method | Endpoint | Description | Body / Params |
| :--- | :--- | :--- | :--- |
| **GET** | `/todos` | Fetch all Todos | None |
| **POST** | `/todos` | Create a new Todo | `{ "title": "String" }` |
| **GET** | `/todos/:id` | Fetch a single Todo | URL Param: `id` |
| **PUT** | `/todos/:id` | Update a Todo | `{ "title": "String", "completed": boolean }` |
| **DELETE**| `/todos/:id` | Delete a Todo | URL Param: `id` |
| **GET** | `/health` | API health check | None |

## 📂 Project Structure

```text
├── src/
│   └── server.js              # Express REST API & Mongoose Todo model
├── Dockerfile                 # Node.js 20 Alpine container build
├── compose.yaml               # Multi-container app + MongoDB orchestration
├── package.json               # Express & Mongoose dependencies
├── TESTING_COMMANDS.md        # Step-by-step PowerShell API test commands
└── .github/workflows/ci.yml   # Read-only syntax & Compose config check
```

## 🛠️ Testing the API
Detailed, step-by-step PowerShell commands for testing all endpoints are provided in the [TESTING_COMMANDS.md](TESTING_COMMANDS.md) file.
