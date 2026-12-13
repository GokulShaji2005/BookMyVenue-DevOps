# Task 01 – Deploy Application on AWS EC2

## 1. Project Overview

This task focuses on deploying the BookMyVenue web application on Amazon Web Services (AWS) using an EC2 instance.

BookMyVenue is a venue booking application that allows users to register, log in, browse venues and make bookings.

### Technology Stack

| Component | Technology |
|---|---|
| Frontend | Next.js |
| Backend | NestJS |
| Database | PostgreSQL 18 |
| Runtime | Node.js 24 |
| Web Server / Reverse Proxy | Nginx |
| Operating System | Amazon Linux 2023 |
| Cloud Platform | AWS |

**Application Source Code:**  
https://github.com/GokulShaji2005/BookMyVenue

**Deployed Application:**  
http://YOUR_EC2_PUBLIC_IP

---

## 2. AWS Infrastructure Setup

### 2.1 AWS Region

The infrastructure was deployed in the AWS Asia Pacific (Sydney) region.

- Region: `ap-southeast-2`

### 2.2 Virtual Private Cloud (VPC)

A custom VPC was created to isolate the application infrastructure from other AWS networks.

| Configuration | Value |
|---|---|
| VPC Name | bookmyvenue-vpc |
| VPC ID | vpc-054cac7aeecfe9afd |
| IPv4 CIDR | 10.0.0.0/16 |

### 2.3 Subnet Configuration

Two subnets were created inside the custom VPC.

#### Public Subnet

| Configuration | Value |
|---|---|
| Name | bookmyvenue-public-subnet-1 |
| CIDR | 10.0.1.0/24 |
| Availability Zone | ap-southeast-2b |
| Auto-assign public IPv4 | Enabled |

The EC2 application instance was deployed in this public subnet.

#### Private Subnet

| Configuration | Value |
|---|---|
| Name | bookmyvenue-private-subnet-1 |
| CIDR | 10.0.2.0/24 |
| Availability Zone | ap-southeast-2b |

The private subnet was created for network separation. No application services were deployed inside it in this deployment.

### 2.4 Internet Gateway

An Internet Gateway was created and attached to the custom VPC.

- Name: `bookmyvenue-igw`
- Internet Gateway ID: `igw-0ca4a82b24009bdb8`

This provides internet connectivity to resources in the public subnet through the public route table.

### 2.5 Route Tables

Two route tables were configured.

#### Public Route Table

- Name: `bookmyvenue-public-rt`
- Associated with the public subnet.
- Contains the local VPC route.
- Contains a default route (`0.0.0.0/0`) pointing to the Internet Gateway.

#### Private Route Table

- Name: `bookmyvenue-private-rt`
- Associated with the private subnet.
- Contains the local VPC route.
- No internet default route or NAT Gateway was configured.

---

## 3. EC2 Instance Configuration

An EC2 instance was launched to host the BookMyVenue application.

| Configuration | Value |
|---|---|
| Instance Name | bookmyvenue-ec2 |
| Instance ID | i-07d1a0b3f7bc30b33 |
| Instance Type | t3.micro |
| Operating System | Amazon Linux 2023 |
| Architecture | x86_64 |
| vCPUs | 2 |
| RAM | 1 GiB |
| Storage | 8 GiB gp3 |
| Private IP | 10.0.1.85 |
| VPC | bookmyvenue-vpc |
| Subnet | bookmyvenue-public-subnet-1 |

The EC2 instance was assigned a public IPv4 address to allow SSH administration and access to the web application.

**Current Public IP:** Replace this with the current public IPv4 address displayed in the EC2 console.

---

## 4. Security Group Configuration

A Security Group was configured to control inbound and outbound network traffic to the EC2 instance.

- Name: `bookmyvenue-web-sg`
- Security Group ID: `sg-0fe1efcb137b49e15`

### Inbound Rules

| Type | Port | Source | Purpose |
|---|---|---|---|
| SSH | 22 | My IP (/32) | Remote server administration |
| HTTP | 80 | 0.0.0.0/0 | Public web application access |
| HTTPS | 443 | 0.0.0.0/0 | Reserved for HTTPS access |

The application ports 3000, 5000 and 5432 were not exposed directly to the public internet.

Outbound traffic was allowed.

**Note:** HTTPS/TLS was not configured in this deployment. Port 443 being allowed in the Security Group does not mean HTTPS is operational.

---

## 5. IAM Configuration

An IAM role named `BookMyVenue-EC2-Role` was created with EC2 as its trusted service.

The EC2 role attachment should be verified in the EC2 instance's Security tab before marking this configuration as complete.

The principle of least privilege should be followed when attaching permissions. Only the AWS permissions required by the application should be granted.

---

## 6. Server Environment Setup

After launching the EC2 instance, an SSH connection was established using the downloaded key pair.

The required packages were installed.

The following tools were configured:

- Git
- Node.js
- npm
- PostgreSQL 18
- Nginx
- curl and other utility packages

Node.js was installed using the Amazon Linux package manager.

```bash
sudo dnf install -y nodejs24
```

The installed versions were verified:

```bash
node --version
npm --version
```

---

## 7. Cloning the Application

The BookMyVenue source code was cloned from GitHub onto the EC2 instance.

```bash
git clone https://github.com/GokulShaji2005/BookMyVenue.git

cd BookMyVenue
```

The project contains two main application directories:

- `bmvfrontend` – Next.js frontend.
- `bmvBackend` – NestJS backend.

---

## 8. PostgreSQL Database Setup

PostgreSQL 18 was configured on the EC2 instance.

A database and application database user were configured for BookMyVenue.

The existing database backup was transferred to the server and restored into the BookMyVenue database.

The `uuid-ossp` extension was also enabled.

The database connection was configured using environment variables.

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=<DATABASE_USER>
DB_PASS=<DATABASE_PASSWORD>
DB_NAME=bookmyvenue
```

Sensitive credentials were stored in the backend environment file and were not included in the public GitHub repository.

Database access was verified by connecting to PostgreSQL and checking the restored application records.

The application database includes tables for users, venues, bookings, customer profiles, venue images and venue documents.

---

## 9. Backend Deployment – NestJS

The backend dependencies were installed.

```bash
cd ~/BookMyVenue/bmvBackend

npm install
```

The backend was configured using environment variables, including the database connection details and application settings.

The production build was generated:

```bash
npm run build
```

The backend was tested locally on port 5000.

```bash
curl -i http://localhost:5000/
```

The application returned an HTTP 200 response with `Hello World!`, confirming that the NestJS server was running.

The backend API uses the `/api` global route prefix.

---

## 10. Frontend Deployment – Next.js

The frontend dependencies were installed.

```bash
cd ~/BookMyVenue/bmvfrontend

npm ci
```

The Next.js application was built for production.

```bash
npm run build
```

The application uses Next.js standalone output.

After the build, the required static assets were copied into the standalone deployment directory.

```bash
mkdir -p .next/standalone/.next

cp -r .next/static .next/standalone/.next/

if [ -d public ]; then
  cp -r public .next/standalone/
fi
```

The frontend was configured to communicate with the backend through the internal API endpoint.

```text
BACKEND_INTERNAL_URL=http://localhost:5000/api
```

The frontend was tested locally on port 3000.

```bash
curl -I http://localhost:3000
```

The server returned an HTTP 200 response.

---

## 11. Nginx Reverse Proxy Configuration

Nginx was installed and configured as the reverse proxy for the Next.js frontend.

Nginx listens on port 80 and forwards incoming HTTP requests to the frontend running on port 3000.

The configuration was created at:

```text
/etc/nginx/conf.d/bookmyvenue.conf
```

The main configuration is:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name _;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

The Nginx configuration was tested:

```bash
sudo nginx -t
```

Nginx was enabled and started:

```bash
sudo systemctl enable --now nginx
```

### Application Request Flow

1. The user accesses the EC2 public IP through HTTP.
2. Nginx receives the request on port 80.
3. Nginx forwards the request to Next.js on port 3000.
4. The Next.js API proxy forwards backend API requests to NestJS on port 5000.
5. NestJS communicates with PostgreSQL on port 5432.

---

## 12. Automatic Service Management Using systemd

Initially, the frontend and backend were started manually. To ensure that they automatically restart after an EC2 reboot or process failure, systemd service files were configured.

### Backend Service

Service file:

```text
/etc/systemd/system/bookmyvenue-backend.service
```

Configuration:

```ini
[Unit]
Description=BookMyVenue NestJS Backend
After=network.target postgresql.service
Requires=postgresql.service

[Service]
Type=simple
User=ec2-user
WorkingDirectory=/home/ec2-user/BookMyVenue/bmvBackend
EnvironmentFile=/home/ec2-user/BookMyVenue/bmvBackend/.env
ExecStart=/usr/bin/node dist/main
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Frontend Service

Service file:

```text
/etc/systemd/system/bookmyvenue-frontend.service
```

Configuration:

```ini
[Unit]
Description=BookMyVenue Next.js Frontend
After=network.target bookmyvenue-backend.service
Requires=bookmyvenue-backend.service

[Service]
Type=simple
User=ec2-user
WorkingDirectory=/home/ec2-user/BookMyVenue/bmvfrontend
Environment=NODE_ENV=production
Environment=BACKEND_INTERNAL_URL=http://localhost:5000/api
Environment=COOKIE_SECURE=false
Environment=PORT=3000
Environment=HOSTNAME=0.0.0.0
ExecStart=/usr/bin/node .next/standalone/server.js
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

The services were enabled and started using:

```bash
sudo systemctl daemon-reload

sudo systemctl enable --now bookmyvenue-backend

sudo systemctl enable --now bookmyvenue-frontend
```

PostgreSQL and Nginx were also configured to start automatically.

The status of each service can be checked using:

```bash
sudo systemctl status bookmyvenue-backend
sudo systemctl status bookmyvenue-frontend
sudo systemctl status postgresql
sudo systemctl status nginx
```

---

## 13. Deployment Verification and Testing

After completing the deployment, the application was tested through its public EC2 address.

The following checks were performed:

| Test | Result |
|---|---|
| Frontend homepage | Successful |
| Login page | Successful |
| User login | Successful |
| Backend API | Successful |
| PostgreSQL connectivity | Verified |
| Nginx reverse proxy | Successful |
| Application access through public IP | Successful |
| Backend systemd service | Active |
| Frontend systemd service | Active |
| PostgreSQL systemd service | Active |
| Nginx systemd service | Active |

### Reboot Persistence Test

To verify automatic startup, the EC2 instance was rebooted.

```bash
sudo reboot
```

After reconnecting through SSH, all four services were checked:

```bash
sudo systemctl is-active bookmyvenue-backend

sudo systemctl is-active bookmyvenue-frontend

sudo systemctl is-active postgresql

sudo systemctl is-active nginx
```

All four services returned:

```text
active
active
active
active
```

The application was also tested again after reboot, and it remained accessible.

This confirmed that the application services were configured for automatic startup.

---

## 14. Challenges Faced and Solutions

### 14.1 Memory Limitation During Frontend Installation

The initial frontend dependency installation was terminated because of insufficient available memory on the EC2 instance.

**Solution:** A 2 GB swap file was configured to provide additional virtual memory during dependency installation and build operations.

### 14.2 Standalone Build Static Assets

The Next.js standalone output did not automatically include the required static assets in its deployment directory.

**Solution:** The `.next/static` directory and public assets were copied into the standalone directory before starting the application.

### 14.3 Frontend and Backend Communication

The frontend API proxy initially used an incorrect backend URL, which resulted in API requests reaching the wrong endpoint.

**Solution:** The internal backend URL was corrected to:

```text
http://localhost:5000/api
```

The API forwarding was verified through a test request.

### 14.4 Maintaining Application Availability

The frontend and backend were initially running as manually started processes.

**Solution:** systemd service files were created to manage the application processes and restart them automatically.

---

## 15. Current Deployment Limitations

The current deployment uses HTTP and does not have HTTPS/TLS configured.

The frontend cookie configuration currently uses `COOKIE_SECURE=false` because the application is accessed through HTTP. This should be changed when HTTPS is configured.

The EC2 instance is a small `t3.micro` instance. Its resource capacity should be evaluated before handling production traffic at scale.

The PostgreSQL database currently runs on the EC2 host rather than on a separate managed database service.

---

## 16. Conclusion

BookMyVenue was successfully deployed on AWS EC2 using a custom VPC, public and private subnet configuration, Internet Gateway, route tables and Security Groups.

The Next.js frontend, NestJS backend and PostgreSQL database were configured on the EC2 server. Nginx was used as a reverse proxy to expose the web application through HTTP.

systemd was configured to manage the frontend and backend services. The application was tested through its public IP address, and a reboot test confirmed that all required services started automatically.

This deployment provided practical experience with AWS infrastructure setup, Linux server administration, database deployment, reverse proxy configuration, application hosting and service management.
