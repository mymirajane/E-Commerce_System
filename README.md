# E-Commerce System

A console-based E-Commerce management system built in Java using Object-Oriented Programming (OOP) principles, a 4-layer architecture, Singleton design patterns, file-based JSON-like persistence, and JavaFX statistical visualizations.

---

## Features

### General
- **Role-Based Authentication:** Secure login with password encryption/decryption and input validation (username, password, email, mobile number).
- **Strict I/O Separation:** All console input (`Scanner`) and output (`System.out.println`) are centralized in `IOInterface`.
- **Pagination:** Lists of customers, products, and orders are paginated (up to 10 items per page) with navigation (`n` next, `p` previous, `b` back).
- **File Persistence:** Data is stored in human-readable JSON-like text files under `data/` using relative paths.

### Admin Capabilities
1. **Show Products** — Browse paginated product catalogs extracted from CSV datasets.
2. **Add Customers** — Register new customer accounts.
3. **Show Customers** — View all registered customers with pagination.
4. **Show Orders** — View all customer orders across the system.
5. **Generate Test Data** — Automatically generate 10 test customers and 50–200 random orders per customer across all 12 months.
6. **Generate All Statistical Figures** — Export 7 PNG charts to `data/figure/`:
   - Product count by category (descending)
   - Product discount distribution (`<30%`, `30%–60%`, `>60%`)
   - Total likes count by category (ascending)
   - Discount vs. Likes Count scatter plot
   - All customers' monthly consumption
   - Top 10 best-selling products
7. **Delete All Data** — Clear customers (preserving admin accounts), products, and orders.
8. **Logout**

### Customer Capabilities
1. **Show Profile** — View personal account details.
2. **Update Profile** — Modify account attributes with full validation.
3. **Show Products** — Browse all products (`3`) or search by keyword (`3 <keyword>`).
4. **Show History Orders** — View personal order history with pagination.
5. **Generate All Consumption Figures** — Export personal monthly consumption chart to `data/figure/`.
6. **Logout**

---

## System Architecture

The system consists of **15 classes** organized into 4 layers:

| Layer | Classes | Responsibility |
| :--- | :--- | :--- |
| **Control** | `Main` | Entry point, menu loops, and coordination between I/O and Operations. |
| **I/O** | `IOInterface` *(Singleton)* | Handles all user prompts, menu displays, paginated lists, and error messages. |
| **Operation** | `UserOperation`, `CustomerOperation`, `AdminOperation`, `ProductOperation`, `OrderOperation` *(All Singletons)* | Business logic, validation, encryption, file I/O, test data generation, and JavaFX chart rendering. |
| **Model** | `User` *(abstract)*, `Customer`, `Admin`, `Product`, `Order`, `CustomerListResult`, `ProductListResult`, `OrderListResult` | Core data entities with JSON-like `toString()` serialization and pagination wrappers. |

---

## Project Structure

```text
E-Commerce_System/
├── data/
│   ├── figure/               # Exported JavaFX statistical charts (.png)
│   ├── product/              # Raw CSV product datasets
│   ├── orders.txt            # Persisted order records
│   ├── products.txt          # Persisted product records
│   └── users.
