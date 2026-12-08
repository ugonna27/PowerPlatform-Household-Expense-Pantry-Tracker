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

#### 2. Power Apps (Front-End Mobile App)
Built a two-screen mobile Canvas App ('scrListScreen' as 'App.StartScreen' and FormScreen for data entry/editing):
**Search & Sort Gallery: Uses 'Sort(Search(Household_Tracker_Sample, SearchBox.Text, Title), PurchaseDate, SortOrder.Descending)' so users can browse recent logs or tap any item to update its stock status.
**Custom 'Patch()' Submission: Implemented conditional 'Patch()' logic with error handling to create new records ('Defaults()') or update existing rows cleanly without form-binding issues.

#### 3. Power Automate (Workflow Automation)
Built an automated cloud flow triggered by 'When an item is created or modified' in SharePoint:
  Low-Stock Branch: Checks if 'StockStatus Value' equals 'Low Stock' OR 'Out of Stock', sending an automated restock email alert via Office 365 Outlook ('Send an email V2).

#### 4. Power BI (Analytics & Reporting)
Connected Power BI Desktop directly to SharePoint Online, cleaned system metadata columns in Power Query and created custom DAX measures.
````dax
Total spend = SUM(Household_Tracker_Sample[Amount])
Items to Restock = CALCULATE(COUNTROWS(Household_Tracker_Sample), Household_Tracker_Sample[StockStatus]) with a filter applied for only 'Low Stock' and 'Out of Stock' items.
````
### Repository Contents
* 'Household_Tracker App.msapp' - Exported Power Apps Canvas App package
* 'Power BI report' - Power BI desktop report with Power Query steps and DAX measures.
* 'Household_Tracker_Sample.csv' - Sample 30-row dataset used to populate SharePoint
