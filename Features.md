# Core Features of the Printing Shop Transaction System (Web)

This document outlines the main functionalities available in the web-based Printing Shop Transaction System.

## Transaction Management

* **Real-time Input Feedback:** Automatically calculates total price based on pages and price/page.
* **Manual Total Override:** The "Total" field is auto-calculated but can be manually adjusted by the user when enabled.
* **Dynamic "Add Item" Button:** Enables/disables based on completion of item input fields.
* **Pre-Confirmation Item List:** Allows users to build an order with multiple items (Paper Type, Color, Pages, Price/Page, Total) in a temporary list before finalizing.
* **Item Editing & Deletion:** Intuitive options to modify or remove individual items from the pending transaction list directly on the web page.
* **Unique Transaction IDs:** Automatically generates a unique identifier for each confirmed transaction, including date and time for granular tracking.
* **Secure Transaction Confirmation:** Moves items from the temporary list to the main record and saves to the SQLite database.

## Data Persistence & Reporting

* **SQLite Database:** All confirmed transactions are automatically saved to a `site.db` SQLite database, ensuring data is retained across application sessions and providing robust data management.
* **Live Record Table:** Displays a scrollable view of all historical transactions on the main screen.
* **Dynamic Quick Sales Summary:** Provides immediate insights into daily, monthly, and yearly income directly on the main transaction screen, including detailed breakdowns of total pages, transactions, and pages by paper type and color for *all* records in the database.
* **Comprehensive Sales Report Page:**
    * Dedicated web interface for detailed reporting (`/report` route).
    * Flexible date range filtering (custom "From/To" dates, plus quick buttons for "Today", "This Week", "This Month", "This Year").
    * **Pagination:** Displays a manageable number of items (10 per page) in the report table, with navigation controls (Previous, Next, page numbers) for large datasets.
    * Detailed tabular display of filtered transaction items.
    * Aggregated sales statistics: Total Sales, Total Pages, Total Transactions, and granular page summaries by paper type (Short, Long, A4, PhotoPaper) and color (Black, Colored) for the *entire filtered range*.
    * Export functionality for reports to **CSV format**.

## User Experience & Accessibility

* **Modern Web Interface:** Clean and intuitive user interface designed for browser access.
* **Custom Dark Theme:** Implemented with CSS for a visually appealing and comfortable user experience.
* **Responsive Design Principles:** CSS is structured to adapt to various screen sizes (though not fully optimized for all mobile views, the foundation is there).
* **Data Reset:** Includes a "Reset Records" button for convenient clearing of all transaction data, allowing for a fresh start or demonstration purposes (with confirmation).

---