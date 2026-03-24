# Blog API

API REST pour la gestion d'articles de blog, développée avec Node.js et Express.

## Technologies utilisées

- **Runtime** : Node.js
- **Framework** : Express
- **Base de données** : PostgreSQL (via Replit)
- **Documentation** : Swagger UI

## Installation locale

```bash
# Cloner le dépôt
git clone https://github.com/VOTRE_USERNAME/blog-api.git
cd blog-api

# Installer les dépendances
npm install

# Démarrer le serveur
node app.js
```

Le serveur démarre sur `http://localhost:3000`

## URL de déploiement

```
https://835003f3-20c5-4f99-b016-7ac0bafdb6b0-00-2a5ukfg2u771m.spock.replit.dev
```

## Documentation Swagger

```
https://835003f3-20c5-4f99-b016-7ac0bafdb6b0-00-2a5ukfg2u771m.spock.replit.dev/api-docs
```

---

## Endpoints

### Créer un article
**POST** `/api/articles`

Body (JSON) :
```json
{
  "titre": "Mon article",
  "contenu": "Contenu de l'article",
  "auteur": "Nom Auteur",
  "categorie": "Tech",
  "tags": ["node", "api"]
}
```

Réponse `201` :
```json
{
  "message": "Article créé avec succès",
  "id": 3
}
```

---

### Lister les articles
**GET** `/api/articles`

Filtres optionnels :
```
GET /api/articles?categorie=Tech
GET /api/articles?auteur=Jean Dupont
GET /api/articles?date=2026-03-24
```

Réponse `200` :
```json
[
  {
    "id": 1,
    "titre": "Mon article",
    "contenu": "Contenu...",
    "auteur": "Jean Dupont",
    "categorie": "Tech",
    "tags": ["node", "api"],
    "date": "2026-03-24T06:13:29.773Z"
  }
]
```

---

### Lire un article
**GET** `/api/articles/:id`

Exemple : `GET /api/articles/1`

Réponse `200` :
```json
{
  "id": 1,
  "titre": "Mon article",
  "contenu": "Contenu...",
  "auteur": "Jean Dupont",
  "categorie": "Tech",
  "tags": ["node", "api"],
  "date": "2026-03-24T06:13:29.773Z"
}
```

Réponse `404` si non trouvé :
```json
{ "error": "Article non trouvé" }
```

---

### Modifier un article
**PUT** `/api/articles/:id`

Body (JSON) :
```json
{
  "titre": "Titre modifié",
  "contenu": "Nouveau contenu",
  "categorie": "Science",
  "tags": ["mise à jour"]
}
```

Réponse `200` :
```json
{ "message": "Article modifié avec succès" }
```

---

### Supprimer un article
**DELETE** `/api/articles/:id`

Exemple : `DELETE /api/articles/1`

Réponse `200` :
```json
{ "message": "Article supprimé avec succès" }
```

---

### Rechercher un article
**GET** `/api/articles/search?query=texte`

Exemple : `GET /api/articles/search?query=node`

Recherche dans le **titre** et le **contenu** des articles.

Réponse `200` :
```json
[
  {
    "id": 3,
    "titre": "Mon premier article",
    "contenu": "Contenu de l'article",
    "auteur": "Jean Dupont",
    "categorie": "Tech",
    "tags": ["api", "node"],
    "date": "2026-03-24T06:13:29.773Z"
  }
]
```

---

## Codes HTTP utilisés

| Code | Signification |
|------|--------------|
| 200 | Succès |
| 201 | Création réussie |
| 400 | Requête mal formée (champ manquant) |
| 404 | Article non trouvé |
| 500 | Erreur serveur |

## Validation des entrées

- `titre` : obligatoire, non vide
- `contenu` : obligatoire, non vide
- `auteur` : obligatoire, non vide
- `categorie` : optionnel, défaut `"General"`
- `tags` : optionnel, tableau de chaînes, défaut `[]`

## Structure du projet

```
blog-api/
├── app.js        # Point d'entrée, routes, contrôleurs et BDD
├── package.json
└── README.md
```

## Auteur

Nathanaël Ottou — UE INF222
