# 🌱 HarvestRoute – Smart Agricultural Supply Chain Platform

**An Integrated Digital Solution for Modern Agriculture**

## 📖 About HarvestRoute

**HarvestRoute** is a full-stack agricultural management system built to simplify and improve the way agricultural products move from farms to consumers. The platform provides a centralized environment where farmers, buyers, and administrators can interact efficiently.

By combining intelligent analytics, digital transactions, and optimized logistics, HarvestRoute aims to create a more transparent, reliable, and efficient agricultural ecosystem.

### 🎯 Project Objectives

Agricultural supply chains often face challenges such as inconsistent pricing, communication gaps, inefficient transportation, and manual record management.

HarvestRoute addresses these challenges through:

- **Digital Marketplace:** Establishing a direct connection between farmers and buyers through a centralized platform.
- **Smart Logistics Management:** Improving product collection and distribution through route planning and geographical zone management.
- **Fair Price Management:** Providing transparent pricing based on agricultural zones and daily market rates.
- **Secure User Verification:** Implementing registration validation and approval workflows to maintain platform reliability.
- **Intelligent Decision Support:** Using AI-powered analytics to generate insights into business performance and agricultural trends.

---

## ✨ Platform Features

### 👨‍💼 Administrator Dashboard

A centralized workspace for managing and monitoring agricultural operations.

- **Analytics & Reporting:** Interactive dashboards with AI-generated insights using Google Gemini.
- **Account Administration:** Review, approve, reject, and manage farmer and buyer accounts.
- **Route & Zone Management:** Organize collection points, delivery locations, and transportation routes.
- **Financial Operations:** Generate digital invoices and monitor payment records.
- **Product & Pricing Control:** Maintain vegetable information, product availability, and daily price updates.

### 👨‍🌾 Farmer Dashboard

A dedicated interface that helps farmers manage their agricultural activities.

- **Quick Registration:** User-friendly registration process with mobile-responsive interfaces.
- **Collection Notifications:** Receive WhatsApp notifications regarding produce collection through Twilio.
- **Price Information:** Access updated agricultural product prices.
- **Payment Records:** Monitor transaction details and payment history.

### 🛒 Buyer Dashboard

A procurement management interface designed to simplify purchasing and delivery operations.

- **Order Tracking:** Monitor placed orders and their current fulfillment status.
- **Delivery Management:** Access delivery information and planned transportation routes.
- **Invoice Access:** View and download digitally generated invoices.
- **Order History:** Review previous purchases and transaction information.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, Vite, Tailwind CSS, Lucide Icons |
| Backend | Node.js, Express.js |
| Database | PostgreSQL |
| ORM | Prisma ORM |
| Authentication | JWT, BCrypt |
| Artificial Intelligence | Google Gemini API |
| Messaging & Notifications | Twilio (WhatsApp/SMS) |
| Containerization | Docker, Docker Compose |

---

## 🚀 Installation & Setup

### Prerequisites

Ensure the following tools are installed:

- Node.js (v18 or later)
- Docker Desktop
- Docker Compose
- Git

### ⚙️ Local Setup

**1. Clone the Repository**

```bash
git clone https://github.com/vishal-j-dev/HarvestRoute.git
cd HarvestRoute
```

**2. Configure Environment Variables**

Create the required `.env` files inside the `backend/` and `frontend/` directories.

Refer to the respective `.env.example` files for the required configuration values.

**3. Start the Application Using Docker**

```bash
docker-compose up --build
```

Once the containers are running, the services will be available at:

| Service | Local URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:5000 |
| PostgreSQL | localhost:5432 |

**4. Manual Installation (Alternative)**

*Backend Configuration*

```bash
cd backend
npm install
npx prisma migrate dev
npm run seed
npm start
```

The seed script initializes the Super Admin account:

- Mobile Number: `9999999999`
- Password: `admin`

*Frontend Configuration*

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```
