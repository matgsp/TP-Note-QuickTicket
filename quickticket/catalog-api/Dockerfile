FROM python:3.12-slim

WORKDIR /app

# Dependances d'abord : ce layer ne change pas tant que requirements.txt ne bouge pas.
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Code applicatif ensuite (app.py, config.py, seed.py).
COPY . .

EXPOSE 8000

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
