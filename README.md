# 🏗️ Construction Tracking System

A modern, scalable web-based application for tracking and managing construction site data, resources, and progress in real-time. Built with Flask and SQLite, this system provides comprehensive insights into labor allocation, material usage, and project completion rates.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Quick Start](#quick-start)
- [API Endpoints](#api-endpoints)
- [Database Schema](#database-schema)
- [Project Structure](#project-structure)
- [Configuration](#configuration)
- [Docker Deployment](#docker-deployment)
- [Development](#development)
- [Logging & Monitoring](#logging--monitoring)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)
- [License](#license)

---

## 🎯 Overview

The **Construction Tracking System** is designed to streamline construction project management by providing a centralized platform for monitoring:
- **Labor Management**: Track labor count and allocation across different days
- **Material Tracking**: Monitor cement and steel consumption
- **Progress Monitoring**: Track project completion percentage
- **Data Analytics**: Generate comprehensive reports with aggregate statistics

This system is ideal for:
- Construction site managers
- Project supervisors
- Resource planners
- Construction companies managing multiple sites

---

## ✨ Key Features

### 📊 Real-time Data Tracking
- Add daily construction site data (labor, materials, progress)
- Retrieve complete historical records
- Track multiple metrics simultaneously

### 📈 Advanced Reporting
- Generate comprehensive project statistics
- Calculate total labor hours and material usage
- Compute average project progress
- Aggregate data across all recorded entries

### 🔍 Persistent Storage
- SQLite database for reliable data persistence
- Structured schema with automatic ID generation
- Transaction-based operations for data integrity

### 📝 Comprehensive Logging
- Automatic system event logging
- Separate log file management
- Timestamped entries with severity levels

### 🐳 Docker Support
- Pre-configured Docker environment
- Docker Compose for easy deployment
- Volume management for data persistence

### 🛡️ RESTful API
- Clean, intuitive API endpoints
- JSON request/response format
- Standard HTTP methods (GET, POST)

---

## 🏗️ Architecture

### Technology Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| **Framework** | Flask | Latest |
| **Database** | SQLite 3 | Built-in |
| **Runtime** | Python | 3.10+ |
| **Container** | Docker | Latest |
| **Logging** | Python logging | Built-in |

### System Design

```
┌─────────────────────────────────────────────────┐
│         Web Client / API Consumer               │
└────────────────┬────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────┐
│        Flask Application (Port 5000)            │
│  - Route handling                               │
│  - Request validation                           │
│  - Response formatting                          │
└────────────────┬────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────┐
│     Application Layer (Models & Reports)        │
│  - Data insertion                               │
│  - Data retrieval                               │
│  - Report generation                            │
└────────────────┬────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────┐
│      Database Layer (SQLite)                    │
│  - site_data table                              │
│  - CRUD operations                              │
│  - Connection management                        │
└─────────────────────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────┐
│     Persistent Storage (data/site.db)           │
│  - Daily construction records                   │
│  - Historical data                              │
└─────────────────────────────────────────────────┘
```

---

## 📦 Prerequisites

Before running the Construction Tracking System, ensure you have:

### System Requirements
- **Operating System**: Windows, macOS, or Linux
- **RAM**: Minimum 512MB (1GB recommended)
- **Disk Space**: 100MB minimum

### Software Requirements
- **Python** 3.10 or higher
- **pip** (Python package manager)
- **Docker** (optional, for containerized deployment)
- **Docker Compose** (optional, for multi-container setup)

### Verify Installations
```bash
# Check Python version
python --version

# Check pip version
pip --version

# Check Docker (optional)
docker --version
docker-compose --version
```

---

## 💻 Installation & Setup

### Step 1: Clone or Download the Repository

```bash
cd c:\Users\hp\OneDrive\Desktop\ConstructionTrackingSystem
```

### Step 2: Create a Virtual Environment (Recommended)

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Create Required Directories

```bash
# Create data directory for SQLite database
mkdir data

# Create logs directory for application logs
mkdir logs
```

### Step 5: Initialize the Environment File

Create a `.env` file in the project root (if needed for future configurations):

```bash
# .env
FLASK_ENV=development
FLASK_APP=app/app.py
DATABASE_PATH=data/site.db
LOG_PATH=logs/system.log
```

### Step 6: Verify Installation

```bash
python -c "import flask; print('Flask installed successfully')"
```

---

## 🚀 Quick Start

### Run the Application

```bash
# Navigate to project directory
cd ConstructionTrackingSystem

# Activate virtual environment (if used)
venv\Scripts\activate

# Start the Flask application
python app/app.py
```

**Expected Output:**
```
WARNING in app.run() This is a development server. Do not use it in production applications.
 * Running on http://0.0.0.0:5000
```

The application will be accessible at `http://localhost:5000`

### Health Check

```bash
# Test if server is running
curl http://localhost:5000/
```

**Expected Response:**
```json
{"status": "Construction Tracking System Running"}
```

---

## 🔌 API Endpoints

### 1. **Health Check**
Check if the application is running and accessible.

```http
GET /
```

**Response (200 OK):**
```json
{
  "status": "Construction Tracking System Running"
}
```

---

### 2. **Add Construction Data**
Record new daily construction site data.

```http
POST /add
Content-Type: application/json

{
  "date": "2024-01-15",
  "labor": 45,
  "cement": 250.5,
  "steel": 180.25,
  "progress": 35.5
}
```

**Parameters:**
| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `date` | String | Date of the entry (YYYY-MM-DD format) | "2024-01-15" |
| `labor` | Integer | Number of laborers on-site | 45 |
| `cement` | Float | Amount of cement used (in metric tons) | 250.5 |
| `steel` | Float | Amount of steel used (in metric tons) | 180.25 |
| `progress` | Float | Project completion percentage (0-100) | 35.5 |

**Response (200 OK):**
```json
{
  "message": "Data added successfully"
}
```

**Example cURL:**
```bash
curl -X POST http://localhost:5000/add \
  -H "Content-Type: application/json" \
  -d '{
    "date": "2024-01-15",
    "labor": 45,
    "cement": 250.5,
    "steel": 180.25,
    "progress": 35.5
  }'
```

---

### 3. **Retrieve All Data**
Get complete historical records of all construction entries.

```http
GET /data
```

**Response (200 OK):**
```json
[
  [1, "2024-01-15", 45, 250.5, 180.25, 35.5],
  [2, "2024-01-16", 48, 280.0, 195.75, 38.2],
  [3, "2024-01-17", 42, 220.5, 165.50, 41.0]
]
```

**Response Format:**
Each entry is an array: `[id, date, labor_count, cement_used, steel_used, progress_percent]`

**Example cURL:**
```bash
curl http://localhost:5000/data
```

---

### 4. **Generate Report**
Get aggregated statistics and comprehensive project analysis.

```http
GET /report
```

**Response (200 OK):**
```json
{
  "total_entries": 3,
  "total_labor": 135,
  "total_cement": 751.0,
  "total_steel": 541.5,
  "average_progress": 38.23333333333333
}
```

**Report Metrics:**
| Field | Description | Calculation |
|-------|-------------|-------------|
| `total_entries` | Number of recorded days | Count of all records |
| `total_labor` | Cumulative labor count | Sum of all labor entries |
| `total_cement` | Total cement consumed | Sum of all cement entries |
| `total_steel` | Total steel consumed | Sum of all steel entries |
| `average_progress` | Average project progress | Mean of all progress values |

**Example cURL:**
```bash
curl http://localhost:5000/report
```

---

## 📊 Database Schema

### Table: `site_data`

The system uses a single primary table to store all construction site information.

```sql
CREATE TABLE site_data (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    date TEXT,
    labor_count INTEGER,
    cement_used REAL,
    steel_used REAL,
    progress_percent REAL
)
```

### Column Definitions

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | Unique identifier for each record |
| `date` | TEXT | NOT NULL (implicit) | Date of the entry (YYYY-MM-DD format) |
| `labor_count` | INTEGER | NOT NULL (implicit) | Number of workers on that day |
| `cement_used` | REAL | NOT NULL (implicit) | Cement consumption in metric tons |
| `steel_used` | REAL | NOT NULL (implicit) | Steel consumption in metric tons |
| `progress_percent` | REAL | NOT NULL (implicit) | Project progress percentage (0-100) |

### Sample Data

```sql
INSERT INTO site_data (date, labor_count, cement_used, steel_used, progress_percent)
VALUES 
  ('2024-01-15', 45, 250.5, 180.25, 35.5),
  ('2024-01-16', 48, 280.0, 195.75, 38.2),
  ('2024-01-17', 42, 220.5, 165.50, 41.0);
```

### Database Location
- **Path**: `data/site.db`
- **Type**: SQLite 3
- **Size**: Grows with data entries (typically < 1MB for thousands of records)

---

## 📁 Project Structure

```
ConstructionTrackingSystem/
│
├── app/                          # Main application package
│   ├── __init__.py              # Python package initializer (optional)
│   ├── app.py                   # Flask application & route definitions
│   ├── database.py              # Database connection & initialization
│   ├── models.py                # Data models & CRUD operations
│   ├── report.py                # Report generation logic
│   └── logger.py                # Logging configuration
│
├── data/                         # Data directory
│   └── site.db                  # SQLite database (auto-created)
│
├── logs/                         # Logs directory
│   └── system.log               # Application logs (auto-created)
│
├── Dockerfile                    # Docker image configuration
├── docker-compose.yml           # Docker Compose orchestration
├── requirements.txt             # Python dependencies
├── .env                         # Environment variables (optional)
└── README.md                    # This file
```

### File Descriptions

#### `app/app.py`
Main Flask application file containing:
- Flask app initialization
- Database initialization on startup
- All route definitions (@app.route decorators)
- Request/response handling

#### `app/database.py`
Database management module:
- SQLite connection setup
- Database initialization with schema creation
- Connection pooling functions
- Database path configuration

#### `app/models.py`
Data manipulation module:
- `insert_data()`: Add new construction records
- `get_all_data()`: Retrieve all records from database
- Database query execution
- Cursor management

#### `app/report.py`
Report generation module:
- `generate_report()`: Create aggregate statistics
- Calculations for totals and averages
- Data aggregation functions

#### `app/logger.py`
Logging configuration:
- Log file setup and management
- Log format configuration
- Logger instance creation
- Log directory auto-creation

#### `Dockerfile`
Container image definition:
- Base image: Python 3.10-slim
- Dependency installation
- Application code copying
- Container startup command

#### `docker-compose.yml`
Multi-container orchestration:
- Service definition
- Port mapping (5000:5000)
- Volume configuration for data & logs persistence
- Environment file loading

#### `requirements.txt`
Python dependencies:
- Flask: Web framework

---

## ⚙️ Configuration

### Flask Configuration

The application uses default Flask settings optimized for development. For production deployment, modify `app.py`:

```python
# For production
app.run(
    host="0.0.0.0",
    port=5000,
    debug=False,
    threaded=True
)

# For development
app.run(
    host="0.0.0.0",
    port=5000,
    debug=True
)
```

### Database Configuration

Modify the database path in `app/database.py`:

```python
# Default location
DB_NAME = 'data/site.db'

# Custom location example
DB_NAME = '/var/lib/construction/site.db'
```

### Logging Configuration

Configure logging level in `app/logger.py`:

```python
# Available levels
logging.basicConfig(
    filename='logs/system.log',
    level=logging.DEBUG,      # DEBUG, INFO, WARNING, ERROR, CRITICAL
    format='%(asctime)s - %(levelname)s - %(message)s'
)
```

### Environment Variables

Create a `.env` file for environment-specific settings:

```bash
# Development environment
FLASK_ENV=development
FLASK_DEBUG=True
DATABASE_PATH=data/site.db

# Production environment
FLASK_ENV=production
FLASK_DEBUG=False
DATABASE_PATH=/var/lib/construction/site.db
```

---

## 🐳 Docker Deployment

### Prerequisites
- Docker Desktop installed and running
- Docker Compose installed

### Building the Docker Image

```bash
# Build the image
docker build -t construction-tracker:latest .

# Verify the image
docker images | grep construction-tracker
```

### Running with Docker

#### Option 1: Docker Compose (Recommended)

```bash
# Start the application
docker-compose up -d

# View logs
docker-compose logs -f app

# Stop the application
docker-compose down

# Restart the application
docker-compose restart
```

#### Option 2: Docker CLI

```bash
# Run the container
docker run -d \
  --name construction-tracker \
  -p 5000:5000 \
  -v $(pwd)/data:/app/data \
  -v $(pwd)/logs:/app/logs \
  --env-file .env \
  construction-tracker:latest

# View logs
docker logs -f construction-tracker

# Stop the container
docker stop construction-tracker
docker rm construction-tracker
```

### Volume Management

The Docker configuration persists:
- **Data**: `./data:/app/data` - SQLite database
- **Logs**: `./logs:/app/logs` - Application logs

Data and logs are automatically saved on your host machine.

### Accessing the Application

After starting with Docker:
```bash
# Health check
curl http://localhost:5000/

# Add data
curl -X POST http://localhost:5000/add \
  -H "Content-Type: application/json" \
  -d '{"date":"2024-01-15","labor":45,"cement":250.5,"steel":180.25,"progress":35.5}'
```

### Docker Troubleshooting

```bash
# Check running containers
docker ps

# Check container logs
docker logs construction-tracker

# Execute command in running container
docker exec construction-tracker bash

# Remove dangling images
docker image prune -a
```

---

## 🛠️ Development

### Setting Up Development Environment

```bash
# Clone/navigate to repository
cd ConstructionTrackingSystem

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Install additional dev tools (optional)
pip install pytest pytest-cov flake8 black
```

### Running Tests (Optional)

Create a `tests/test_app.py` file:

```python
import unittest
import json
from app.app import app

class TestConstructionTrackingApp(unittest.TestCase):
    def setUp(self):
        self.app = app
        self.client = self.app.test_client()

    def test_home_route(self):
        response = self.client.get('/')
        self.assertEqual(response.status_code, 200)
        self.assertIn(b'Construction Tracking System Running', response.data)

    def test_add_data_route(self):
        data = {
            "date": "2024-01-15",
            "labor": 45,
            "cement": 250.5,
            "steel": 180.25,
            "progress": 35.5
        }
        response = self.client.post('/add',
            data=json.dumps(data),
            content_type='application/json'
        )
        self.assertEqual(response.status_code, 200)

if __name__ == '__main__':
    unittest.main()
```

Run tests:
```bash
python -m pytest tests/
```

### Code Quality Tools

```bash
# Format code with Black
black app/

# Lint code with Flake8
flake8 app/

# Check coverage
pytest --cov=app tests/
```

### Development Workflow

1. **Feature Development**
   - Create feature branch
   - Develop and test
   - Commit changes

2. **Testing**
   - Run unit tests
   - Verify API endpoints with cURL
   - Check logs for errors

3. **Code Review**
   - Follow PEP 8 style guide
   - Use Black for formatting
   - Add docstrings to functions

4. **Deployment**
   - Test in Docker environment
   - Verify all endpoints
   - Update documentation

---

## 📝 Logging & Monitoring

### Log File Location
- **Path**: `logs/system.log`
- **Created**: Automatically when application starts
- **Format**: `%(asctime)s - %(levelname)s - %(message)s`

### Log Entries

Example log output:
```
2024-01-15 10:30:45,123 - INFO - Application started
2024-01-15 10:31:12,456 - INFO - New entry added: {'date': '2024-01-15', 'labor': 45, ...}
2024-01-15 10:32:05,789 - INFO - Report generated
```

### Monitoring Log Files

```bash
# View real-time logs (Windows)
Get-Content logs/system.log -Wait

# View real-time logs (Linux/macOS)
tail -f logs/system.log

# Filter specific logs
grep "ERROR" logs/system.log

# Count log entries
wc -l logs/system.log
```

### Log Rotation (Optional)

For production, implement log rotation in `app/logger.py`:

```python
from logging.handlers import RotatingFileHandler

handler = RotatingFileHandler(
    'logs/system.log',
    maxBytes=10485760,  # 10MB
    backupCount=10
)
logger.addHandler(handler)
```

---

## ✅ Best Practices

### Data Validation
```python
# Always validate input data
if not all(key in data for key in ['date', 'labor', 'cement', 'steel', 'progress']):
    return jsonify({"error": "Missing required fields"}), 400
```

### Error Handling
```python
try:
    insert_data(...)
except sqlite3.Error as e:
    logger.error(f"Database error: {e}")
    return jsonify({"error": "Database error"}), 500
```

### Database Optimization
- Index frequently queried columns
- Use transactions for multiple operations
- Close connections promptly

### Security Considerations
- Use prepared statements (SQL injection prevention)
- Validate all user inputs
- Implement authentication for sensitive operations
- Use HTTPS in production
- Sanitize log outputs

### Performance Tips
- Implement pagination for large datasets
- Cache frequently accessed data
- Use database indexes
- Monitor query performance

---

## 🐛 Troubleshooting

### Issue: "Port 5000 already in use"
```bash
# Windows: Find and kill process on port 5000
netstat -ano | findstr :5000
taskkill /PID <PID> /F

# Linux/macOS: Find and kill process
lsof -i :5000
kill -9 <PID>

# Alternative: Use different port
# Modify in app.py: app.run(port=5001)
```

### Issue: "Module not found" error
```bash
# Verify virtual environment is activated
# Reinstall dependencies
pip install -r requirements.txt

# Check Python path
python -c "import sys; print(sys.path)"
```

### Issue: Database file not found
```bash
# Create data directory
mkdir data

# Reinitialize database
python -c "from app.database import init_db; init_db()"
```

### Issue: Docker build fails
```bash
# Clear Docker cache
docker system prune -a

# Rebuild image
docker build --no-cache -t construction-tracker:latest .

# Check Docker logs
docker logs <container_id>
```

### Issue: Permission denied on logs directory
```bash
# Windows: Check folder permissions
# Linux/macOS: Fix permissions
chmod 755 logs/
chmod 644 logs/system.log
```

---

## 🚀 Future Enhancements

### Short-term (v1.1)
- [ ] Input data validation and error handling
- [ ] API authentication with JWT tokens
- [ ] Pagination for large datasets
- [ ] Data filtering and search capabilities
- [ ] Unit tests and test coverage

### Medium-term (v2.0)
- [ ] Web UI dashboard with charts and graphs
- [ ] User authentication and role-based access control
- [ ] Advanced reporting with PDF export
- [ ] Data visualization with Plotly/Chart.js
- [ ] Multiple site support
- [ ] Budget tracking and cost analysis

### Long-term (v3.0+)
- [ ] Machine learning for progress prediction
- [ ] Mobile application (iOS/Android)
- [ ] Real-time notifications
- [ ] Integration with project management tools
- [ ] Advanced analytics and forecasting
- [ ] Multi-tenancy support
- [ ] Cloud deployment (AWS/Azure/GCP)

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. **Fork the Repository**
   ```bash
   git clone https://github.com/yourusername/ConstructionTrackingSystem.git
   ```

2. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Commit Changes**
   ```bash
   git commit -m "Add feature: description of changes"
   ```

4. **Push to Branch**
   ```bash
   git push origin feature/your-feature-name
   ```

5. **Create Pull Request**
   - Describe changes clearly
   - Reference any related issues
   - Ensure tests pass

### Code Style Guidelines
- Follow PEP 8
- Use meaningful variable names
- Add docstrings to functions
- Write clear commit messages
- Keep functions focused and small

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

```
MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

---

## 📞 Support & Contact

For support, questions, or feedback:
- Create an issue on GitHub
- Contact the development team
- Check documentation and logs first

---

## 🙏 Acknowledgments

- Flask framework for web development
- SQLite for lightweight database management
- Docker for containerization
- Python community for excellent libraries

---

## 📊 Quick Reference

### API Quick Commands

```bash
# Add new entry
curl -X POST http://localhost:5000/add \
  -H "Content-Type: application/json" \
  -d '{"date":"2024-01-15","labor":45,"cement":250.5,"steel":180.25,"progress":35.5}'

# View all data
curl http://localhost:5000/data

# Generate report
curl http://localhost:5000/report

# Health check
curl http://localhost:5000/
```

### Docker Quick Commands

```bash
# Start application
docker-compose up -d

# View logs
docker-compose logs -f

# Stop application
docker-compose down

# Rebuild
docker-compose build --no-cache
```

### File Quick Links
- Application: [app/app.py](app/app.py)
- Models: [app/models.py](app/models.py)
- Database: [app/database.py](app/database.py)
- Reports: [app/report.py](app/report.py)
- Docker Config: [docker-compose.yml](docker-compose.yml)

---

**Last Updated**: January 2024
**Version**: 1.0.0
**Status**: Active Development

For the latest updates and releases, visit the project repository.
