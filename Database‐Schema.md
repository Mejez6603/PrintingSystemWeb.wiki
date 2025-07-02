# Database Schema

The Printing Shop Transaction System uses a relational database model to store its data, implemented with SQLite. The schema is designed to efficiently manage transaction headers, individual transaction items, and to support reporting.

## Entity-Relationship Diagram (ERD)

```

\+---------------------+           +-----------------------+
|   TransactionHeader |           |     TransactionItem   |
\+---------------------+           +-----------------------+
| TransactionID (PK)  | \<-------\* | ItemID (PK)           |
| TransactionDate     |           | TransactionID (FK)    |
| TransactionTime     |           | PaperType             |
| TotalAmount         |           | Color                 |
\+---------------------+           | Pages                 |
| PricePerPage          |
| ItemTotal             |
\+-----------------------+

```

### Table Descriptions

#### `TransactionHeader` Table

This table stores the high-level details of each complete transaction.

| Column Name     | Data Type     | Description                                     | Notes                       |
| :-------------- | :------------ | :---------------------------------------------- | :-------------------------- |
| `id`            | `VARCHAR(50)` | **Primary Key.** Unique identifier for the transaction (e.g., `TRX-YYYYMMDD-HHMMSS`). | Matches `TRX-...` format.   |
| `transaction_date` | `DATE`        | The date the transaction occurred.              | Stored as `YYYY-MM-DD`.     |
| `transaction_time` | `TIME`        | The time the transaction occurred.              | Stored as `HH:MM:SS`.       |
| `total_amount`  | `NUMERIC(10,2)` | The grand total amount for all items in this transaction. | Derived, for quick lookup.  |

#### `TransactionItem` Table

This table stores the details of each individual item or printing job within a transaction.

| Column Name           | Data Type     | Description                                     | Notes                       |
| :-------------------- | :------------ | :---------------------------------------------- | :-------------------------- |
| `item_id`             | `INTEGER`     | **Primary Key.** Unique identifier for each individual item. | Auto-incrementing.          |
| `transaction_header_id` | `VARCHAR(50)` | **Foreign Key.** Links to the `id` in the `TransactionHeader` table. | Establishes one-to-many.    |
| `paper_type`          | `VARCHAR(50)` | The type of paper used (e.g., 'Short', 'Long', 'A4', 'PhotoPaper'). |                             |
| `color`               | `VARCHAR(50)` | The color type (e.g., 'Black', 'Colored').      |                             |
| `pages`               | `INTEGER`     | The number of pages printed for this item.      |                             |
| `price_per_page`      | `NUMERIC(10,2)` | The price per page for this specific item.      |                             |
| `item_total`          | `NUMERIC(10,2)` | The calculated total for this item (`pages * price_per_page`). |                             |

### Relationships

* **One-to-Many (`TransactionHeader` to `TransactionItem`):**
    * One `TransactionHeader` can have many associated `TransactionItem`s.
    * Each `TransactionItem` belongs to exactly one `TransactionHeader`.
    * This relationship is enforced by the `transaction_header_id` foreign key in the `TransactionItem` table, referencing the `id` primary key in the `TransactionHeader` table.

---
```