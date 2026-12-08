#### End-to-end Household Expense & Pantry Tracker built with Power Apps, SharePoint, Power Automate, and Power BI ####
An end-to-end low-code solution built with Power Apps, SharePoint, Power Automate, and Power BI to track daily household expenses, monitor pantry stock levels, trigger automated restock/budget alerts, and visualise spending trends in real time.

#### System Architecture ####
Power Apps (Mobile UI) --> SharePoint Online (Database) --> Power Automate (Email Alerts) --> Power BI (Executive Dashboard)

#### How it was built ####
#### 1. SharePoint Online (Data Layer)
Created a centralized list (Household_Tracker_Sample) structured to capture purchases and stock status:
**Item Name (Single line of text): E.g Bag of Rice, Pack of Napkins, Toothbrush & Toothpaste etc
**Category (Choice): Groceries, Utilities, Household
**Amount (Currency - NGN): Purchase Cost in Nigerian Naira (#)
**PurchaseDate (Date): Date of transaction
**StockStatus (Choice): In Stock, Low Stock, Out of Stock, N/A (Bill)
**NeedsRestock (Yes/No):
