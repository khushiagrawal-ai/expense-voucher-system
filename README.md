
# 💼 Expense Voucher Management System

A full-stack web application designed to digitize and streamline employee expense voucher management—from voucher creation and digital signatures to director approvals and financial review.

The system provides a structured, role-based workflow for managing expense submissions, approvals, and accounting oversight while maintaining transparency, accountability, and audit integrity.


## 🎥 Demo

[▶️ Watch the Project Demo] (https://github.com/user-attachments/assets/e92bd78a-a905-4bac-b7ef-a9fa4b5e1c92)


## ✨ Features

The application implements Role-Based Access Control (RBAC) with three distinct user roles, each having specific permissions and workflows.

### 👤 Employee

- **Create Vouchers:** Create expense vouchers and save them as drafts.
- **Edit Drafts:** Modify or delete vouchers while they remain in draft status.
- **Digital Signature:** Upload a signature image before submitting a voucher.
- **Submit for Approval:** Submit signed vouchers to the director for review.
- **Status Tracking:** Track voucher status throughout the approval lifecycle.
- **Data Isolation:** Access only personal expense vouchers.

### 👨‍💼 Director

- **Approval Dashboard:** View vouchers awaiting approval.
- **Signature Management:** Upload and manage a pre-saved digital signature.
- **Approve Vouchers:** Approve submitted vouchers with a digital signature and timestamp.
- **Reject Vouchers:** Reject submissions with a mandatory rejection reason.
- **Organization-Wide Access:** Review employee voucher submissions across departments.

### 📊 Accounts Team

- **Audit & Review:** Read-only access to company-wide expense records.
- **Advanced Filtering:** Filter vouchers by status, category, date range, amount, or keyword.
- **Financial Analytics:** View expenditure metrics, pending amounts, and voucher distributions.
- **Signature Verification:** Inspect employee and director signatures.
- **Financial Oversight:** Review expense records without modifying approval decisions.


## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React, React Hooks, Context API |
| Styling | Tailwind CSS |
| Routing | React Router v6 |
| Backend | Node.js, Express.js |
| Database | MySQL |
| ORM | Sequelize |
| Authentication | JWT |
| Password Security | bcryptjs |
| File Uploads | Multer |
| Charts | Recharts |
| Notifications | React Hot Toast |
| API Communication | REST APIs |


## 🏗️ Architecture

The application follows a client-server architecture.

- **Frontend:** React-based interface with role-specific dashboards and protected routes.
- **Backend:** Express REST API handling authentication, voucher management, approvals and analytics.
- **Database:** MySQL database managed using Sequelize ORM.
- **Authentication:** JWT-based authentication and authorization.
- **File Storage:** Local filesystem storage for signature images.


## 🚀 Getting Started

Follow these instructions to set up and run the project locally.

### Prerequisites

Ensure the following are installed:

- Node.js v16 or higher
- npm v8 or higher
- MySQL 5.7+ or MySQL 8.0+
- Git


## 📥 Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/khushiagrawal-ai/expense-voucher-system.git
cd expense-voucher-system
```

### Step 2: Create the Database

Open MySQL Workbench, phpMyAdmin, or MySQL CLI and execute:

```sql
CREATE DATABASE expense_voucher_db;
```

Alternatively, import the provided `backend/schema.sql` file.

### Step 3: Configure the Backend

Navigate to the backend directory:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

Create the environment file:

```bash
cp .env.example .env
```

Configure your `.env` file:

```env
PORT=5000

DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password_here
DB_NAME=expense_voucher_db

JWT_SECRET=your_jwt_secret_key
JWT_EXPIRE=7d
```

### Step 4: Seed Demo Users

Run the seed script to create the demo accounts:

```bash
npm run seed
```

### Step 5: Start the Backend

```bash
npm run dev
```

The backend server will run at:

```text
http://localhost:5000
```

### Step 6: Configure and Start the Frontend

Open a new terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the frontend development server:

```bash
npm start
```

The frontend application will launch at:

```text
http://localhost:3000
```

---

## 🗄️ Database Design

The application uses a relational database consisting primarily of two entities: `Users` and `Vouchers`.

### Entity Relationship Overview

```text
+----------------------+           +----------------------+
|        Users         | 1       *|       Vouchers       |
+----------------------+-----------+----------------------+
| id (PK)              |           | id (PK)              |
| name                  |           | voucherNumber (UNQ)  |
| email (UNQ)           |           | employeeId (FK)      |
| password (HASHED)     |           | directorId (FK)      |
| role                  |           | title                |
| department             |           | description          |
| signature              |           | amount               |
| isActive               |           | category             |
| createdAt              |           | status               |
| updatedAt              |           | employeeSignature    |
+----------------------+           | directorSignature    |
                                   | rejectionReason       |
                                   | approvalDate         |
                                   | createdAt            |
                                   | updatedAt            |
                                   +----------------------+
```

### Users Table

Stores authentication and profile details for employees, directors, and accounts personnel.

| Field | Description |
|---|---|
| `id` | Unique user identifier |
| `name` | User's full name |
| `email` | Unique login email |
| `password` | bcrypt-hashed password |
| `role` | Employee, Director, or Accounts |
| `department` | User's department |
| `signature` | Stored signature path |
| `isActive` | Account status |
| `createdAt` | Creation timestamp |
| `updatedAt` | Last update timestamp |

### Vouchers Table

Stores expense information, approval status, signatures and workflow details.

| Field | Description |
|---|---|
| `id` | Unique voucher identifier |
| `voucherNumber` | Automatically generated voucher number |
| `title` | Expense title |
| `description` | Expense justification/details |
| `department` | Department associated with expense |
| `expenseDate` | Date of expense |
| `amount` | Expense amount in INR |
| `category` | Expense category |
| `status` | Draft, Submitted, Approved, or Rejected |
| `employeeSignature` | Employee signature file path |
| `directorSignature` | Director signature file path |
| `rejectionReason` | Rejection explanation |
| `approvalDate` | Approval/rejection timestamp |
| `employeeId` | Employee foreign key |
| `directorId` | Director foreign key |
| `createdAt` | Creation timestamp |
| `updatedAt` | Last update timestamp |

### Relationships

- **Employee → Vouchers:** A user can create multiple expense vouchers.
- **Director → Approvals:** A director can review and approve or reject multiple vouchers.
- **Voucher → Employee:** Every voucher is associated with its author.
- **Voucher → Director:** Approved or rejected vouchers may reference the reviewing director.

---

## 🔄 Voucher Workflow

```text
Create Voucher
      |
      v
Save as Draft
      |
      v
Upload Employee Signature
      |
      v
Submit for Approval
      |
      v
Director Review
      |
      +-------------------+
      |                   |
      v                   v
   Approved             Rejected
      |                   |
      v                   v
Accounts Review      Rejection Reason
```

### Voucher Statuses

| Status | Description |
|---|---|
| `draft` | Voucher created but not submitted |
| `submitted` | Submitted for director approval |
| `approved` | Approved by the director |
| `rejected` | Rejected by the director |

---

## 🔌 API Documentation

All API endpoints are prefixed with `/api`.

Protected routes require authentication using:

```http
Authorization: Bearer <token>
```

### Authentication APIs

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Register a user |
| POST | `/api/auth/login` | Public | Authenticate and obtain JWT |
| GET | `/api/auth/me` | Authenticated | Retrieve current user profile |

### Voucher APIs

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/vouchers` | Authenticated | List vouchers based on role |
| GET | `/api/vouchers/:id` | Authenticated | Retrieve a voucher |
| POST | `/api/vouchers` | Employee | Create a draft voucher |
| PUT | `/api/vouchers/:id` | Author | Update a draft voucher |
| DELETE | `/api/vouchers/:id` | Author | Delete a draft voucher |
| POST | `/api/vouchers/:id/signature` | Author | Upload employee signature |
| POST | `/api/vouchers/:id/submit` | Author | Submit voucher for approval |
| POST | `/api/vouchers/director/signature` | Director | Upload director signature |
| POST | `/api/vouchers/:id/approve` | Director | Approve voucher |
| POST | `/api/vouchers/:id/reject` | Director | Reject voucher |
| GET | `/api/vouchers/dashboard` | Authenticated | Retrieve dashboard analytics |

### Voucher Filtering

The voucher listing endpoint supports:

| Parameter | Description |
|---|---|
| `status` | Filter by voucher status |
| `category` | Filter by expense category |
| `startDate` | Start of date range |
| `endDate` | End of date range |
| `minAmount` | Minimum expense amount |
| `maxAmount` | Maximum expense amount |
| `search` | Search title or voucher number |
| `limit` | Limit recent voucher results |

### Example: Create Voucher

**Endpoint**

```http
POST /api/vouchers
```

**Request Body**

```json
{
  "title": "Client Lunch Meeting",
  "description": "Lunch meeting with prospective client",
  "department": "Sales",
  "expenseDate": "2026-09-03",
  "amount": 1450.00,
  "category": "Meals"
}
```

### Example: Reject Voucher

**Endpoint**

```http
POST /api/vouchers/:id/reject
```

**Request Body**

```json
{
  "rejectionReason": "Missing itemized tax receipts for meal expense"
}
```

### Dashboard Analytics

**Endpoint**

```http
GET /api/vouchers/dashboard
```

Returns aggregated voucher statistics, including:

- Total vouchers
- Draft vouchers
- Submitted vouchers
- Approved vouchers
- Rejected vouchers
- Total expenditure
- Pending approvals
- Pending amount

---

## 🔐 Security & Validation

- JWT-based authentication.
- Password hashing using bcryptjs.
- Role-based access control.
- Protected frontend routes.
- Employee data isolation.
- Draft-only editing and deletion.
- Signature upload validation.
- Mandatory employee signature before submission.
- Mandatory rejection reason for rejected vouchers.
- Approval workflow integrity.

---

## 📌 Assumptions & Design Decisions

- **Voucher Lifecycle:** Submitted vouchers cannot be modified by employees unless they are rejected or returned to draft. Approved and rejected decisions are treated as final.
- **Signature Prerequisite:** Employees must upload a digital signature before submitting vouchers.
- **Single-Director Approval:** Any user assigned the director role can approve or reject a submitted voucher. Multi-level approval workflows are outside the scope of this version.
- **Pre-Saved Director Signature:** Directors can save a signature once and use it during approvals.
- **Accounts Role:** Accounts personnel have comprehensive read-only access to voucher records and analytics.
- **Voucher Numbering:** Voucher numbers follow an automated yearly sequential format: `VOUCH-YYYY-####`.
- **Media Storage:** Signature images are validated and stored locally under `/uploads/signatures/`.
- **Currency:** All monetary amounts are represented in Indian Rupees (INR ₹), with two-decimal precision.

---

## 👥 Demo Credentials

The following seeded demo accounts can be used to explore the application.

| Role | Email | Password | Access |
|---|---|---|---|
| Employee | `employee@demo.com` | `password123` | Create, edit, sign and submit own vouchers |
| Director | `director@demo.com` | `password123` | Manage signature, approve/reject vouchers |
| Accounts | `accounts@demo.com` | `password123` | Audit, search, filters and analytics |

> ⚠️ These credentials are intended for local demonstration only. Do not use them in production.

---

## 📁 Project Structure

```text
expense-voucher-system/
├── .env.example
├── .gitignore
├── README.md
│
├── backend/
│   ├── .env.example
│   ├── package.json
│   ├── schema.sql
│   ├── seed.js
│   ├── server.js
│   ├── uploads/
│   │   └── signatures/
│   └── src/
│       ├── config/
│       ├── controllers/
│       ├── middleware/
│       ├── models/
│       ├── routes/
│       └── utils/
│
└── frontend/
    ├── package.json
    ├── tailwind.config.js
    ├── public/
    └── src/
        ├── App.js
        ├── index.css
        ├── index.js
        ├── components/
        ├── context/
        ├── pages/
        └── services/
```

---

## 🚀 Future Improvements

- Cloud-based signature storage.
- Email notifications for approvals and rejections.
- Multi-level approval workflows.
- Export reports to PDF and Excel.
- Advanced financial analytics.
- Deployment to a cloud hosting platform.
- Audit logging and activity tracking.

---

## 🤝 Contributing

Contributions, suggestions and feedback are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push to your branch.
5. Open a Pull Request.

---

## 📄 License

This project is available under the MIT License.

---

<p align="center">
  <i>Digitizing expense management through structured workflows, accountability and automation.</i>
</p>
