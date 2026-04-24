# ADBMS - Project Kalma

A mental wellness web application for BatStateU 2nd-year IT students.

## Features

- User authentication (Register/Login)
- Dashboard with task management
- Calendar integration
- Mood tracking
- Wellness tips and daily quotes
- Simple games for stress relief

## Tech Stack

- **Backend:** Flask (Python)
- **Database:** SQLite
- **Frontend:** HTML, CSS, JavaScript
- **Styling:** Custom CSS with responsive design

## Getting Started

### Prerequisites

- Python 3.8+
- Virtual environment

### Installation

1. Clone the repository
2. Create and activate virtual environment:
   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate
   ```

3. Install dependencies:
   ```powershell
   pip install flask psycopg2-binary python-dotenv
   ```

4. Run the application:
   ```powershell
   python app.py
   ```

5. Open your browser at `http://127.0.0.1:5000`

## Project Structure

```
├── app.py              # Main Flask application
├── templates/          # HTML templates
├── static/             # CSS, JS, and static files
├── database/           # SQL schema and seed data
├── data/               # JSON data files
└── venv/               # Virtual environment
```

## License

This project is for educational purposes.