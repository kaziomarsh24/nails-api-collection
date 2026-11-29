# Nails by Codie - Bruno API Collection

Official API collection and testing environment for the **Nails by Codie** backend platform (`nail-tech`).

---

## 🔗 Connected Repositories (Platform Ecosystem)

| Component | Role | Organization Repository |
| :--- | :--- | :--- |
| **API Request Collection (This Repo)**| Bruno Collection & Environments | [CodeXdevs26/nails-api-collection](https://github.com/CodeXdevs26/nails-api-collection) |
| **Backend API** | Laravel 12 Core API & Business Logic | [CodeXdevs26/nail-tech](https://github.com/CodeXdevs26/nail-tech) |
| **Admin Dashboard** | React 18 / Vite TypeScript Frontend | [CodeXdevs26/nails-by-codie-dashboard](https://github.com/CodeXdevs26/nails-by-codie-dashboard) |
| **Production Deployment Stack**| Standalone VPS Docker Compose & Nginx | [CodeXdevs26/nails-deployment-](https://github.com/CodeXdevs26/nails-deployment-) |

---

## 🚀 Overview

This collection is configured for **[Bruno](https://www.usebruno.com/)**, an open-source, fast, git-friendly API client (lightweight Postman alternative). All collection files and environments are stored as plain text files in version control.

---

## 📥 Getting Started with Bruno

### 1. Download & Install Bruno

Download and install the desktop client for your operating system:
- **macOS / Windows / Linux**: [https://www.usebruno.com/downloads](https://www.usebruno.com/downloads)

### 2. Open Collection in Bruno

1. Launch **Bruno**.
2. Click **"Open Collection"** on the home screen.
3. Browse to this repository and select the **`Nails Apis`** folder.
4. The complete API folder structure will now load in the left sidebar.

---

## 🌍 Environments

Two predefined environments are configured under `Nails Apis/environments`:

| Environment | Base URL | Description |
| :--- | :--- | :--- |
| **Production** | `https://api.nailsbycodie.shop/api` | Live production VPS backend |
| **Local** | `http://localhost:8000/api` | Local development backend |

### Selecting an Environment in Bruno:
In the top-right corner of the Bruno window, click the environment dropdown and choose **Production** or **Local**.

---

## 📂 Collection Structure

- **`Auth`**:
  - `POST /v1/auth/register` - User registration
  - `POST /v1/auth/login` - User login
  - `POST /v1/auth/logout` - User logout
  - `POST /v1/auth/forgot-password` - Password reset request
  - `POST /v1/auth/reset-password` - Set new password
- **`ADMIN-`**:
  - User management, roles, and permissions
  - Course & lesson creation, video upload, management
  - Order review and transaction management
  - Settings and system configurations
- **`USERS-`**:
  - Customer profile, avatar update, and settings
  - Enrolled courses and progress tracking
  - Order history
- **`Payment`**:
  - Stripe payment intents and checkout sessions
  - Shopify webhook listener endpoints
- **`Notifications`**:
  - Push and in-app notifications listing and read status

---

## 🔑 Authentication Tokens

Protected endpoints require a Sanctum Bearer token:
1. Run the `Login` or `Register` request under the `Auth` folder.
2. Copy the returned `token` from the response.
3. In Bruno, open **Collection Settings** or the request's **Auth** tab, select **Bearer Token**, and paste your token, or set the `auth_token` variable.
