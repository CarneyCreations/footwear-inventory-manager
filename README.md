# Footwear Inventory Manager

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![CLI](https://img.shields.io/badge/Interface-CLI-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

A Python command-line application for managing retail footwear stock, tracking product SKUs, calculating inventory value, and generating restock invoices. Data is persisted locally via text file I/O (`inventory.txt`).

---

## Features

* **Add Products:** Log new footwear styles into the system with country of origin, unique SKU code, unit price (£), and stock quantity.
* **View All Inventory:** Display all recorded stock in a clean, formatted terminal table powered by `tabulate`.
* **Automated Restocking & Invoicing:** Automatically identify the lowest-stocked product, order additional units, update `inventory.txt`, and generate a timestamped purchase invoice.
* **Overstock Alerts:** Quickly detect the highest-quantity product in the warehouse to flag items for promotional sales.
* **SKU Search:** Look up specific shoe details instantly using a product's SKU code.
* **Stock Valuation:** Calculate and display the total monetary value of each product line across the inventory.

---

## Preview

### 1. Inventory Menu
![CLI terminal showing the numbered Inventory Menu options 1 through 6](assets/inventory-menu.png)

### 2. Automated Restock Prompt
![CLI terminal prompting the user for restock quantity on Waffle Racer shoes](assets/restock-prompt.png)

### 3. Generated Restock Invoice
![CLI terminal displaying a formatted restock invoice for 4 pairs of Waffle Racers totalling £508](assets/restock-invoice.png)


---

## Installation & Setup

### Prerequisites
* **Python 3.x** installed on your system ([Download Python](https:// www.python.org/downloads/))
* A terminal or IDE such as VS Code or PyCharm

### 1. Clone or Download the Repository
```bash
git clone https://github.com/CarneyCreations/footwear-inventory-manager.git
cd footwear-inventory-manager
```
*(Alternatively, click **Code** → **Download ZIP** on GitHub and extract the folder.)*

### 2. Set Up a Virtual Environment (Recommended)
Create and activate a virtual environment so dependencies stay isolated:
```bash
# Create virtual environment
python -m venv venv

# Activate on Windows:
venv\Scripts\activate

# Activate on macOS/Linux:
source venv/bin/activate
```

### 3. Install Dependencies
Install the required packages (such as `tabulate`) from `requirements.txt`:
```bash
pip install -r requirements.txt
```

---

## Usage

1. Ensure `inventory.txt` is located in the same root directory as `main.py`.
2. Run the application from your terminal:
   ```bash
   python main.py
   ```
3. Follow the on-screen **Inventory Menu** prompts (`1`–`6`) to manage your stock.

---

## Project Structure

```text
footwear-inventory-manager/
├── assets/
│   ├── inventory-menu.png
│   ├── restock-prompt.png
│   └── restock-invoice.png
├── main.py                # Main application logic, Shoe class, and CLI menu
├── inventory.txt          # Persistent CSV-style text database for shoe stock
├── requirements.txt       # Python package dependencies
├── test.csv               # Sample CSV data for testing
├── test_inventory.txt     # Backup/sample inventory file for testing
├── .gitignore             # Specifies files/folders ignored by Git (e.g., venv/)
└── README.md              # Project documentation
```

---

## Credits

Created by **Joshua Carney** ([CarneyCreations](https://github.com/CarneyCreations))