# SpendWise AI – Intelligent Expense Analyzer

An AI-powered personal spending intelligence and financial simulation platform that helps users understand their spending habits, detect unusual transactions, forecast future expenses, and make better financial decisions.

SpendWise AI combines deterministic financial analytics, behavioural profiling, machine learning, financial simulations, and AI-generated explanations in one platform.

## Key Features

### 1. User Authentication
- User registration and login.
- Secure access to personal financial data.
- Individual user accounts.

### 2. Transaction Management
- Add and manage income and expense transactions.
- Import transactions using CSV files.
- Generate sample financial data for testing.
- Organise transactions by category, merchant, and payment method.

### 3. Financial Dashboard
- View income, expenses, and savings.
- Analyse spending by category.
- Understand financial trends through visual charts.
- Monitor overall financial activity.

### 4. Behavioural Spending Analysis
- Analyse user spending patterns.
- Calculate behavioural spending scores.
- Identify spending habits and trends.

### 5. Machine Learning Anomaly Detection
- Detect unusual spending activities using Isolation Forest.
- Identify transactions that differ from normal spending patterns.
- Highlight potentially abnormal financial activity.

### 6. Expense Forecasting
- Predict future expenses using historical transaction data.
- Evaluate forecasting performance using backtesting.
- Provide forecasts based on available financial history.

### 7. Subscription Detection
- Identify recurring payment patterns.
- Help users understand regular subscription expenses.

### 8. Financial Goals
- Create and manage savings goals.
- Track progress towards financial targets.
- Understand how spending changes affect goal feasibility.

### 9. What-If Financial Simulator
- Adjust spending across different categories.
- Simulate possible financial decisions.
- View changes in savings, savings rate, and future financial projections.
- Understand how spending adjustments can affect financial goals.

### 10. Financial Time Machine
- Select a historical date range.
- Apply hypothetical spending changes to past transactions.
- Compare actual financial outcomes with simulated outcomes.
- Understand how different financial decisions could have affected savings.

### 11. AI Insights and Assistant
- Generate explanations of financial insights.
- Ask questions about spending and financial activity.
- Receive AI-generated narration based on calculated financial results.
- Use a deterministic template fallback when an Anthropic API key is not configured.

## Technology Stack

### Frontend
- Next.js 16 (App Router)
- TypeScript
- Tailwind CSS
- Recharts

### Backend
- Python
- FastAPI
- SQLAlchemy
- Pandas
- Scikit-learn

### Database
- SQLite for local development
- PostgreSQL for Docker-based deployment

### AI and Machine Learning
- Isolation Forest for anomaly detection
- Machine learning-based expense forecasting
- Behavioural spending analysis
- Anthropic API for AI-generated explanations (optional)

### Development and Deployment
- Git and GitHub
- Docker
- Docker Compose
- VS Code

## Project Architecture

The project follows a modular frontend-backend architecture.

```text
SpendWise-AI/
│
├── backend/
│   ├── app/
│   │   └── ...
│   ├── tests/
│   │   └── smoke_test.py
│   └── requirements.txt
│
├── frontend/
│   ├── app/
│   ├── package.json
│   └── ...
│
├── docker-compose.yml
├── .gitignore
├── README.md
├── spendwise_ai_project_plan.md
└── SpendWise_Indian_Hyderabad_Sample.csv
```

The backend handles authentication, transaction processing, financial calculations, machine learning, forecasting, and AI services.

The frontend provides the user interface, dashboards, visualisations, financial simulations, and AI assistant.

## Getting Started

Follow these instructions to run SpendWise AI on your local machine.

### Prerequisites

Install the following tools before starting:

- Python
- Node.js and npm
- Git
- VS Code (optional)
- Docker Desktop (only if using Docker)

### 1. Clone the Repository

```bash
git clone https://github.com/Jashwanthankadi/SpendWise-AI.git
cd SpendWise-AI
```

### 2. Run the Backend

Open a terminal in the project directory.

Navigate to the backend folder:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate the environment on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

For Windows Command Prompt:

```cmd
venv\Scripts\activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI backend:

```bash
uvicorn app.main:app --reload --port 8000
```

The backend will run at:

http://127.0.0.1:8000

Interactive API documentation:

http://127.0.0.1:8000/docs

### 3. Run the Frontend

Open a second terminal.

Navigate to the frontend folder from the project root:

```bash
cd frontend
```

Install the dependencies:

```bash
npm install
```

If the project includes the `.env.local.example` file, copy it to `.env.local`:

Windows:

```cmd
copy .env.local.example .env.local
```

Linux/macOS:

```bash
cp .env.local.example .env.local
```

Start the development server:

```bash
npm run dev
```

The frontend will run at:

http://localhost:3000

Open the URL in your browser to access SpendWise AI.

## Running with Docker

SpendWise AI can also be started using Docker Compose.

Make sure Docker Desktop is installed and running.

From the project root, execute:

```bash
docker compose up --build
```

The services will be available at:

| Service | Address |
|---|---|
| Frontend | http://localhost:3000 |
| Backend | http://localhost:8000 |
| API Documentation | http://localhost:8000/docs |
| PostgreSQL | localhost:5432 |

Stop the containers using:

```bash
docker compose down
```

## Testing

The backend includes an end-to-end smoke test.

From the backend directory, run:

```bash
python tests/smoke_test.py
```

This test helps verify the main backend workflows, including authentication, transactions, analytics, behavioural scoring, anomaly detection, forecasting, goals, simulations, and AI services.

## Sample Data

The project includes a sample CSV file:

`SpendWise_Indian_Hyderabad_Sample.csv`

It can be used to explore transaction import and financial analysis features.

The CSV import supports flexible column ordering and case-insensitive headers.

Required columns:
- `date`
- `amount`
- `type` (`income` or `expense`)

Optional columns:
- `category`
- `merchant`
- `description`
- `payment_method`

Supported date formats:
- `YYYY-MM-DD`
- `MM/DD/YYYY`
- `DD/MM/YYYY`

## AI Configuration

SpendWise AI supports optional integration with the Anthropic API.

To enable AI-generated narratives, configure the `ANTHROPIC_API_KEY` environment variable using your own API key.

Without this key, the AI insights and assistant features use a deterministic template fallback.

This design ensures that the financial calculations are performed by the application's analytics layer. The AI layer explains the calculated results rather than acting as the source of financial numbers.

Never upload API keys, passwords, or secret environment files to GitHub.

## Important Design Principles

- Financial calculations are performed by deterministic application logic.
- Machine learning is used for anomaly detection and forecasting.
- AI is used to explain calculated financial insights.
- Financial simulations are clearly identified as hypothetical.
- Forecasting and anomaly detection account for minimum-data requirements.

## Known Limitations

- Single-currency support per user.
- No multi-user household accounts.
- No direct bank account integration such as Plaid.
- Forecasting and anomaly detection depend on sufficient historical transaction data.
- AI-generated narratives require an Anthropic API key; otherwise, template-based explanations are used.

These limitations are intentional design decisions to keep the project practical and achievable while demonstrating its core financial intelligence features.

## Future Enhancements

Possible future improvements include:

- Multi-currency financial analysis.
- Advanced financial forecasting models.
- More detailed spending recommendations.
- Additional financial visualisations.
- Bank integration.
- Improved personalised financial insights.

## Project Documentation

For the complete architecture, design decisions, and development rationale, refer to:

`spendwise_ai_project_plan.md`

## Author

**Jashwanth Ankadi**

GitHub: https://github.com/Jashwanthankadi

LinkedIn: https://www.linkedin.com/in/jashwanthi-ankadi-496a0832b/

--

**SpendWise AI – Understand Your Spending. Simulate Your Future. Make Smarter Financial Decisions.**
