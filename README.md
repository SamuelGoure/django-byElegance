# byElegance API

API REST de catalogue produits pour une boutique : produits, catégories, filtres avancés, authentification JWT et documentation OpenAPI.

**Stack** : Python, Django 5, Django REST Framework, django-filter, Simple JWT, drf-spectacular, SQLite

## Fonctionnalités

- **CRUD complet** des produits et des catégories avec des `ViewSet` DRF et un routeur.
- **Filtres** par catégorie, fourchette de prix et disponibilité en stock ; tri par date, prix ou nom ; pagination.
- **Authentification JWT** (jeton d'accès de 30 minutes, jeton de rafraîchissement de 7 jours). La lecture est publique, l'écriture nécessite d'être connecté.
- **Documentation OpenAPI** générée automatiquement, consultable avec Swagger UI ou ReDoc.
- **Jeu de données de démonstration** via une commande de gestion.

## API

| Route | Description |
|---|---|
| `/api/products/` | Produits : liste, création, détail, modification, suppression |
| `/api/categories/` | Catégories |
| `/api/auth/token/` | Obtenir un jeton JWT |
| `/api/auth/token/refresh/` | Rafraîchir le jeton |
| `/api/docs/` | Swagger UI |
| `/api/redoc/` | ReDoc |

Exemple de filtre : `/api/products/?category=robes&min_price=20&max_price=80&in_stock=true&ordering=-price`

Plus de détails dans [`doc/API.md`](doc/API.md) et [`doc/AUTH.md`](doc/AUTH.md).

## Lancer le projet

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

export DJANGO_DEBUG=True
export DJANGO_SECRET_KEY="une-cle-secrete-locale"

python manage.py migrate
python manage.py seed_products   # données de démonstration
python manage.py runserver
```

| Variable | Rôle | Défaut |
|---|---|---|
| `DJANGO_SECRET_KEY` | Clé secrète Django | clé de développement |
| `DJANGO_DEBUG` | Mode debug | `False` |
| `DJANGO_ALLOWED_HOSTS` | Hôtes autorisés, séparés par des virgules | `localhost,127.0.0.1` |

## Tests

```bash
pytest
```

Les tests (pytest, pytest-django, model_bakery) couvrent l'accès public aux catégories et la combinaison des filtres catégorie, prix et stock.

## Auteur

**Samuel Gouré**, développeur full stack. [GitHub](https://github.com/SamuelGoure) | [LinkedIn](https://linkedin.com/in/samuel-goure)
