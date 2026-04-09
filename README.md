# VogueVue — Plateforme touristique & hôtelière

Application web **Django** pour la découverte d’hôtels, la gestion des réservations et l’**analyse de réputation** à partir des avis (machine learning + mode démo). Le tableau de bord d’administration **Volt** est disponible sous `/volt/`.

Projet académique (année 2025–2026).

---

## Contenu du projet

### Site public (`voguevue`)

- **Pages** : accueil, à propos, voyages / services, blog, contact (enregistrement des messages en base).
- **Comptes** : inscription, connexion, déconnexion, profil (utilisateur Django + numéro de contact étendu).
- **Hôtels** : liste avec filtres ville / budget, détail, création / édition / suppression.
- **Chambres & réservations** : gestion des chambres, réservations, option « réserver la chambre la moins chère » pour un hôtel.
- **Avis** : création d’avis par hôtel, liste des avis, analyse de sentiment sur le texte (modèle **scikit-learn** chargé depuis un fichier `.pkl` si présent, sinon règles de secours).
- **Réputation** : agrégation des avis avec un prédicteur **TF-IDF + régression logistique** (`hotel_review_tfidf_logreg.pkl` à la racine du projet ou chemins prévus dans `voguevue/views.py`). Si aucun fichier modèle n’est trouvé, un **mode démo** (mots-clés / heuristiques) prend le relais. Page dédiée « reputation analysis » et **API JSON** (`predict-reputation`).
- **Chatbot** (interface sur la page d’accueil) : le front appelle l’API **OpenAI** (`chatbot.js`) — il faut renseigner une clé API côté client pour l’activer.

### Tableau de bord admin Volt (`/volt/`)

Thème **admin_volt** : dashboard, transactions, paramètres, **CRUD hôtels** côté back-office, pages de démonstration (tables, composants UI), authentification et réinitialisation de mot de passe.

### Données

- Fichier d’exemple : `data/tripadvisor_hotel_reviews.csv` (jeu d’avis type TripAdvisor, utile pour entraînement / tests hors ligne).

### DevOps & script IA

- **Jenkins** (`Jenkinsfile`) : checkout, environnement virtuel Windows, installation des dépendances, analyse **SonarQube**, exécution de `scrape_console.py`.
- **`scrape_console.py`** : récupération du log de build Jenkins, détection de lignes d’erreur, envoi du résumé à **Google Gemini** pour une analyse textuelle. **À configurer avec une clé API via variable d’environnement** (ne pas commiter de secrets).

---

## Stack technique

| Domaine | Choix |
|--------|--------|
| Framework | Django **3.2** (`requirements.txt`) |
| Base de données | **SQLite** par défaut (`db.sqlite3`) ; **MySQL** optionnel (`USE_MYSQL=1` + variables `MYSQL_*` dans `hackathon/settings.py`) |
| ML / données | **scikit-learn**, **pandas**, **NumPy** ; fichiers **pickle / joblib** pour réputation et sentiment |
| Autres deps déclarées | **TensorFlow**, **google-generativeai** (ex. script Gemini ; TensorFlow peut servir à des notebooks ou extensions non présentes dans les vues principales) |
| Front | Templates Django, CSS/JS statiques |

---

## Installation locale

### Prérequis

- Python **3.8+**
- `pip` (virtualenv recommandé)
- MySQL uniquement si vous activez `USE_MYSQL=1`

### Étapes

```bash
cd ProjetIA-main   # ou le nom de votre clone
python -m venv venv
source venv/bin/activate   # Linux / macOS
# ou : venv\Scripts\activate   sous Windows

pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser   # optionnel (admin Django + /volt/)
python manage.py runserver
```

- Application : **http://127.0.0.1:8000/**
- Admin Django : **http://127.0.0.1:8000/admin/**
- Volt : **http://127.0.0.1:8000/volt/**

### MySQL (optionnel)

Définir par exemple :

```bash
export USE_MYSQL=1
export MYSQL_DATABASE=voguevue_db
export MYSQL_USER=votre_user
export MYSQL_PASSWORD=votre_mot_de_passe
export MYSQL_HOST=127.0.0.1
export MYSQL_PORT=3306
```

Puis créer la base et lancer `migrate`.

### Modèle de réputation (optionnel)

Pour utiliser le modèle entraîné plutôt que le mode démo, placer **`hotel_review_tfidf_logreg.pkl`** à la racine du projet (à côté de `manage.py`) ou aux emplacements testés dans `voguevue/views.py` (voir classe `HotelReputationPredictor`).

---

## Tests

```bash
python manage.py test
```

---

## Structure du dépôt (aperçu)

```
ProjetIA-main/
├── hackathon/           # Projet Django (settings, urls)
├── voguevue/            # App principale (modèles, vues, URLs, prédicteur réputation)
├── admin-dashboard/     # Thème Volt (admin_volt)
├── templates/
├── static/
├── data/                # CSV exemple
├── manage.py
├── requirements.txt
├── Jenkinsfile
├── scrape_console.py
└── README.md
```

---

## Licence / usage

Projet académique — usage pédagogique. Vérifier les conditions de votre établissement avant toute réutilition commerciale.
