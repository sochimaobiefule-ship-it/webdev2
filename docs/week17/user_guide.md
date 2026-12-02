# User Guide

This guide walks through how to log in and use the Inventory & Order Management web interface at `http://localhost:8080`.

## 1. Logging In
- When you first open `http://localhost:8080`, all records and forms are hidden behind an **Authentication Required** screen.
- Enter your username and password in the top-right bar and click **Sign In**:
  - **`manager_demo`** (`MANAGER` role) — full access to place orders and create, edit, or delete products and users.
  - **`reader_demo`** (`READER` role) — view-only access to orders, products, and the user list.

## 2. Placing a Customer Order (`MANAGER` Only)
1. Go to **1. Place Customer Order (Atomic Business Workflow)**.
2. Choose a **Customer (User)** and a **Product** from the dropdown menus (each product shows its current price and available stock).
3. Enter the **Quantity** (`1` or more) and click **Place Order**.
4. The backend locks the product row, checks stock, deducts the ordered quantity, calculates the total price on the server, and adds the order to **Recent Confirmed Orders**.
5. To test transaction rollback, check **Simulate post-write failure after stock deduction (verify DB rollback)** before clicking **Place Order** — the request will fail with an error banner while leaving stock and order records unchanged.

## 3. Managing Products (`MANAGER` Only)
- **Add a Product:** In **2. Products — Create New Product**, fill out **Product Name**, unique **SKU**, **Category**, **Price**, and **Stock Quantity**, then click **Create Product**.
- **Edit or Delete:** Click **Edit** on any row to update its price, stock, or details, or **Delete** to remove it.
- **Filter & Pagination:** Type a category name (such as `Electronics`) into **Filter Category** and click **Filter**, click **Reset** to show all items again, or use **Previous** and **Next** at the bottom of the table to switch pages.

## 4. Read-Only Access (`READER`) & Logging Out
- When signed in as `reader_demo`, the product and user sections switch to **(Read-Only)** mode — all create, edit, delete, and order forms are hidden in the UI and blocked (`403 Forbidden`) by the backend.
- Click **Sign Out** in the top-right corner at any time to clear your session and return to the login screen.