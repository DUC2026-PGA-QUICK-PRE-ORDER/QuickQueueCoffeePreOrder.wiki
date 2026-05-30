# Database Structure

## Entities and Relationships
* **users Table:** Holds system accounts. A user can create many reports. A user with a manager/admin role can be assigned to many reports.
* **products Table:** Holds the items being reported. A product can appear on many reports.
* **reports Table:** The central table connecting the user, the product, and the assigned manager, along with statuses and timestamps.
* **attachments Table:** Holds media uploads. A report can have multiple file attachments.

---

## SQL Schema

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    role ENUM('user', 'manager', 'admin') DEFAULT 'user',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE products (
    id INT AUTO_INCREMENT PRIMARY KEY,
    product_name VARCHAR(255) NOT NULL,
    sku VARCHAR(100) UNIQUE NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE reports (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    product_id INT NULL,
    assigned_manager_id INT NULL,
    title VARCHAR(255) NOT NULL,
    description TEXT NOT NULL,
    status ENUM('pending', 'under_review', 'resolved', 'rejected') DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    resolved_at TIMESTAMP NULL DEFAULT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE SET NULL,
    FOREIGN KEY (assigned_manager_id) REFERENCES users(id) ON DELETE SET NULL
);

CREATE TABLE attachments (
    id INT AUTO_INCREMENT PRIMARY KEY,
    report_id INT NOT NULL,
    file_path VARCHAR(255) NOT NULL,
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (report_id) REFERENCES reports(id) ON DELETE CASCADE
);
```
---
```sql
========================================================================
                      RELATIONAL REPORTING SYSTEM ER FLOW
========================================================================

  [ USERS ] (Reporters)
     │
     └── ( 1 ) ─── Submits ─── ( N ) ──┐
                                       │
  [ PRODUCTS ]                         ▼
     │                             [ REPORTS ] ─── ( 1 ) ── Has ── ( N ) ──► [ ATTACHMENTS ]
     └── ( 1 ) ── Targeted By ─ ( N ) ───▲
                                       │
  [ USERS ] (Managers)                 │
     │                                 │
     └── ( 1 ) ── Assigned To ─ ( N ) ──┘

========================================================================
                      DETAILED CARDINALITY & FIELDS
========================================================================

 ┌────────────────────────┐              ┌────────────────────────┐
 │        USERS           │              │        PRODUCTS        │
 ├────────────────────────┤              ├────────────────────────┤
 │ PK │ id                │              │ PK │ id                │
 │    │ name              │              │ UK │ sku               │
 │ UK │ email             │              │    │ product_name      │
 │    │ password          │              │    │ created_at        │
 │    │ role (Enum)       │              └────────────────────────┘
 │    │ created_at        │                           │
 └────────────────────────┘                           │
     │ (Reporters)    │ (Managers)                    │ (1)
     │                │                               │
     │ (1)            │ (1)                           │ (N)
     │                │                               ▼
     │ (N)            │ (N)              ┌────────────────────────┐
     └──────────────────────────────────►│        REPORTS         │
                                         ├────────────────────────┤
                                         │ PK │ id                │
                                         │ FK │ user_id           │ (Cascade)
                                         │ FK │ product_id        │ (Set Null)
                                         │ FK │ assigned_mgr_id   │ (Set Null)
                                         │    │ title             │
                                         │    │ description       │
                                         │    │ status (Enum)     │
                                         │    │ created_at        │
                                         │    │ updated_at        │
                                         │    │ resolved_at       │
                                         └────────────────────────┘
                                                      │
                                                      │ (1)
                                                      │
                                                      │ (N)
                                                      ▼
                                         ┌────────────────────────┐
                                         │      ATTACHMENTS       │
                                         ├────────────────────────┤
                                         │ PK │ id                │
                                         │ FK │ report_id         │ (Cascade)
                                         │    │ file_path         │
                                         │    │ uploaded_at       │
                                         └────────────────────────┘

========================================================================
                     DATA INTEGRITY RULES (FOR REFERENCE)
========================================================================
 * Delete User (Reporter)   --> Cascades (Deletes all their reports)
 * Delete User (Manager)    --> Sets assigned_manager_id to NULL
 * Delete Product           --> Sets product_id to NULL
 * Delete Report            --> Cascades (Deletes all associated attachments)
========================================================================
