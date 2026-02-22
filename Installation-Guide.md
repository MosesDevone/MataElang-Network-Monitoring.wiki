# ⚙️ Installation Guide (Quick Start)

This guide will help you run MataElang Network Monitoring on your server or local machine.

### 📋 System Prerequisites
Before you begin, ensure your machine has the following:
* Operating System: Linux (Ubuntu 20.04/22.04 LTS is highly recommended)
* Minimum RAM: 4GB (8GB for optimal performance)
* Installed: **Git**, **Docker**, and **Docker Compose**.

### 🚀 Installation Steps

**1. Clone the Repository**
Download the source code from GitHub to your machine:
\`\`\`bash
git clone https://github.com/MosesDevone/MataElang-Network-Monitoring.git
cd MataElang-Network-Monitoring
\`\`\`

**2. Environment Configuration**
Copy the default environment file and adjust your IP or network configurations:
\`\`\`bash
cp .env.example .env
nano .env
\`\`\`

**3. Run with Docker**
Execute the following command to pull the *images* and run all services (Sensor, Database, Dashboard) in the background:
\`\`\`bash
docker-compose up -d
\`\`\`

**4. Verification**
Ensure all containers are running normally:
\`\`\`bash
docker-compose ps
\`\`\`
Access the monitoring dashboard via your browser at: `http://localhost:8080` (adjust the port if you changed it in the `.env` file).