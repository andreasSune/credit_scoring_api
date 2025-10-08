# API de Scoring Automatique de Crédit – MLOps Project

##  Objectif
Automatiser le déploiement d’un modèle ML (XGBoost) pour prédire le score de crédit et l’exposer via une API REST avec FastAPI.

##  Approche
- Entraînement du modèle sur un jeu de données de crédit.
- Développement d’une API REST (FastAPI) pour servir le modèle.
- CI/CD automatisé avec **GitHub Actions**.
- Conteneurisation avec **Docker**.
- Suivi des performances via **MLflow**.

## Stack technique
`Python` • `FastAPI` • `XGBoost` • `Docker` • `MLflow` • `GitHub Actions`

##  Lancer le projet
```bash
# Build Docker
docker build -t credit_api .
# Run
docker run -p 8000:8000 credit_api
