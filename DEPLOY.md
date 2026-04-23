# 🚀 DÉPLOIEMENT SMARTECH API — Guide complet

## ÉTAPE 1 — MongoDB Atlas (5 min)

1. Aller sur **https://cloud.mongodb.com**
2. Créer un compte gratuit
3. Créer un cluster **M0 (gratuit)**
4. Database Access → Add user :
   - Username: `smartech`
   - Password: générer un mot de passe fort
   - Role: **Atlas Admin**
5. Network Access → Add IP Address → **Allow access from anywhere** (0.0.0.0/0)
6. Connect → Drivers → copier l'URI :
   ```
   mongodb+srv://smartech:<password>@cluster0.xxxxx.mongodb.net/smartech?retryWrites=true&w=majority
   ```

---

## ÉTAPE 2 — Railway (3 min)

1. Aller sur **https://railway.app**
2. Login avec GitHub
3. New Project → **Deploy from GitHub repo** (ou "Deploy from local")
4. Glisser-déposer le dossier `smartech-api`
5. Variables d'environnement → Add all :

```
MONGODB_URI=mongodb+srv://smartech:VOTRE_MDP@cluster0.xxxxx.mongodb.net/smartech
JWT_SECRET=SmartechJWT2026_ChangeThis_Min32Chars!
NODE_ENV=production
PORT=5000
ALLOWED_ORIGINS=*
```

6. Deploy → attendre 2 min
7. Settings → Domains → Generate Domain → copier l'URL
   Ex: `https://smartech-api-production.up.railway.app`

---

## ÉTAPE 3 — Initialiser la base (1 min)

Dans Railway → votre projet → Terminal :
```bash
npm run seed
```

Résultat :
```
Créé: Klein LONDO OKOUNDE
Créé: Lionel BIROUGOU MADOUMA
... (7 comptes)
Mot de passe par défaut: Smartech@2026!
```

---

## ÉTAPE 4 — Connecter le frontend (30 sec)

Ouvrir `smartech_intranet_v4.html` et changer la ligne :
```javascript
window.SMARTECH_API_URL = window.SMARTECH_API_URL || null;
```
par :
```javascript
window.SMARTECH_API_URL = 'https://smartech-api-production.up.railway.app/api';
```

---

## VÉRIFICATION

Ouvrir dans le navigateur :
```
https://votre-url.railway.app/api/health
```

Réponse attendue :
```json
{
  "status": "ok",
  "app": "SMARTECH ERP API v2.0",
  "env": "production"
}
```

---

## COMPTES PAR DÉFAUT

| Email | Mot de passe | Rôle |
|-------|-------------|------|
| klein.londo@smartech-industrie.fr | Smartech@2026! | DG |
| lionel.birougou@smartech-industrie.fr | Smartech@2026! | Admin |
| oneil.birougou@smartech-industrie.fr | Smartech@2026! | DG |
| doriva.bamba@smartech-industrie.fr | Smartech@2026! | Technique |
| fride.eyene@smartech-industrie.fr | Smartech@2026! | Opérations |
| kelch.ilambi@smartech-industrie.fr | Smartech@2026! | Finance |
| victorien.ndjaloya@smartech-industrie.fr | Smartech@2026! | Commercial |

⚠️ **Changez les mots de passe après la première connexion !**

---

## ALTERNATIVE — Render.com (aussi gratuit)

1. https://render.com → New Web Service
2. Connect GitHub ou Upload
3. Build Command: `npm install`
4. Start Command: `npm start`
5. Environment Variables: mêmes que Railway
