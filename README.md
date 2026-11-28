
# 🩸 Blood Bank Management System (Uthiram)

A transactional **Blood Bank Management System** built with **Java 21, Spring Boot 3, Pure JDBC, and MySQL**, offering both a **server-rendered web application (Thymeleaf + Tailwind CSS)** and an **interactive CLI console application**.

It handles donor eligibility checks, serialized blood unit tracking, First-Expiry-First-Out (FEFO) fulfillment, pessimistic row locking, and audit-safe record management.

---

## 📌 Overview

Blood inventory and clinical order fulfillment leave zero margin for cross-match errors or unallocated stock expiration. **Uthiram** enforces donor rest intervals, computes available stock dynamically from active unit records, prioritizes emergency requests, and executes fulfillment inside database transactions.

The system provides two interfaces backed by the same database:
1. **Web Application**: Server-rendered UI built with Thymeleaf, Tailwind CSS, and Lucide icons.
2. **CLI Console Application**: Terminal interface (`com.bloodbank.Main`) supporting 14 operational menu actions.

---

## ✨ Key Features

### 🎛️ 1. Admin Dashboard (`/dashboard`)
- **Operational KPIs**: Counts for non-expired available units, pending requests (with emergency indicators), registered donors, and registered patients.
- **8-Blood-Group Stock Monitor**: Dynamically computed stock levels across `A+`, `A-`, `B+`, `B-`, `AB+`, `AB-`, `O+`, and `O-` with `Good`, `Low`, and `Critical` status indicators.
- **Direct ID Lookup & Management**: Quick lookup for donors and patients by ID (`#D-1` / `#P-1`) with cascade confirmation prompts.
- **Quick Actions**: Shortcuts for donor registration, donation recording, patient registration, and request fulfillment.

### 👥 2. Donor Registry & Eligibility Rules (`/donors`)
- Registers donors with field validation (name, phone number, age, blood group).
- **Age & Rest Interval Checks**: Enforces donor age between **18 and 65 years** and a **90-day minimum interval** between donations.
- **Search & Filtering**: Filter by name, phone number, numeric ID (`#D-1`), or blood group with pagination.
- **Cascade Update & Safe Deletion**: Updating a donor's blood group cascades to unissued, non-expired `AVAILABLE` units. Deleting a donor removes unissued units while unlinking historical issued units (`bu.donation_id = NULL`) so past transfusion logs stay intact.

### 🏥 3. Patient Registry (`/patients`)
- Registers patients and associated hospitals/medical centers.
- **Search**: Look up patients by name, hospital, phone number, or numeric ID (`#P-1`).
- **Cascade Update & Audit Protection**: Updating a patient's blood group cascades to active `PENDING` requests. Patients with transfusion issue history cannot be deleted; only patients with zero issue records can be removed (along with unfulfilled pending requests).

### 🩸 4. Donation Recording & Unit Serialization (`/donations`)
- Records donations across **Whole Blood**, **Plasma**, and **Platelets**.
- Updates the donor's `last_donation_date`.
- Creates serialized `blood_units` records with collection dates and product-based expiry dates.

### 📦 5. Inventory & Dynamic Stock Queries (`/inventory`)
- **Dynamic Aggregation**: Available counts are calculated directly from `blood_units` (`status = 'AVAILABLE' AND expiry_date >= CURRENT_DATE`) rather than cached counters.
- **Available Units View (`/inventory/available`)**: Lists non-expired units with Unit ID, blood group, collection date, expiry date, remaining days, and status.
- **Expiry Filtering**: Units with `expiry_date < CURRENT_DATE` are excluded from active allocation.

### ⚡ 6. Blood Requests & Priority Triage (`/requests`)
- Logs blood requests with required unit count, product type, and priority (**NORMAL**, **URGENT**, **EMERGENCY**).
- **Priority Ordering**: `EMERGENCY` requests surface at the top of request queues with priority badges.

### 🧬 7. Compatibility & FEFO Fulfillment (`/requests/{id}/fulfil`)
- **ABO/Rh Compatibility**: Enforces red cell / whole blood compatibility rules (`O-` universal red cell donor, `AB+` universal red cell recipient, no Rh+ into Rh-).
- **Whole Blood Scope**: Automated fulfillment currently targets **Whole Blood** requests; other component types are restricted here because plasma compatibility follows reverse rules (where AB is the universal plasma donor).
- **FEFO Ordering**: Selects compatible units closest to expiration first to minimize waste.
- **Transactional Locking**: Runs inside a transaction using `SELECT ... FOR UPDATE` on candidate units followed by conditional status updates to prevent concurrent double-issuance.

### 📜 8. Transfusion Issue Log (`/issues`)
- Append-only record of fulfilled allocations including Issue ID, Request ID, Patient Name, Hospital, Blood Unit ID, and Issue Timestamp.

### 📊 9. Reports & CSV Export (`/reports`)
- **Inventory Report (`/reports/inventory`)**: Stock summary, available vs. expired counts, and CSV download.
- **Emergency Report (`/reports/emergency`)**: Emergency request turnaround metrics, fulfillment rates, and CSV download.

---

## 🛠️ Tech Stack

| Layer / Tool | Role |
| :--- | :--- |
| **Java 21 (LTS)** | Application runtime and language features (records, text blocks, switch expressions) |
| **Spring Boot 3.3.5** | Web MVC controllers, dependency injection, and HTTP routing |
| **Spring Security 6** | Authentication, BCrypt password hashing, 30-minute session timeout, and CSRF protection |
| **Pure JDBC (`java.sql`)** | Parameterized SQL queries without an ORM |
| **HikariCP** | JDBC connection pooling and leak detection |
| **MySQL 8.x** | Relational database |
| **Thymeleaf 3.x** | Server-side HTML rendering and layout fragments |
| **Tailwind CSS (CDN)** | Styling and layout utilities |
| **Lucide Icons** | UI icons |
| **Apache Maven** | Build lifecycle and dependency management |
| **JUnit 5** | Unit and integration tests for compatibility, expiry filtering, and cascades |

---

## 🧩 Domain Model & OOP Structure

| Pattern / Construct | Usage |
| :--- | :--- |
| **Encapsulation** | Private fields with validation logic; request/form DTOs (`DonorForm`, `PatientForm`) validated with Bean Validation (`@NotBlank`, `@Min`, `@Pattern`). |
| **Inheritance** | Abstract `Person` base class (`id`, `name`, `age`, `phone`, `bloodGroup`) extended by `Donor` and `Patient`. |
| **Abstraction** | Abstract `BloodProduct` class defining shelf-life and storage behavior. |
| **Polymorphism** | `WholeBlood` (35-day shelf life), `Platelets` (5-day shelf life), and `Plasma` (365-day shelf life) implement product-specific shelf-life rules. |

---

## 🗄️ Database Schema

The database uses **eight tables**:

| Table | Purpose |
| :--- | :--- |
| `admins` | Admin accounts, BCrypt password hashes, and timestamps |
| `donors` | Donor profiles, contact details, and last donation date |
| `patients` | Patient profiles and hospital details |
| `donations` | Donation records linked to donors (`ON DELETE CASCADE`) |
| `blood_units` | Individual units, collection/expiry dates, and status (`AVAILABLE`, `ISSUED`, `EXPIRED`) |
| `blood_requests` | Blood orders, requested unit counts, priority level, and status |
| `blood_issues` | Audit log linking issued units to requests, patients, and timestamps |
| `compatibility_rules` | Allowed ABO/Rh compatibility pairs |

---

## 🔒 Concurrency, Data Integrity & Security

### 1. Double-Issue Prevention
Concurrent fulfillment attempts are handled via:
1. **Row-Level Locking (`SELECT ... FOR UPDATE`)**: Locks candidate available units for the duration of the fulfillment transaction.
2. **Conditional Update**:
   ```sql
   UPDATE blood_units
   SET status = 'ISSUED'
   WHERE unit_id = ? AND status = 'AVAILABLE' AND expiry_date >= CURRENT_DATE

```

Any failed row condition rolls back the transaction.

### 2. Shared Transaction Connections

Multi-step workflows (such as recording a donation or fulfilling a request) pass a single `Connection` across service and DAO calls so locks remain bound to one transaction and avoid cross-connection lock wait timeouts.

### 3. Live Stock Queries

Available counts are queried directly rather than stored as mutable counters:

```sql
SELECT COUNT(*) FROM blood_units
WHERE blood_group = ? AND status = 'AVAILABLE' AND expiry_date >= CURRENT_DATE

```

### 4. Expiration Handling

Expired units are filtered out of fulfillment and active inventory queries via `expiry_date >= CURRENT_DATE`, keeping historical records intact for reporting.

### 5. Auth, Rate Limiting & CSRF

* **Authentication**: Passwords are hashed with BCrypt (`admins` table); protected routes require an authenticated session.
* **Rate Limiting**: `LoginAttemptService` tracks failed login attempts by IP in memory and temporarily blocks after 5 consecutive failures.
* **CSRF**: CSRF token protection is enabled on state-changing POST requests.

---

## ⚙️ Setup & Installation

### Prerequisites

* **Java JDK 21+**
* **Apache Maven 3.8+**
* **MySQL Server 8.0+**
* **Git**

### 1. Clone the Repository

```bash
git clone [https://github.com/jeexaniam-debug/Blood-bank-management-system.git](https://github.com/jeexaniam-debug/Blood-bank-management-system.git)
cd Blood-bank-management-system

```

### 2. Initialize the Database

```sql
CREATE DATABASE IF NOT EXISTS blood_bank;
USE blood_bank;
SOURCE src/main/resources/schema.sql;

```

### 3. Configure Database Connection

Configure `src/main/resources/application.properties` or set environment variables:

**PowerShell (Windows):**

```powershell
$env:DB_URL = "jdbc:mysql://localhost:3306/blood_bank"
$env:DB_USER = "root"
$env:DB_PASSWORD = "your_mysql_password"

```

**Bash (Linux / macOS):**

```bash
export DB_URL="jdbc:mysql://localhost:3306/blood_bank"
export DB_USER="root"
export DB_PASSWORD="your_mysql_password"

```

### 4. Run Tests

```bash
mvn clean test

```

---

## 🚀 Running the Application

### Web Application

```bash
mvn spring-boot:run

```

* **URL:** `http://localhost:8081/login`
* **Default Admin Email:** `admin@bloodbank.com`
* **Default Admin Password:** `Admin@123`
*(Seeded automatically on startup if absent).*

### CLI Console Application

```bash
mvn compile
java -cp target/classes com.bloodbank.Main

```

---

## 📋 CLI Menu Reference

```text
==================================
   BLOOD BANK MANAGEMENT SYSTEM
==================================
1. Register Donor
2. View All Donors
3. Register Patient
4. View All Patients
5. Record Donation
6. View Donation History
7. View Blood Inventory
8. View Available Blood Units
9. Register Blood Request
10. View All Blood Requests
11. Fulfil Blood Request
12. View Blood Issue History
13. Inventory Report
14. Emergency Request Report
0. Exit
==================================

```

---

## 🚧 Known Limitations

1. **Whole Blood Only in Automated Matching**: Compatibility matching currently covers red cell / whole blood rules; separate plasma compatibility logic is not implemented.
2. **Uniform Rest Interval**: Applies a single 90-day rest rule rather than separate intervals per component type (such as apheresis platelets).
3. **In-Memory Rate Limiter**: Failed-login tracking is stored in memory and resets when the application restarts.
4. **Query-Time Expiry Check**: Expiration is checked dynamically in queries rather than updated in batch by a scheduled background job (`@Scheduled`).

---

## 👤 Author

**Jeevanantham S**

```

```
