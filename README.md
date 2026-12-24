# MedERP — Medical B2B Platform on AWS EC2 with Docker Compose

MedERP is a B2B ordering platform where hospitals order medical products from distributors. This guide records its deployment on a single AWS EC2 instance, from database setup to an approved order.

Application source: [Rohit-1920/medical_erp](https://github.com/Rohit-1920/medical_erp)

## Contents
1. [Architecture](#architecture)
2. [Prerequisites](#prerequisites)
3. [MongoDB Atlas setup](#1-mongodb-atlas-setup)
4. [EC2 and Docker](#2-ec2-and-docker)
5. [Configure the project](#3-configure-the-project)
6. [Build and verify](#4-build-and-verify)
7. [Seed data](#5-seed-data)
8. [Test the order workflow](#6-test-the-order-workflow)
9. [Operations](#operations)
10. [Troubleshooting](#troubleshooting)

## Architecture

```mermaid
flowchart TD
    B[Browser] -->|port 80| N[frontend: Nginx + React]
    N -->|/api/user| U[user-service :8081]
    N -->|/api/product| P[product-service :8082]
    N -->|/api/order| O[order-service :8083]
    O --> P
    U --> M[(MongoDB Atlas)]
    P --> M
    O --> M
```

Only port 80 is published. The backend ports stay inside the Docker network.

| Layer | Technology |
|---|---|
| Frontend | React, served by Nginx |
| Backend | Java services built with Maven |
| Database | MongoDB Atlas |
| Runtime | Docker, Docker Compose |
| Host | AWS EC2 (us-east-1) |

| Public path | Forwarded to |
|---|---|
| `/api/user/*` | `user-service:8081/api/v1/*` |
| `/api/product/*` | `product-service:8082/api/v1/*` |
| `/api/order/*` | `order-service:8083/api/v1/*` |

## Prerequisites
- AWS account
- MongoDB Atlas account
- Basic Linux command line knowledge

## 1. MongoDB Atlas setup

Create a free cluster (`Cluster0`).

![Atlas project overview](screenshots/01-atlas-overview.png)

Create a database user, and under **Network Access** allow your EC2 public IP. Then choose **Connect → Drivers** and copy the connection string.

![Connection string](screenshots/02-atlas-connection-string.png)

The services use `users_db`, `products_db` and `orders_db`, named in the connection URI. You don't need to create them by hand. The screenshot below shows databases I created manually; the `.env` file does not point to them.

![Data Explorer](screenshots/03-atlas-databases.png)

## 2. EC2 and Docker

Launch an instance:

| Setting | Value |
|---|---|
| OS | Ubuntu Server (22.04 LTS or newer) |
| Type | `t3.medium` (4 GB RAM) |
| Storage | 30 GB |
| Inbound | 22 from your IP, 80 from anywhere |

Connect by SSH or EC2 Instance Connect, then install Docker:

```bash
sudo apt update && sudo apt upgrade -y
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker ubuntu
newgrp docker
docker --version
docker compose version
```

## 3. Configure the project

```bash
git clone https://github.com/Rohit-1920/medical_erp.git
cd medical_erp

cp docker/user-service.Dockerfile    user-service/Dockerfile
cp docker/product-service.Dockerfile product-service/Dockerfile
cp docker/order-service.Dockerfile   order-service/Dockerfile
cp docker/frontend.Dockerfile        frontend/Dockerfile
cp docker/nginx.conf                 frontend/nginx.conf
cp docker/java.dockerignore          user-service/.dockerignore
cp docker/java.dockerignore          product-service/.dockerignore
cp docker/java.dockerignore          order-service/.dockerignore
cp docker/frontend.dockerignore      frontend/.dockerignore
cp docker/docker-compose.yml .
cp docker/.env.example .env
nano .env
```

```env
USER_MONGODB_URI=mongodb+srv://<user>:<password>@<cluster-host>/users_db?retryWrites=true&w=majority
PRODUCT_MONGODB_URI=mongodb+srv://<user>:<password>@<cluster-host>/products_db?retryWrites=true&w=majority
ORDER_MONGODB_URI=mongodb+srv://<user>:<password>@<cluster-host>/orders_db?retryWrites=true&w=majority
# openssl rand -hex 32  (same value for all services)
JWT_SECRET=<your-secret>
JWT_EXPIRATION=86400000
JWT_REFRESH_EXPIRATION=604800000
CORS_ALLOWED_ORIGINS=http://<ec2-public-ip>
LOW_STOCK_THRESHOLD=10
```

![Environment file with secrets hidden](screenshots/04-env-file.png)

> Never commit `.env`. Add it to `.gitignore`.

## 4. Build and verify

```bash
docker compose up --build -d
```

![Images built and containers started](screenshots/05-compose-build.png)

```bash
docker compose ps
curl http://localhost/api/user/actuator/health
curl http://localhost/api/product/actuator/health
curl http://localhost/api/order/actuator/health
```

Each health check should return `{"status":"UP"}`.

![Containers healthy](screenshots/06-health-checks.png)

## 5. Seed data

Run the seed script to create the organizations and three users. In my checkout the scripts were in the project root; if yours are in `docker/`, add that prefix.

```bash
bash docker-seed.sh
```

![Seed output](screenshots/07-seed-users.png)

Demo accounts (change or remove them on any public deployment):

| Role | Email | Password |
|---|---|---|
| Admin | admin@mederr.com | Admin@1234 |
| Distributor | distributor@mederr.com | Dist@1234 |
| Hospital | hospital@mederr.com | Hosp@1234 |

## 6. Test the order workflow

Open `http://<ec2-public-ip>`.

**Step 1.** Log in as the distributor and add a product under **Products → Add Product**.

![Product catalog](screenshots/08-add-product.png)

**Step 2.** Log in as the hospital and place an order under **Orders → New Order**. It starts as *Pending*.

![Pending order](screenshots/09-order-pending.png)

**Step 3.** Log in as the distributor. The order appears under **Pending Approvals**.

![Distributor pending approval](screenshots/10-distributor-pending.png)

**Step 4.** Add stock before approving, otherwise approval fails with `Insufficient stock`. You can also do this right after step 1.

```bash
bash docker-add-stock.sh
```

![Stock added](screenshots/11-add-stock.png)

**Step 5.** Click **Approve**. The status changes to *Approved*.

![Approved order](screenshots/12-order-approved.png)

## Operations

```bash
docker compose up -d                          # start
docker compose down                           # stop
docker compose up --build -d user-service     # rebuild one service
docker compose logs -f order-service          # follow logs
docker stats                                  # resource usage
```

## Troubleshooting

| Problem | Fix |
|---|---|
| `docker-add-stock.sh: No such file or directory` | Run `ls` and use the script's actual path |
| Warning that `version` is obsolete | Remove the `version` line from `docker-compose.yml` |
| Container is unhealthy | Check `docker compose logs <service>`, the MongoDB URI and Atlas Network Access |
| Port 80 already in use | `sudo systemctl disable --now nginx` |
| `curl localhost:8081` refused | Expected; go through `/api/user/...` |
| Permission denied running Docker | `sudo usermod -aG docker ubuntu && newgrp docker` |

## Possible improvements
- HTTPS with a domain and TLS certificate
- Secrets in AWS Secrets Manager
- CI/CD pipeline
- Kubernetes deployment
