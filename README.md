## 🚀 Démarrage rapide

### Prérequis

- Python 3.10
- [pip](https://pip.pypa.io/)
- (Facultatif) [Docker](https://www.docker.com/) si vous souhaitez utiliser le conteneur de développement

### Installation

1. Clonez ce dépôt :

   ```sh
   git clone <url-du-repo>
   cd mslearn-advanced-copilot
   ```

2. Installez les dépendances Python :

   ```sh
   pip install -r requirements.txt
   ```

### Lancer l’API

Démarrez le serveur FastAPI avec :

```sh
uvicorn main:app --reload
```

L’API sera disponible sur [http://localhost:8000](http://localhost:8000).  
La documentation interactive est accessible sur [http://localhost:8000/docs](http://localhost:8000/docs).

### Exécuter les tests

Pour lancer les tests unitaires :

```sh
pytest
```

ou pour tester uniquement le fichier principal :

```sh
pytest test_main.py
```

### Utilisation avec Docker (optionnel)

Vous pouvez aussi utiliser le conteneur de développement fourni :

```sh
docker build -t weather-api .
docker run -p 8000:8000