🚀 ClaimPilot - Insurance Claim Management System

ClaimPilot is a responsive and modern web application built with Next.js and Tailwind CSS, designed to streamline the management of auto insurance claims. The frontend provides a seamless user experience for Admins and Adjusters, offering real-time claim tracking, secure file uploads, interactive dashboards, and detailed audit trail views.

The frontend communicates with a secure Spring Boot backend that handles authentication, data processing, and business logic.

🧪 Test User Accounts

Admin

• 📧 admin@claimpilot.com - 🔑 admin123

Adjusters

• 📧 adjuster@claimpilot.com — 🔑 adjuster123

⸻

📦 Tech Stack
• Frontend: Next.js 15, Tailwind CSS, TypeScript
• Backend: Spring Boot 3, Java 17, Spring Security, Spring Data JPA
• Database: PostgreSQL
• DevOps: Vercel (Frontend), AWS EC2 (Backend), Nginx, SSL (Let’s Encrypt)

⸻

☁️ Cloud Deployment:

🔹 Frontend (Vercel)

• Deployed at: https://claim-pilot-frontend.vercel.app

🔹 Backend (AWS EC2)

• git clone https://github.com/freeheart110/ClaimPilot.git

• API Base URL: https://claimpilot.duckdns.org/api

• Deployed on: Amazon EC2 instance

🔹 Database (AWS RDS)

• Hosted on: Amazon RDS (PostgreSQL)

⸻

To run the Frontend (Next.js) locally:

Requirements: Node.js 18+

# Clone and navigate

git clone https://github.com/freeheart110/ClaimPilot-Frontend.git

cd ClaimPilot-Frontend

# Install dependencies

npm install

# Create a .env.local file

NEXT_PUBLIC_API_BASE_URL=http://localhost:8080

# Run the app

npm run dev

Open http://localhost:3000 to use the app locally.

# To run the backend Claimpilot locally, see README at:

https://github.com/freeheart110/ClaimPilot

⸻

✨ Key Features

• 📝 Policyholder Access

-- Submit new claims without login

-- Real-time claim tracking without login

• 🔐 Role-Based Access Control

-- Admin: Manage system, assign claims, view audit logs

-- Adjuster: View & update assigned claims

• 📜 Audit Trail

-- Automatically logs all claim changes with timestamps and user info

• ⚖️ Adjuster Assignment

-- Auto-assignment based on workload

-- Manual reassignment by Admin

• ⚙️ REST API with Swagger Docs

-- Accessible via /swagger-ui.html on the backend
