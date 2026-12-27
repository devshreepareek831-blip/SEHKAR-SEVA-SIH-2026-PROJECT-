# 🇮🇳 Sehkar Seva
### Connecting Communities with Trusted Local Service Workers

**Sehkar Seva** is a digital service-booking platform designed to connect customers with skilled local workers such as electricians, plumbers, carpenters, cleaners, painters, drivers and other service professionals.

The platform aims to simplify the process of finding reliable workers, registering skilled professionals and managing service bookings through a single, user-friendly application.

---

## 🚀 Project Overview

In many communities, skilled workers struggle to find consistent employment, while customers face difficulties finding trustworthy service professionals nearby.

Sehkar Seva addresses this gap by providing a digital platform that connects customers and local workers through location-oriented service discovery, worker profiles and a structured booking process.

The platform is designed around three primary user roles:

- **Customer:** Finds and books local service professionals.
- **Worker:** Registers and creates a professional service profile.
- **Admin:** Manages platform operations and worker verification workflows.

---

## ✨ Key Features

### 👤 Customer Module
- Browse different categories of household and professional services.
- Discover registered workers based on selected service categories.
- View worker profiles and professional details.
- Check worker verification status.
- Select a worker and proceed with service booking.
- Choose booking dates and available time slots.
- Select payment preferences.
- View booking tracking interface.
- Access service completion and billing interfaces.

### 👷 Worker Module
- Multi-step worker registration.
- Personal and professional information management.
- Service category selection.
- Experience and location details.
- Worker profile creation.
- Starting service price collection.
- Worker verification workflow.

### 🛡️ Admin Module
- Administrative dashboard.
- Worker management.
- Verification request interface.
- Review and management workflows.

### 📍 Booking & Tracking
- Selected worker information is carried into the booking flow.
- Booking details interface.
- Booking status and service progress interface.
- Map-based tracking prototype.

### 🤖 Additional Platform Capabilities
- AI-oriented forecasting and service-demand planning concepts.
- Emergency service interface concepts.
- Multilingual interface elements.

---

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, TypeScript |
| Frontend Development Server | Vite |
| Backend | Node.js |
| Backend Framework | Express.js |
| Database | PostgreSQL |
| Database Integration | Node PostgreSQL (`pg`) |
| API Communication | REST APIs |
| Version Control | Git & GitHub |

---

## 🏗️ Application Architecture

```text
             CUSTOMER / WORKER / ADMIN
                       |
                       |
                  FRONTEND
               HTML / CSS / TS
                       |
                       |
                  VITE SERVER
                       |
                       |
                  REST API
                       |
                       |
                NODE.JS + EXPRESS
                       |
                       |
                  POSTGRESQL
                       |
                       |
                 WORKER DATA
```

### How the Application Works

1. A worker registers through the worker registration interface.
2. Worker information is submitted to the backend.
3. Express.js processes the registration request.
4. PostgreSQL stores the worker information.
5. Customers select a service category.
6. The frontend requests matching workers from the backend.
7. The backend retrieves matching workers from PostgreSQL.
8. Customers select a worker and proceed to booking.
9. The application displays booking and tracking interfaces.

---

## 📂 Project Structure

```text
SEHKAR_SEVA/
│
├── backend/
│   ├── server.js
│   ├── db.js
│   ├── package.json
│   └── node_modules/
│
├── src/
│   ├── assets/
│   │
│   ├── pages/
│   │   ├── AvailableWorker.ts
│   │   ├── BookingDetails.ts
│   │   ├── BookingTracking.ts
│   │   ├── FinalBill.ts
│   │   └── WorkerAuth.ts
│   │
│   ├── main.ts
│   └── style.css
│
├── index.html
├── package.json
└── README.md
```

*Note: This is a representative project structure; additional files and modules may exist in the repository.*

---

## ⚙️ Installation & Setup

Follow these instructions to run Sehkar Seva locally.

### Prerequisites

Install the following:

- Node.js
- npm
- PostgreSQL
- Git
- Visual Studio Code (recommended)

### 1. Clone the Repository

```bash
git clone https://github.com/BhavyaSimaiya/SEHKAR_SEVA_-SiH-2026-.git
```

Navigate into the project:

```bash
cd SEHKAR_SEVA_-SiH-2026-
```

### 2. Install Frontend Dependencies

```bash
npm install
```

### 3. Install Backend Dependencies

```bash
cd backend
npm install
```

### 4. Configure PostgreSQL

- Start PostgreSQL.
- Create the project database.
- Configure the database connection in `backend/db.js`.
- Ensure the required worker table and columns are created.

### 5. Start the Backend

From the backend directory:

```bash
node server.js
```

The backend runs at:

```text
http://localhost:5000
```

### 6. Start the Frontend

Open a second terminal in the project root:

```bash
npm run dev
```

On Windows PowerShell, you can also use:

```powershell
npm.cmd run dev
```

The frontend runs at:

```text
http://localhost:5173/
```

Open this URL in your browser to access Sehkar Seva.

---

## 🔗 Backend API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Check backend status |
| GET | `/test-db` | Check database connectivity |
| POST | `/api/workers/register` | Register a new worker |
| GET | `/api/workers` | Retrieve registered workers |
| GET | `/api/workers?service=Carpenter` | Retrieve workers by service category |

### Example Worker Registration Request

```json
{
  "name": "Aman Kumar",
  "phone": "XXXXXXXXXX",
  "age": 25,
  "gender": "male",
  "skill": "Carpenter",
  "experience": "5",
  "address": "Jaipur",
  "city": "Jaipur",
  "pincode": "302001",
  "language": "hi"
}
```

---

## 🔐 Database

Sehkar Seva uses PostgreSQL to store worker registration information.

The worker data model includes fields such as:

- Worker ID
- Name
- Phone
- Age
- Gender
- Skill
- Experience
- Address
- City
- Pincode
- Language
- Verification status
- Starting service price (where configured)

---

## 🎯 Project Objectives

- Bridge the gap between customers and skilled local workers.
- Promote digital accessibility for service professionals.
- Improve the discovery of local service providers.
- Support employment opportunities for skilled workers.
- Simplify service booking and management.
- Encourage transparency through worker profiles and verification workflows.

---

## 🔮 Future Scope

- Real-time GPS-based worker tracking.
- Integrated online payment gateway.
- AI-powered worker recommendations.
- Demand forecasting and service analytics.
- Advanced multilingual support.
- Automated worker verification.
- Customer reviews and ratings.
- Push notifications and real-time booking updates.
- Expanded worker and admin dashboards.

---

## 🏆 Project Information

**Project Name:** Sehkar Seva  
**Event:** Smart India Hackathon (SIH) 2026  
**Project Category:** Software Development  
**Repository:** [GitHub – Sehkar Seva](https://github.com/BhavyaSimaiya/SEHKAR_SEVA_-SiH-2026-)

---

## 👥 Team

Developed by the **Sehkar Seva Team** as part of Smart India Hackathon 2026.

---

## 📄 License

A license has not yet been specified. Please add an appropriate `LICENSE` file before distributing the project.

---

**Sehkar Seva — Empowering Skilled Workers, Simplifying Everyday Services. 🇮🇳**
