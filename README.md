# Flask Todo App

This is a simple **Flask-based Todo App** that demonstrates CRUD operations using **Flask-SQLAlchemy**.

## 🚀 Features
- Add new todos
- View all todos
- Update existing todos
- Delete todos
- Stores data in an SQLite database

## 🛠 Tech Stack
- **Flask** – Web framework
- **Flask-SQLAlchemy** – ORM for database operations
- **SQLite** – Local database

## 📂 Project Structure
```
.
├── app.py             # Main Flask application
├── requirements.txt   # Python dependencies
├── templates/         # Jinja2 HTML templates
├── static/            # Static files (CSS, JS)
├── instance/          # SQLite database file will be created here
└── venv/              # Virtual environment (not pushed to GitHub)
```

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/ravimani1001/Flask-todo.git
cd Flask-todo
```

### 2️⃣ Create Virtual Environment
```bash
python -m venv venv
venv\Scripts\activate 
# on Mac : source venv/bin/activate
```

### 3️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```

### 4️⃣ Run the App
```bash
python app.py
```
Flask will run at: [http://127.0.0.1:8000](http://127.0.0.1:8000)


