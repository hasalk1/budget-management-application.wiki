Welcome to the budget-management-application wiki!
# BudgetMaster

BudgetMaster is a web-based application designed to help users manage their budgets by tracking income and expenses. The app allows users to:
- Track income and expenses
- Set and manage budgets for various categories (e.g., food, entertainment, etc.)
- Generate reports to analyze spending habits

The application includes features like user authentication, transaction management, and budget setting.


# Setup Instructions

To get the project up and running locally, follow the steps below:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/budget-management-app.git


2. **Install dependencies:**
Navigate to the project directory and run:
   ```bash
   npm install

3. **Set up the database:**
The app uses SQLite. The database will be set up automatically when you start the app.

4. **Run the application::**
After installing dependencies, run the app with:
   ```bash
   npm start

5. **Open your browser and visit http://localhost:3000 to view the app.**



---

# Usage Instructions

Once the app is set up, you can use the following features:

### Register
- Create a new account by providing your name, email, and password.

### Login
- After registering, you can log in to the app using your credentials.

### Transactions
- You can add, edit, and delete transactions, specifying whether they are income or expense.

### Budget
- Set budgets for different categories (e.g., food, entertainment).
- Track your spending and compare it to the set budget.

### Reports
- View a summary of your total income, total expenses, and balance.


# API Documentation

### POST /auth/register
- **Description**: Registers a new user.
- **Request Body**:
  ```json
  {
    "name": "Test",
    "email": "test@example.com",
    "password": "securePassword123"
  }

### POST /auth/login
- **Description**: Logs in a user and returns a JWT token..
- **Request Body**:
  ```json
  {
    "email": "test@example.com",
    "password": "securePassword123"
  }

### GET /dashboard-summary
- **Description**: Fetches the user’s dashboard summary, including total income, total expenses, and balance.
- **Authorization**: Bearer token (JWT)..


### POST /add-transaction
- **Description**: Adds a new transaction (income or expense).
- **Request Body**:
  ```json
   {
  "type": "expense",
  "category": "food",
  "amount": 50,
  "description": "Groceries",
  "date": "2025-07-19"
  }



