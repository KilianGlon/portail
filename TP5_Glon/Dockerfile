# Image de base Python versionnee pour des builds reproductibles
FROM python:3.12-slim

# Cree un utilisateur non privilegie (UID fixe)
RUN useradd --create-home --uid 10001 portail

# Repertoire de travail de l'application
WORKDIR /app

# Copie et installe d'abord les dependances pour profiter du cache Docker
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copie ensuite le code de l'application avec les bons droits
COPY --chown=portail:portail . .

# Le processus applicatif ne tourne pas en root
USER portail

# Port ecoute par Gunicorn
EXPOSE 8000

# Lance l'application Flask avec Gunicorn
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "portail:app"]
