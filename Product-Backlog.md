## Prioritized Functional Requirements
1. FR1 Budget Management
2. FR2 Expense Tracking
3. FR12 System Encryption
4. FR13 Secure Data Backup
5. FR5 Notification System
6. FR14 Account Synchronization
7. FR3 Financial Goal Setting
8. FR10 Financial Health Score
9. FR6 Financial Reports
10. FR4 Financial Planning
11. FR16 Offline Mode
12. FR9 Financial Advices
13. FR8 Decision-Making Support
14. FR11 Data Export
15. FR15 Custom Financial Categories
16. FR7 Financial Literacy Resources
17. FR17 Family/Friend Sharing

## Product Backlog Items
### FR1 Budget Management

**PBI 1.1 Implementing Budget Management Framework**
* Description: Build the foundational framework for users to manage their budgets.
* Acceptance Criteria:
    * Users can create/edit/delete budget.
    * Users can customize budget categories.
    * Users are shown the real-time budget data.

**PBI 1.2 Implementing Budget Summary Dashboard**
* Description: Build the visualization for budget data summary.
* Acceptance Criteria:
    * The dashboard displays total budget, balances, and spendings.
    * The dashboard displays the trend over time.

### FR2 Expense Tracking

**PBI 2.1 Implementing Expense Tracking System**
* Description: Allow the users to track their expenses.
* Acceptance Criteria:
    * Users can enter expense details.

**PBI 2.2 Enable Expense Filtering by Time.**
* Description: Allow the users to filter expense data by their time.
* Acceptance Criteria:
    * Users can filter expense data by time periods (weekly, monthly, etc.)
    * Total expense within the selected time period is calculated and displayed.

### FR12 System Encryption

**PBI 3.1 Implement User Authentication with Password Encryption**
* Description: Add secure login functionality with encryption for user credentials.
* Acceptance Criteria:
    * Users must login/register with strong and secure passwords.
    * Passwords must be stored securely by the system via appropriate encryption methods.

**PBI 3.2 Ensure Financial Data Encryption**
* Description: All financial data must be encrypted when stored and transmitted.
* Acceptance Criteria:
    * Financial data must be encrypted using appropriate algorithms.
    * Secure protocols should be used when transmitting financial data.

### FR13 Secure Data Backup

**PBI 4.1 Implement User Authentication with Password Encryption**
* Description: Add functionality to back up user data securely every day.
* Acceptance Criteria:
    * User data should be backed up daily to a secure remote server.
    * Backup data are encrypted and timestamped for recovery.

**PBI 4.2 Implement Data Restoration Functionality**
* Description: Add functionality to restore user data from backup.
* Acceptance Criteria:
    * Users can select a backup by date/timestamp as the data to restore.
    * System should verify the restored data integrity.

### FR5 Notification System

**PBI 5.1 Implement Notification/Alert System**
* Description: Notify user when events (reaching budget threshold, payment reminder, etc.) happen.
* Acceptance Criteria:
    * User sees the alert from the system clearly displaying the event/notification.
    * User can configure the notification methods (in-app display, text messages, etc.)

