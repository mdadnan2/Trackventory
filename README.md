# 📦 Trackventory — Community Distribution Management System

<div align="center">

**A full-stack inventory and distribution management platform for humanitarian organizations, NGOs, and community initiatives.**

[![Next.js](https://img.shields.io/badge/Next.js-14-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4-000000?logo=express)](https://expressjs.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-8-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Firebase](https://img.shields.io/badge/Firebase-Authentication-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/)

</div>

---

## 🌟 Overview

Trackventory is a full-stack inventory and distribution management platform designed to help NGOs, relief organizations, and community groups manage humanitarian supplies with accountability and transparency.

The platform tracks inventory from the central warehouse to field volunteers and ultimately to beneficiaries. It uses a transaction-ledger approach to record stock movements, supports package-based distribution, and provides reporting capabilities for monitoring inventory and field operations.

Trackventory also includes a mobile-first volunteer experience with workflows for distribution, stock transfers, damage reporting, returns, and offline request queuing.

**Centralized inventory management. Accountable distribution. Transparent operations.**

## ✨ Key Features

### 📖 Ledger-Based Inventory Management

- Records stock movements as inventory transactions.
- Calculates stock from recorded transactions rather than relying on manually maintained stock totals.
- Maintains historical transaction records for traceability.
- Supports warehouse and volunteer-level inventory tracking.
- Provides stock summaries across distribution locations.

### 🔄 Complete Stock Lifecycle

Track inventory through the distribution process:

```text
Central Warehouse
       |
       v
Volunteer Assignment
       |
       v
Field Distribution
       |
       +------> Damage / Loss Reporting
       |
       +------> Return to Central Warehouse
       |
       +------> Volunteer-to-Volunteer Transfer
```

Features include:

- Add stock to the central warehouse.
- Assign inventory to field volunteers.
- Transfer stock between volunteers.
- Record distributions to beneficiaries.
- Report damaged or lost inventory.
- Return unused stock to the central warehouse.

### 📦 Package Management

- Create predefined item bundles, such as family relief kits.
- Configure packages using inventory items and quantities.
- Assign packages to volunteers.
- Record package distributions.
- Calculate package availability from current inventory.
- Maintain package assignment and distribution records.

See the [Package API Documentation](PACKAGE_API_DOCUMENTATION.md) for additional details.

### 👥 User and Role Management

- Firebase Authentication integration.
- Google sign-in support.
- Server-side Firebase ID-token verification.
- Admin and Volunteer roles.
- Backend authorization based on user roles.
- Admin user management operations.

### 📊 Analytics and Reporting

- Central warehouse stock summaries.
- Volunteer-wise stock tracking.
- Campaign distribution reports.
- Distribution history.
- Geographic distribution information.
- Repeat distribution analysis.

### 📱 Mobile Volunteer Experience

The application provides a dedicated mobile-first interface for volunteers on smaller screens.

Volunteer workflows include:

- View assigned inventory and campaigns.
- Record distributions through a guided multi-step flow.
- Report damaged or lost items.
- Transfer stock to other volunteers.
- Return unused stock.
- Review distribution history.
- Queue eligible failed actions for later synchronization.

### 📥 Offline Action Queue

The mobile volunteer experience includes an offline queue for eligible failed operations.

- Stores queued actions in browser local storage.
- Retains the original request payload and timestamp.
- Displays pending synchronization information.
- Supports retry and queue management workflows.

The offline queue is a client-side mechanism; it should not be treated as a guarantee of successful synchronization or exactly-once processing.

---

## 🏗️ System Architecture

The following diagram illustrates the major application components and their relationships.

![Trackventory System Architecture](./docs/trackventory-architecture.png)

### Architecture Overview

| Layer | Responsibilities |
|---|---|
| User Interface | Admin dashboard and mobile volunteer interface |
| Frontend | Next.js, React, responsive components and API integration |
| Authentication | Firebase Client SDK and Firebase Admin SDK |
| API Layer | Express routes, middleware and controllers |
| Business Logic | Inventory, packages, stock assignments, distributions and reports |
| Database | MongoDB collections managed through Mongoose |
| Validation | Zod-based request validation |

### Request Flow

1. An admin or volunteer interacts with the frontend.
2. Firebase authentication provides an identity token.
3. The frontend sends API requests with the authentication token.
4. Backend middleware verifies the Firebase ID token.
5. The backend loads the corresponding user and validates their role.
6. Request data is validated before business operations are executed.
7. Services process inventory and distribution operations.
8. MongoDB stores the resulting records and transaction history.
9. The frontend displays the updated information.

---

## 🛠️ Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| Next.js 14 | React application framework |
| React 18 | UI development |
| TypeScript 5 | Static typing |
| Tailwind CSS 3 | Styling and responsive layouts |
| Firebase 10 | Client authentication |
| Axios | HTTP requests and API integration |
| Recharts | Data visualization |
| Framer Motion | UI animations |
| Lucide React | Icons |
| UUID | Unique identifiers |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js 4 | REST API framework |
| TypeScript 5 | Backend development |
| MongoDB | NoSQL database |
| Mongoose 8 | MongoDB object modeling |
| Firebase Admin SDK 12 | Server-side token verification |
| Zod 3 | Request and data validation |
| CORS | Cross-origin request handling |
| dotenv | Environment configuration |

---

## 📁 Project Structure

The repository is organized into separate frontend and backend applications, with supporting technical documentation.

```text
Trackventory/
│
├── backend/
│   ├── src/
│   │   ├── modules/
│   │   │   ├── auth/
│   │   │   ├── users/
│   │   │   ├── items/
│   │   │   ├── packages/
│   │   │   ├── stock/
│   │   │   ├── distribution/
│   │   │   ├── campaigns/
│   │   │   └── reports/
│   │   ├── middleware/
│   │   ├── database/
│   │   ├── utils/
│   │   └── app.ts
│   ├── .env.example
│   └── package.json
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── services/
│   ├── hooks/
│   ├── public/
│   ├── .env.local.example
│   └── package.json
│
├── docs/
│   └── trackventory-architecture.png
│
├── ARCHITECTURE.md
├── API_DOCUMENTATION.md
├── PACKAGE_API_DOCUMENTATION.md
├── MOBILE_VOLUNTEER_INDEX.md
├── MOBILE_VOLUNTEER_COMPLETE.md
├── MOBILE_VOLUNTEER_QUICK_REF.md
├── MOBILE_VOLUNTEER_VISUAL_GUIDE.md
├── MOBILE_VOLUNTEER_TESTING.md
└── README.md
```

*The tree above is a high-level overview. Refer to the repository for the complete source layout and additional implementation documents.*

---

## 🚀 Getting Started

### Prerequisites

Install the following before starting development:

- Node.js 18 or later.
- npm.
- MongoDB 6 or later, locally or through MongoDB Atlas.
- A Firebase project with Google Authentication configured.

### 1. Clone the Repository

```bash
git clone https://github.com/mdadnan2/Trackventory.git

cd Trackventory
```

### 2. Backend Setup

Navigate to the backend:

```bash
cd backend
npm install
```

Create a `.env` file using `.env.example` as a reference.

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/trackventory

FIREBASE_PROJECT_ID=your-project-id
FIREBASE_CLIENT_EMAIL=your-client-email
FIREBASE_PRIVATE_KEY="your-private-key"

NODE_ENV=development
```

Configure the values using your MongoDB connection and Firebase service-account credentials.

Start the backend development server:

```bash
npm run dev
```

The backend runs on:

```text
http://localhost:5000
```

### 3. Frontend Setup

Open another terminal from the repository root:

```bash
cd frontend
npm install
```

Create `.env.local` using `.env.local.example` as a reference.

```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api

NEXT_PUBLIC_FIREBASE_API_KEY=your-api-key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your-auth-domain
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your-project-id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your-storage-bucket
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your-sender-id
NEXT_PUBLIC_FIREBASE_APP_ID=your-app-id
```

Start the frontend:

```bash
npm run dev
```

Open the application:

```text
http://localhost:3000
```

### 4. Run Both Applications

Use two terminal windows:

| Application | Command | Local URL |
|---|---|---|
| Backend | `cd backend && npm run dev` | `http://localhost:5000` |
| Frontend | `cd frontend && npm run dev` | `http://localhost:3000` |

---

## 🔐 Environment Configuration

### Backend Environment Variables

| Variable | Description |
|---|---|
| `PORT` | Express server port |
| `MONGODB_URI` | MongoDB connection string |
| `FIREBASE_PROJECT_ID` | Firebase project identifier |
| `FIREBASE_CLIENT_EMAIL` | Firebase service-account email |
| `FIREBASE_PRIVATE_KEY` | Firebase service-account private key |
| `NODE_ENV` | Application environment |

### Frontend Environment Variables

| Variable | Description |
|---|---|
| `NEXT_PUBLIC_API_URL` | Backend API base URL |
| `NEXT_PUBLIC_FIREBASE_API_KEY` | Firebase web API key |
| `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN` | Firebase authentication domain |
| `NEXT_PUBLIC_FIREBASE_PROJECT_ID` | Firebase project identifier |
| `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET` | Firebase storage bucket |
| `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID` | Firebase messaging sender ID |
| `NEXT_PUBLIC_FIREBASE_APP_ID` | Firebase application identifier |

**Security:** Never commit `.env`, `.env.local`, Firebase service-account private keys, or other secrets to the repository. Frontend variables prefixed with `NEXT_PUBLIC_` are exposed to the browser and must not contain private credentials.

---

## 📜 Core Business Rules

Trackventory follows several important inventory-management principles.

### 1. Stock Is Derived from Transactions

Stock balances are calculated from inventory movement records rather than treated as an independent manually editable quantity.

### 2. Transaction History Is Preserved

Inventory transactions provide a traceable record of stock movement. Normal business workflows should not erase historical transactions to correct balances.

### 3. Multi-Step Operations Require Consistency

Operations involving multiple inventory records should preserve consistency through appropriate database transaction handling.

### 4. Duplicate Requests Must Be Handled Carefully

Request identifiers and idempotency mechanisms help prevent duplicate processing where supported by the relevant operation.

### 5. Backend Is the Source of Truth

The backend validates request data, checks user permissions, and applies inventory business rules. Frontend validation is not a substitute for server-side validation.

---

## 📦 Inventory and Distribution Workflows

### Central Warehouse Stock

Administrators can add inventory to the central warehouse.

```text
STOCK_IN
   |
   v
Central Warehouse Inventory
```

### Volunteer Stock Assignment

Administrators assign available inventory to volunteers.

```text
Central Warehouse
       |
       | ISSUE_TO_VOLUNTEER
       v
Volunteer Inventory
```

### Field Distribution

Volunteers record the distribution of inventory to beneficiaries.

```text
Volunteer Inventory
       |
       | DISTRIBUTION
       v
Beneficiary
```

Distribution records can include campaign and geographic information.

### Stock Return

Unused inventory can be returned to the central warehouse.

```text
Volunteer Inventory
       |
       | RETURN_TO_CENTRAL
       v
Central Warehouse
```

### Volunteer Transfer

Inventory can be transferred between volunteers for field-level resource rebalancing.

```text
Volunteer A
    |
    | VOLUNTEER_TRANSFER
    v
Volunteer B
```

### Damage and Loss Reporting

Volunteers can report inventory that has been damaged or lost. These events are represented in the inventory workflow and reflected in stock calculations.

---

## 💻 API Documentation

The backend exposes REST endpoints under:

```text
/api
```

The following is a high-level reference. For request payloads, response formats, validation requirements, and detailed examples, see the [API Documentation](API_DOCUMENTATION.md).

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/login` | Google authentication login |

### User Management

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `POST` | `/api/users` | Create a user | Admin |
| `GET` | `/api/users` | List users | Admin |
| `PATCH` | `/api/users/:id` | Update user details | Admin |

### Item Management

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `POST` | `/api/items` | Create an inventory item | Admin |
| `GET` | `/api/items` | List inventory items | All authenticated roles |
| `PATCH` | `/api/items/:id` | Update item details | Admin |

### Package Management

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `POST` | `/api/packages` | Create a package | Admin |
| `GET` | `/api/packages` | List packages | All authenticated roles |
| `GET` | `/api/packages/:id` | Get package details | All authenticated roles |
| `GET` | `/api/packages/:id/stock-summary` | Get package availability | All authenticated roles |
| `PATCH` | `/api/packages/:id` | Update a package | Admin |
| `DELETE` | `/api/packages/:id` | Delete a package | Admin |
| `POST` | `/api/packages/assign` | Assign a package to a volunteer | Admin |
| `POST` | `/api/packages/distribute` | Distribute a package | Authorized user |

### Stock Management

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `GET` | `/api/stock/central` | Get central warehouse stock | Authorized user |
| `GET` | `/api/stock/volunteer/:id` | Get volunteer stock | Authorized user |
| `POST` | `/api/stock/add` | Add central warehouse stock | Admin |
| `POST` | `/api/stock/assign` | Assign stock to a volunteer | Admin |
| `POST` | `/api/stock/return` | Return stock to the warehouse | Authorized user |
| `POST` | `/api/stock/transfer` | Transfer stock between volunteers | Authorized user |

### Distribution Operations

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/distribution` | Record a field distribution |
| `POST` | `/api/distribution/damage` | Report damaged inventory |
| `GET` | `/api/distribution` | List distributions with filters |

### Analytics and Reports

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/reports/stock-summary` | Current stock across locations |
| `GET` | `/api/reports/volunteer-stock` | Volunteer-wise stock summary |
| `GET` | `/api/reports/campaign-distribution` | Campaign distribution metrics |
| `GET` | `/api/reports/repeat-distribution` | Repeat distribution analysis |

---

## 🗂️ Database Architecture

Trackventory uses MongoDB with Mongoose to manage application data.

### Main Collections

| Collection | Purpose |
|---|---|
| `users` | User accounts, Firebase identity and roles |
| `items` | Inventory item catalog |
| `packages` | Predefined item bundles |
| `package_assignments` | Package assignment records |
| `package_distributions` | Package distribution records |
| `cities` | Geographic master data |
| `campaigns` | Campaign information |
| `inventory_transactions` | Inventory movement ledger |
| `volunteer_stock_assignments` | Volunteer stock assignment records |
| `distributions` | Beneficiary distribution records |

### Inventory Transaction Types

| Transaction Type | Purpose |
|---|---|
| `STOCK_IN` | Add inventory to the central warehouse |
| `ISSUE_TO_VOLUNTEER` | Assign inventory to a volunteer |
| `DISTRIBUTION` | Record inventory distributed to beneficiaries |
| `DAMAGE` | Record damaged inventory |
| `LOSS` | Record lost inventory |
| `RETURN_TO_CENTRAL` | Return inventory to the central warehouse |
| `VOLUNTEER_TRANSFER` | Transfer inventory between volunteers |

The inventory ledger is central to the stock-accountability workflow. Refer to `ARCHITECTURE.md` and `API_DOCUMENTATION.md` for further implementation details.

---

## 🔒 Security

Trackventory uses multiple layers of application security.

- **Firebase Authentication:** Client-side authentication using Firebase.
- **Firebase ID-token verification:** The backend verifies incoming identity tokens through Firebase Admin SDK.
- **Role-based authorization:** Backend user roles determine access to protected operations.
- **Server-side validation:** Zod schemas validate incoming request data.
- **Protected API routes:** Authentication and authorization middleware protect restricted operations.
- **Environment-based secrets:** Firebase service-account credentials and database configuration are supplied through environment variables.
- **Backend business rules:** Inventory operations and permissions are enforced on the server rather than trusted to the frontend.

MongoDB and Mongoose are used for database access; SQL-specific security claims are not applicable to this stack.

---

## 📱 Mobile Volunteer Interface

Trackventory includes a dedicated mobile-first experience for field volunteers.

On smaller screens, volunteer users receive a mobile interface, while administrators use the dashboard layout.

### Mobile Navigation

The mobile volunteer interface provides five main navigation areas:

| Screen | Purpose |
|---|---|
| Home | Dashboard, stock overview and quick actions |
| Distribute | Guided beneficiary distribution workflow |
| Stock | View and manage assigned inventory |
| History | Review past distribution activity |
| More | Profile, settings and additional actions |

### Guided Distribution Workflow

The distribution interface uses a multi-step process:

1. Select a campaign, when applicable.
2. Select inventory items and quantities.
3. Enter distribution location details.
4. Specify beneficiary count.
5. Review and confirm the distribution.

### Volunteer Stock Actions

Volunteers can access actions for assigned inventory:

- Transfer stock to another volunteer.
- Report damaged inventory.
- Report lost inventory.
- Return unused inventory.
- Review their distribution history.

### Offline Queue

Eligible failed requests can be queued locally for retry. Pending actions are displayed in the interface so volunteers can see that synchronization is still required.

### Mobile Documentation

The repository contains detailed guides for the volunteer interface:

| Document | Description |
|---|---|
| [Mobile Volunteer Index](MOBILE_VOLUNTEER_INDEX.md) | Overview and documentation entry point |
| [Complete Implementation Guide](MOBILE_VOLUNTEER_COMPLETE.md) | Detailed implementation documentation |
| [Quick Reference](MOBILE_VOLUNTEER_QUICK_REF.md) | Code snippets and component patterns |
| [Visual Flow Guide](MOBILE_VOLUNTEER_VISUAL_GUIDE.md) | UI flows and design guidance |
| [Testing Guide](MOBILE_VOLUNTEER_TESTING.md) | Functional and responsive testing guidance |

---

## 📚 Additional Documentation

The repository includes supporting technical documents:

| Document | Description |
|---|---|
| [System Architecture](ARCHITECTURE.md) | Application architecture and component relationships |
| [API Documentation](API_DOCUMENTATION.md) | API endpoints and request details |
| [Package API Documentation](PACKAGE_API_DOCUMENTATION.md) | Package management API reference |
| [Assignment Consolidation](ASSIGNMENT_CONSOLIDATION.md) | Stock assignment implementation notes |
| [Component Showcase](COMPONENT_SHOWCASE.md) | UI component documentation |
| [Dashboard Comparison](DASHBOARD_COMPARISON.md) | Dashboard design and implementation comparison |

Additional implementation and deployment notes are available in the repository root.

---

## 🛣️ Roadmap

### Completed Areas

- [x] Core inventory and distribution workflows
- [x] Package management
- [x] Volunteer stock assignment
- [x] Volunteer-to-volunteer stock transfer
- [x] Mobile volunteer interface
- [x] Client-side offline action queue

### Planned Improvements

- [ ] Barcode and QR code scanning
- [ ] Multi-language support
- [ ] PDF and Excel report exports
- [ ] SMS and push notifications
- [ ] Progressive Web App capabilities
- [ ] Background synchronization improvements
- [ ] GPS-assisted distribution location capture
- [ ] Enhanced distribution analytics

---

## 🤝 Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Commit your changes:

   ```bash
   git commit -m "feat: describe your change"
   ```

4. Push your branch:

   ```bash
   git push origin feature/your-feature
   ```

5. Open a Pull Request with a description of your changes.

---

## 👨‍💻 Author

**Mohammad Adnan**

Full-Stack Developer | Node.js | React | Next.js | TypeScript | MongoDB

- **GitHub:** [mdadnan2](https://github.com/mdadnan2)
- **LinkedIn:** [mohammadadnan01](https://www.linkedin.com/in/mohammadadnan01/)
- **Portfolio:** [www.mdadnan.site](https://www.mdadnan.site/)

---

<div align="center">

**Built with ❤️ for field volunteers and communities making a difference.**

</div>
