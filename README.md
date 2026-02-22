# Custom WordPress REST API Plugin (Dockerized)

## 📌 Project Overview

This project is a custom WordPress plugin that integrates with the **API Ninjas Quotes API** and exposes a custom REST API endpoint inside WordPress.

The application is fully containerized using Docker and follows professional best practices:

- Clean and modular plugin structure
- Class-based architecture
- Secure environment variable configuration
- No hardcoded API keys
- Proper REST API implementation
- Docker-based local development setup

---

# ⚙️ How the Project Was Built (From Start to Finish)

## 1️⃣ Docker Environment Setup

- Used the official WordPress Docker image
- Used MySQL as the database service
- Exposed WordPress on port `8082`
- Connected WordPress and database containers
- Used `.env` file for secure configuration

---

## 2️⃣ Environment Variable Configuration

Created a `.env` file in the project root:

API_NINJAS_KEY=your_api_key_here

# 🏗 Exposed the variable inside wp-config.php: 

define( 'API_NINJAS_KEY', getenv_docker('API_NINJAS_KEY', '') );

## 3️⃣ Plugin Development

A custom plugin was created inside: wp-content/plugins/custom-plugin/

# 🏗 basic-wp-project\wordpress\wp-content\plugins\custom-plugin\includes\class-custom-plugin.php executes Core Class Responsibilities such as :

Registers custom REST route at GET /wp-json/yasmin/v1/quote

Handles external API requests:https://api.api-ninjas.com/v2/quotes

Formats and returns JSON responses

Handles errors properly

## 4️⃣ Custom REST API Endpoint: GET /wp-json/yasmin/v1/quote

## 5️⃣ External API Integration:  https://api.api-ninjas.com/v2/quotes


---

## 🚀  How to Run the Project (Step-by-Step)

# ✅ Prerequisites

Docker installed

Docker Compose installed

# 🔹 Step 1: Clone or Download the Project

git clone https://github.com/Legend373/basic-wp-project.git

cd project-root

# 🔹 Step 2: Create the .env File

In the root directory:

touch .env

Add:API_NINJAS_KEY=your_real_api_key_here

# 🔹 Step 3: Start Docker Containers

docker compose up -d

This will:

Start MySQL container

Start WordPress container

Connect services automatically


# 🔹 Step 4: Complete WordPress Installation (if wordpress is not installed yet)

Open your browser:http://localhost:8082

Follow the WordPress installation wizard.

# 🔹 Step 5: Activate the Plugin

Go to WordPress Dashboard

Navigate to Plugins

Activate Custom Plugin

# 🔹 Step 6: Enable Permalinks(if not enabled yet)

Go to:Settings → Permalinks

Select:Post name

Click Save Changes.

(This enables proper REST routing.)

# 🔹 Step 7: Test the API Endpoint

Without Category Filter
http://localhost:8082/wp-json/yasmin/v1/quote

With Category Filter
http://localhost:8082/wp-json/yasmin/v1/quote?categories=wisdom