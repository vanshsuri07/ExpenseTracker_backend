## 💰 Expense Tracker Backend

A robust and scalable backend API for managing personal or team expenses. This service powers an expense tracker application with features such as authentication, expense categorization, reporting, and analytics.



## 🚀 Features

🔐 User Authentication & Authorization (JWT-based)

📝 Expense Management: Create, delete, and list expenses

🏷️ Categories & Tags for better organization

🌍 Multi-user support (personal & shared expenses)

🗄️ Database Integration with migrations

✅ Validation & Error Handling


## 🛠️ Tech Stack

Backend Framework: Express.js 

Database: MongoDB 

Authentication: JWT 


## ⚙️ Installation & Setup

1. Clone the repo
```
git clone https://github.com/vanshsuri07/ExpenseTracker_backend.git
cd expense-tracker-backend
```

2. Install dependencies
```
npm install
```

3. Configure environment

Copy .env.example to .env and fill in the required variables:
```
DATABASE_URL=postgresql://user:password@localhost:5432/expense_tracker
JWT_SECRET=your_secret_key
PORT=8080
```

4. Start the server
``` 
npm run dev
```

API should now be running at:
👉 http://localhost:8080/api/v1

## 📖 API Documentation

Swagger / Postman Collection available at:

/api-docs (if Swagger is enabled)

Postman Collection

Example Endpoints:

POST /auth/register → Register a new user

POST /auth/login → Login and receive JWT

GET /auth/getUser → List all users

POST /income/add → Add a new income

GET /incomes/get → List all incomes

DELETE /income/:id → Delete income

POST /expense/add → Add a new expense

GET /expenses/get → List all expenses

DELETE /expense/:id → Delete expense


## 🧪 Testing
```
npm run test
```

Includes:

✅ Unit tests

🔄 Integration tests

🛡️ API endpoint tests


## ⭐ Acknowledgements

Inspired by real-world finance tracking needs

Thanks to open-source libraries & contributors
