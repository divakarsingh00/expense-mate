# Expense Mate

Expense Mate is a personal finance management application designed to help users track income and expenses, organize transactions, manage monthly budgets, and understand their spending through visual analytics. It also includes an AI-powered finance assistant.

## Features

- **User authentication:** Register and sign in using email and password, with password hashing and JWT-based authentication.
- **Google authentication:** Google OAuth sign-in support.
- **Transaction management:** Add, view, and manage income and expense transactions.
- **Dashboard analytics:** Review financial activity and spending patterns through charts and summaries.
- **Budget management:** Set and monitor monthly budgets.
- **AI finance assistant:** Ask questions about finances and receive responses using transaction context and the configured Groq API.

## Technology Stack

### Frontend
- React
- Vite
- React Router
- Tailwind CSS
- Recharts
- Lucide React
- Axios

### Backend
- Node.js
- Express
- MongoDB and Mongoose
- JSON Web Tokens (JWT)
- Passport and Google OAuth
- Groq SDK
- Helmet, CORS, Morgan, express-rate-limit, express-session, and dotenv

## Project Structure

```text
expense-mate/
├── client/       # React frontend
├── server/       # Express backend
└── .gitignore
```

## Getting Started

### Prerequisites

- Node.js and npm
- MongoDB database
- API credentials for any external services you enable, such as Google OAuth and Groq

### 1. Clone the repository

```bash
git clone https://github.com/divakarsingh00/expense-mate.git
cd expense-mate
```

### 2. Install dependencies

Install the frontend and backend dependencies in their respective directories:

```bash
cd client
npm install
```

```bash
cd ../server
npm install
```

### 3. Configure environment variables

Create the environment files expected by the client and server configuration. Use the variable names referenced in the source code and provide your own values for database connection, JWT, Google OAuth, and Groq credentials.

Do not commit real secrets, API keys, database credentials, or private environment files to GitHub.

### 4. Run the application

Start the backend and frontend using the scripts defined in their respective `package.json` files. The exact script names can be checked with:

```bash
npm run
```

Run the frontend and backend in separate terminal windows.

## Security Notes

- Keep secrets in local environment files and out of version control.
- Use strong, unique values for authentication secrets.
- Restrict and protect production API credentials.
- Review authentication, authorization, rate-limiting, and input-validation settings before deploying.

## License and Credits

Review the license and copyright notices included with the source code and comply with their terms. This README does not replace any notices required by the applicable license.
