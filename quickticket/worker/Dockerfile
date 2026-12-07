FROM python:3.12-slim

WORKDIR /app

# Dependances d'abord : ce layer ne change pas tant que requirements.txt ne bouge pas.
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Code applicatif ensuite (worker.py).
COPY . .

# Pas d'EXPOSE : le worker n'ecoute sur aucun port (cf. partie 1.2).
CMD ["python", "worker.py"]
