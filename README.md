# College Fee Payment Follow-up System using UiPath

##  Project Overview

The College Fee Payment Follow-up System is a Robotic Process Automation (RPA) project developed using UiPath Studio.

The project aims to automate the process of monitoring student fee payments, identifying students with outstanding balances, and managing payment reminders through email integration.

It reduces repetitive administrative work and improves the efficiency of the fee follow-up process.

##  Problem Statement

College administrative staff often manually check student fee records, identify students who have pending payments, and contact them through emails.

This process is time-consuming and repetitive. This project uses UiPath to automate student record processing and streamline the fee follow-up process.

##  Features

- Reads student fee records from an Excel workbook.
- Processes multiple student records automatically.
- Checks outstanding fee balances.
- Identifies students with fully paid and pending fees.
- Displays student payment information using Log Messages.
- Uses conditional logic to distinguish paid and pending payments.
- Gmail integration configured through UiPath Integration Service.
- Google Workspace activities installed for Gmail operations.

##  Workflow

1. Reads student information from an Excel file.
2. Stores the records in a DataTable.
3. Iterates through each student record.
4. Checks whether the outstanding balance is greater than zero.
5. Identifies students with pending payments.
6. Logs paid and pending student details.
7. Uses the configured Gmail integration for the planned email reminder functionality.

##  Technologies Used

- UiPath Studio
- UiPath Orchestrator
- UiPath Integration Service
- Google Workspace Activities
- Gmail Connector
- Microsoft Excel
- Visual Basic Expressions
- Robotic Process Automation (RPA)

## Project Structure

```text
College-Fee-Payment-Automation/
│
├── Main.xaml
├── project.json
├── College_Fee_Payment_Dummy_Data.xlsx
├── README.md
│
└── Screenshots/
    ├── AutomatedGmail.png
    ├── ExcelSheetAfter.png
    ├── ExcelsheetBefore.png
    └── Workflow.jpg
```

##  Sample Dataset

The project uses a dummy Excel dataset containing 40 fictional student records.

The dataset includes:

- Student ID
- Student Name
- Email Address
- Total Fees
- Amount Paid
- Outstanding Balance
- Payment Status
- Due Date
- Reminder Status
- Reminder Date

## Gmail Integration

Gmail is connected through UiPath Orchestrator's Integration Service using the Gmail connector.

Google Workspace activities are installed in UiPath Studio to support Gmail operations.

The planned email automation will send personalized fee reminders to students with outstanding balances.

## Future Enhancements

- Implement and test automated Gmail reminder sending.
- Update reminder status and date automatically in Excel.
- Prevent duplicate email reminders.
- Implement exception handling for failed email operations.
- Generate a summary report of student payment records.

## Learning Outcomes

- Understanding Robotic Process Automation.
- Working with Excel automation in UiPath.
- Using DataTables and DataRows.
- Implementing For Each Row and If activities.
- Working with conditional expressions.
- Configuring Gmail integration through UiPath Integration Service.
- Exploring Google Workspace activities.

##  Author

Developed as a learning project to explore Robotic Process Automation and application integrations using UiPath.
