# 🚀 Démarrage Rapide - ElectroShop

## Prérequis
- Node.js installé
- MongoDB installé et démarré (optionnel pour les tests)

## 1. Installation des dépendances

### Backend
```bash
cd electropro-backend-esm
npm install
```

### Frontend
```bash
cd frontend
npm install
```

## 2. Initialisation de la base de données (optionnel)

Si MongoDB est installé :
```bash
cd electropro-backend-esm
npm run init-db
```

**Note :** Si MongoDB n'est pas installé, l'application fonctionnera en mode test sans persistance.

## 3. Démarrage des serveurs

### Terminal 1 - Backend
```bash
cd electropro-backend-esm
npm start
```
**URL :** http://localhost:5000

### Terminal 2 - Frontend
```bash
cd frontend
npm run dev
```
**URL :** http://localhost:5173

## 4. Test rapide

1. **Backend :** http://localhost:5000/api/health
   - Résultat attendu : `{"ok":true}`

2. **Frontend :** http://localhost:5173
   - Vérifier que la page se charge

3. **API Catégories :** http://localhost:5000/api/categories
   - Vérifier que les catégories sont récupérées

## 5. Test de l'ajout de produit

1. Aller sur http://localhost:5173
2. Se connecter en tant qu'admin
3. Aller sur la page d'ajout de produit
4. Vérifier que les catégories se chargent
5. Tester l'ajout d'un produit

## 6. Problèmes courants

### Ports déjà utilisés
```bash
# Vérifier les ports
netstat -an | findstr ":5000\|:5173"

# Tuer les processus si nécessaire
taskkill /F /PID <PID>
```

### Erreur de catégories
- Vérifier que le backend fonctionne
- Vérifier la console du navigateur
- Vérifier que le champ `nom` est utilisé (pas `name`)

### MongoDB non connecté
- L'application fonctionne en mode test
- Les données ne sont pas persistées
- Voir les logs du backend pour plus de détails

## 7. Structure des données

### Catégorie
```json
{
  "_id": "ObjectId",
  "nom": "Smartphones",
  "description": "Téléphones intelligents"
}
```

### Produit
```json
{
  "_id": "ObjectId",
  "nom": "iPhone 13 Pro",
  "prix": 999.99,
  "description": "Description du produit",
  "categorie": "ObjectId de la catégorie",
  "quantiteStock": 50,
  "images": []
}
```

## 8. Commandes utiles

```bash
# Vérifier les processus Node.js
Get-Process | Where-Object {$_.ProcessName -like "*node*"}

# Vérifier les ports
netstat -an | findstr ":5000\|:5173"

# Redémarrer le backend
cd electropro-backend-esm && npm start

# Redémarrer le frontend
cd frontend && npm run dev
```

## ✅ Vérification finale

- [ ] Backend accessible sur http://localhost:5000
- [ ] Frontend accessible sur http://localhost:5173
- [ ] API de santé fonctionne
- [ ] Catégories se chargent dans le formulaire
- [ ] Formulaire d'ajout de produit fonctionne
- [ ] Upload d'images fonctionne
