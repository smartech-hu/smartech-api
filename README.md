# SMARTECH INDUSTRIE SAS — ERP API

Backend Node.js + Express + MongoDB pour l'intranet SMARTECH.

## Stack technique
- **Runtime** : Node.js 18+
- **Framework** : Express 4
- **Base de données** : MongoDB (via Mongoose)
- **Auth** : JWT (jsonwebtoken)
- **Sécurité** : Helmet, Rate limiting, CORS, bcryptjs
- **Validation** : Joi

## Installation

```bash
npm install
cp .env.example .env
# Remplir .env avec vos vraies valeurs
```

## Configuration (.env)

```env
MONGODB_URI=mongodb+srv://user:password@cluster.mongodb.net/smartech
JWT_SECRET=votre_secret_jwt_min_32_chars
PORT=5000
NODE_ENV=development
ALLOWED_ORIGINS=http://localhost:3000
```

## Démarrage

```bash
# Développement
npm run dev

# Production
npm start

# Initialiser la DB avec l'équipe SMARTECH
npm run seed
```

## Endpoints principaux

### Auth
| Méthode | Route | Description |
|---------|-------|-------------|
| POST | /api/auth/login | Connexion |
| POST | /api/auth/register | Créer un compte |
| GET | /api/auth/me | Profil connecté |
| PUT | /api/auth/change-password | Changer mot de passe |

### Projets
| Méthode | Route | Description |
|---------|-------|-------------|
| GET | /api/projets | Liste + filtres |
| GET | /api/projets/stats | KPIs dashboard |
| GET | /api/projets/:id | Détail |
| POST | /api/projets | Créer |
| PUT | /api/projets/:id | Modifier |
| PATCH | /api/projets/:id/avancement | Mettre à jour l'avancement |
| DELETE | /api/projets/:id | Supprimer |

### Clients, Devis, Contrats, SAV, Stock, Finance, Plan d'action
Mêmes patterns CRUD : GET / GET/:id / POST / PUT/:id / DELETE/:id

## Déploiement recommandé

- **API** : [Railway](https://railway.app) ou [Render](https://render.com) (gratuit)
- **DB** : [MongoDB Atlas](https://cloud.mongodb.com) (gratuit M0)
- **Frontend** : [Netlify](https://netlify.com) ou [Vercel](https://vercel.com)

## Sécurité
- Tokens JWT expirés automatiquement (7 jours)
- Mots de passe hashés avec bcrypt (salt 12)
- Rate limiting : 100 req/15min par IP
- Headers sécurisés via Helmet
- CORS restreint aux origines autorisées
