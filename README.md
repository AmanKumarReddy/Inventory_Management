# Cloud-Based Inventory Management System (CBIMS)

> **Software Engineering Academic Project Specification & Architecture Report**

## 1. Project Overview
The **Cloud-Based Inventory Management System (CBIMS)** is an enterprise-grade, multi-tenant web application designed to centralize and automate warehouse inventory tracking, procurement lifecycles, customer fulfillment, and inter-facility stock transfers. Built on a cloud architecture, it provides a single, real-time source of truth across multiple regional distribution hubs while enforcing role-based permissions and maintaining financial and transactional accuracy.

---

## 2. Problem Statement
Traditional supply chain and inventory operations often rely on physical ledgers, isolated desktop spreadsheets, and disconnected tools across facilities, leading to:
- **Data Duplication & Record Loss:** Conflicting figures, overwritten data, and lack of a consolidated record across independent spreadsheets.
- **Overselling & Inventory Misallocation:** Unsynchronized stock updates causing double-booking and delayed order fulfillment.
- **Unplanned Stockouts:** Lack of automated low-threshold warnings when critical stock runs out.
- **Receiving Discrepancies:** Inbound deliveries accepted without immediate digital verification against purchase orders.
- **In-Transit Visibility Gaps:** Limited real-time custody tracking when moving stock between regional facilities.
- **Inaccurate Valuation Reports:** Manual asset valuation calculations (such as First-In, First-Out / FIFO) prone to arithmetic errors.
- **Lack of Accountability:** Missing records of who performed quantity adjustments or authorized stock updates.

---

## 3. Proposed Solution & Key Modules
- **Product Catalog Master:** Manages product definitions, SKUs, barcode references, categories, unit pricing, and baseline safety thresholds.
- **Multi-Warehouse Operations:** Tracks physical storage facilities, capacity utilization, site managers, and consolidated regional summaries.
- **Real-Time Stock Tracking:** Monitors quantities across **On-Hand**, **Reserved**, and **Available** states, and logs physical cycle count adjustments and discrepancies.
- **Supplier Directory:** Maintains vendor records, commercial contacts, payment terms, and supplier statuses.
- **Purchase Order Lifecycle:** Manages procurement from draft creation to dock inspection before crediting stock balances.
- **Sales Order Fulfillment:** Validates availability, confirms orders, reserves stock automatically, and handles picking, packing, and dispatch.
- **Inter-Facility Transfers:** Enforces a two-step dispatch and receipt confirmation workflow between warehouses.
- **Analytics & Reporting:** Generates FIFO stock valuations, movement histories, replenishment reports, and data exports.
- **Role-Based Access Control (RBAC):** Enforces explicit permissions across system roles.
- **Immutable Audit Trail:** Logs user identity, timestamps, actions taken, prior/new states, and originating IP addresses for compliance.

---

## 4. System Architecture
CBIMS follows a three-tier cloud application design:
1. **Client Layer (Web Application):** Built with React, TypeScript, Tailwind CSS, and Recharts for dashboards, analytics, reports, and warehouse workflows.
   - *Communicates via HTTPS / RESTful API*
2. **Application Server Layer (API Engine):** Built on a modular Go / Node.js backend with stateless JWT authentication, permission evaluation, state transitions, and mathematical validation rules (preventing negative stock balances and ensuring reserved stock does not exceed on-hand stock).
   - *Communicates via SQL Database Queries & Transaction Management*
3. **Cloud Database Storage Layer:** Normalized PostgreSQL relational database enforcing data integrity, multi-tenant isolation, and historical movement logging.

---

## 5. Suggested Technology Stack
| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend UI** | React, TypeScript, Vite | Interactive single-page web app with type-safe inputs |
| **Styling & Layout** | Tailwind CSS | Clean, enterprise-styled responsive UI layout |
| **Data Visualization** | Recharts | Interactive charts for inventory levels and facility utilization |
| **Backend Engine** | Go / Node.js | RESTful API endpoints and transactional business logic |
| **Database** | PostgreSQL | Structured relational storage with integrity constraints |
| **Authentication** | Stateless JWT Tokens | Session management and role-based access control |
| **Deployment** | Docker & Cloud Hosting | Standardized containerized cloud deployment |

---

## 6. User Roles & Responsibilities
- **Super Administrator:** Oversees multi-tenant settings, user roles, system diagnostics, immutable audit logs, facility creation, supplier onboarding, and organization configuration.
- **Administrator:** Configures facility records, onboards suppliers, manages local staff directories, and approves high-value procurement transactions.
- **Inventory Manager:** Oversees the product catalog, sets minimum reorder levels, submits purchase orders, reviews stock valuations, and exports reports.
- **Warehouse Manager:** Directs routine cycle counts, approves stock balance adjustments, authorizes inter-facility transfers, and monitors facility capacity.
- **Warehouse Staff:** Verifies incoming shipments at loading docks against purchase orders, picks/packs customer orders, confirms outbound dispatches, and receives inbound transfers.
- **Auditor / Viewer:** Read-only access to dashboards, valuation breakdowns, movement ledgers, and audit logs for compliance verification.

---

## 7. Core Database Entities
- **Organization:** `Organization ID` (PK), Name, Web Slug, Base Currency, Local Timezone, Creation Timestamp
- **User Account:** `User ID` (PK), `Organization ID` (FK), `Assigned Warehouse ID` (FK), Email, Password Hash, Full Name, System Role, Account Status
- **Warehouse
