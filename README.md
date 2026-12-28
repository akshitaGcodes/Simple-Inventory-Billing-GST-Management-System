# Simple Inventory, Billing & GST Management System

A console-based inventory and billing system for a stationery shop, written in C as a first-semester project.
A lightweight, terminal-based inventory management and billing application written in C. The system features a multi-role interface designed to handle real-time stock tracking, item modifications, and automated billing workflows.

## Features

| Role | What it can do |
|---|---|
| Shopkeeper | View, search, add and delete items, update stock, bill, return items, low-stock alerts, top sellers, monthly GST report |
| Cashier | View and search items, bill, low-stock alerts |
| Loader | View, search and add items, update stock, low-stock alerts |
| Customer (self-checkout) | Search items, bill, return items |

The shop starts with 40 stationery items. Each finalised bill is saved to a text file and added to a GST log, which the monthly report reads.

## 🛠️ Key Features

The program currently supports the following core operations:
* **View All Items:** Displays the complete catalog of products with prices and stock levels.
* **Search Item:** Quickly locate products by filtering via **Item Name** or **Item Code**.
* **Add New Item:** Expand the catalog by registering completely new products.
* **Delete Item:** Permanently remove discontinued items from the active inventory list.
* **Update Quantity:** Efficiently adjust stock levels when new shipments arrive or discrepancies occur.
* **Generate Bill:** Automatically calculates item subtotals, applies tax, and generates a clean checkout receipt.
* **Show Low Stock Items:** An alert system that lists items falling below a critical threshold to prevent shortages.

> **Note:** The system is initially configured with pre-loaded stationery items, but the underlying structure is entirely dynamic and allows the inventory data to be modified at any time.

## Getting Started

You need GCC. The project is written with Windows file paths in mind.

```bash
gcc src/main.c -o billing.exe
.\billing.exe
```

Run it from the repository root, where the `Bills/` and `Reports/` folders are.

### Demo logins

| Username | Password |
|---|---|
| Shopkeeper | SK@123 |
| Cashier | C@123 |
| Loader | L@123 |
| Customer | 123 |

These are hardcoded for demonstration only.

## Sample Invoice

```text
                           **GST INVOICE**
-----------------------------------------------------------------------
Company Name: ABC Stationery Store
State: Delhi
State Code : 07
=======================================================================
S No. Item Name            Quantity   Price(pp)  Amount     GST Rate
-----------------------------------------------------------------------
1     Pen Black            10         5          50.00      18      %
-----------------------------------------------------------------------
Total Amount Before Tax: 50.00
Add IGST:                 9.00
TOTAL AMOUNT:            59.00
```

*Shortened for readability.*

## Project Structure

```text
├── src/main.c            # Source code
├── docs/gst_report.pdf   # Project report
├── Bills/                # Saved invoices
├── Reports/              # GST log and monthly reports
├── LICENSE
└── README.md
```

## Known Limitations

- Inventory changes and top-seller data are lost when the program closes.
- Returns do not currently find items from a generated bill.
- Cancelling a bill does not restore the deducted stock.
- GST rates and the invoice number are hardcoded.

## Future Goals

- Fix the billing, return and delete bugs
- Save inventory and sales history to CSV files
- Apply CGST/SGST or IGST based on the customer's state
- Number invoices sequentially and record customer names
- Split the code into modules

History being saved , updation in irl time.


## Contributors

Built by **Akshita Gupta** and **Deepanshi Goswami**, with equal contribution (50% each).

## License

Released under the [MIT License](LICENSE).

