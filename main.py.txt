import os
from fastapi import FastAPI
from sqlalchemy import create_engine, text

# Читаем данные для подключения к базе из переменных окружения
DB_URL = os.getenv("DATABASE_URL")

# Render может давать строку начинающуюся с postgres://, а SQLAlchemy ждет postgresql://
if DB_URL and DB_URL.startswith("postgres://"):
    DB_URL = DB_URL.replace("postgres://", "postgresql://", 1)

# Создаем "движок" базы данных
engine = create_engine(DB_URL)

# Создаем приложение FastAPI
app = FastAPI()

# Простой тестовый маршрут
@app.get("/")
def read_root():
    return {"message": "Финансовый сервер Б746 работает!"}

# Тестовый маршрут для проверки подключения к базе
@app.get("/test-db")
def test_db():
    try:
        with engine.connect() as conn:
            result = conn.execute(text("SELECT version()"))
            version = result.fetchone()
            return {"status": "success", "db_version": version[0]}
    except Exception as e:
        return {"status": "error", "message": str(e)}