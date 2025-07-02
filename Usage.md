# How to Use the Printing Shop Transaction System (Web)

This guide will walk you through the key functionalities of the web-based Printing Shop Transaction System.

## 1. Main Transaction Screen (`/`)

Upon launching the application, you'll see the main transaction screen, divided into several sections:

* **Transaction Input:** At the top, where you enter details for new printing jobs.
* **Items in Transaction:** A temporary list of items you're currently preparing for a single transaction.
* **Record:** A log of all confirmed past transactions.
* **Quick Sales Summary:** A snapshot of today's, this month's, and this year's sales figures, along with detailed breakdowns.
* **Sidebar:** Contains navigation buttons ("Transaction", "Report", "Reset Records").

### 1.1 Adding a New Printing Item

1.  **Fill Details:** In the "Transaction Input" section:
    * **Paper Type:** Select from "Short", "Long", "A4", or "PhotoPaper".
    * **Color:** Choose "Black" or "Colored".
    * **Pages:** Enter the number of pages (integers only).
    * **Price/Page:** Enter the price per page (numbers only).
    * **Total:** This field will automatically calculate `Pages * Price/Page`. It starts disabled and enables only when valid numbers are in "Pages" and "Price/Page". You can then **manually override** this calculated value.

2.  **Add Item to List:** Once all required fields are filled, the "Add Item" button (green) will become enabled. Click it to add the current item to the "Items in Transaction" table below. The input fields will then clear.

### 1.2 Managing Items Before Confirming

The "Items in Transaction" table shows all jobs currently prepared for the pending transaction.

* **Editing an Item:**
    * Click the "Edit" button next to any row. The item's details will populate back into the input fields. The "Add Item" button will change to "Update Item". Make your changes and click "Update Item".
* **Deleting an Item:**
    * Click the "Delete" button next to any row. A confirmation dialog will appear.

### 1.3 Confirming a Transaction

Once you have added all items for a single customer's order to the "Items in Transaction" table:

1.  Click the "Confirm Transaction" button (blue) located to the right of the "Items in Transaction" table.
2.  This action will:
    * Generate a unique Transaction ID, Date, and Time.
    * Move all items from the "Items in Transaction" table into the main "Record" table (saved to the database).
    * Clear the "Items in Transaction" table.
    * Refresh the "Quick Sales Summary".

### 1.4 Managing Past Records

The "Record" table displays a comprehensive list of all confirmed transactions.

* **Deletion:** There is no direct "delete" button per row in the main record table from the UI.
* **Reset All Records:** Use the "Reset Records" button in the sidebar to clear all data.

## 2. Sales Report Page (`/report`)

To view detailed sales analytics:

1.  Click the "Report" button in the left sidebar. The browser will navigate to the Sales Report page.
2.  **Filter by Date:**
    * Enter "Date From" and "Date To" using the date pickers.
    * The system validates that "Date From" is not after "Date To".
    * Click "Generate Report" to view transactions within that range.
3.  **Quick Date Filters:** Use the "Today", "This Week", "This Month", or "This Year" buttons for quick predefined date ranges.
4.  **View Paginated Report:** The main table displays 10 items per page. Use the "Previous", "Next", and individual page number buttons to navigate through the results.
5.  **Detailed Summary Statistics:** At the bottom, view aggregate figures like Total Sales, Total Pages, Total Transactions, and specific page counts by Paper Type and Color for the **entire filtered date range**.
6.  **Export Report:**
    * "Export as CSV": Click to download the currently filtered report data as a CSV file.

## 3. Reset Records

To completely clear all stored transaction data:

1.  Click the "Reset Records" button located at the bottom-left of the sidebar (available on both Transaction and Report pages).
2.  A strong confirmation dialog will appear.
3.  If confirmed, all transaction data in the `site.db` database will be permanently deleted. This action is irreversible.

---