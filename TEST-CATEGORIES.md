# 🧪 Guide de Test - Chargement des Catégories

## 🎯 Objectif
Vérifier que les catégories se chargent et s'affichent correctement dans le composant ProductList.

## 🔍 Tests à Effectuer

### Test 1: Vérification de l'API Backend
```bash
# 1. Démarrer le backend
cd electropro-backend-esm
npm start

# 2. Tester l'API de santé
curl http://localhost:5000/api/health

# 3. Tester l'API des catégories
curl http://localhost:5000/api/categories

# 4. Tester l'API des produits
curl http://localhost:5000/api/products
```

### Test 2: Vérification du Frontend
```bash
# 1. Démarrer le frontend
cd frontend
npm run dev

# 2. Ouvrir http://localhost:5173 dans le navigateur
# 3. Aller sur la page des produits
# 4. Vérifier le dropdown des catégories
```

## 📋 Checklist de Vérification

### ✅ Backend
- [ ] Serveur démarre sans erreur sur le port 5000
- [ ] API de santé répond avec `{"ok":true}`
- [ ] API des catégories répond avec un tableau
- [ ] API des produits répond avec un tableau

### ✅ Frontend
- [ ] Page se charge sans erreur
- [ ] Console du navigateur ne montre pas d'erreurs
- [ ] Dropdown des catégories s'affiche
- [ ] Message "Chargement..." apparaît initialement
- [ ] Les catégories se chargent et s'affichent
- [ ] Le filtre par catégorie fonctionne

### ✅ Interface Utilisateur
- [ ] Indicateur de chargement visible pendant le chargement
- [ ] Dropdown désactivé pendant le chargement
- [ ] Catégories listées dans le dropdown
- [ ] Sélection d'une catégorie filtre les produits
- [ ] Statistiques affichent le nombre de produits et catégories

## 🚨 Problèmes Courants et Solutions

### Problème 1: "Chargement..." reste affiché
**Cause :** Les catégories ne se chargent pas
**Solution :**
- Vérifier la console du navigateur
- Vérifier que le backend fonctionne
- Vérifier l'URL de l'API dans la configuration

### Problème 2: Dropdown vide
**Cause :** Aucune catégorie dans la base de données
**Solution :**
- Ajouter des catégories via l'interface admin
- Vérifier la base de données
- Exécuter le script d'initialisation

### Problème 3: Erreur "Network Error"
**Cause :** Problème de connexion au backend
**Solution :**
- Vérifier que le backend est démarré
- Vérifier le port 5000
- Vérifier la configuration CORS

### Problème 4: Erreur "Unauthorized"
**Cause :** Problème d'authentification
**Solution :**
- Se connecter en tant qu'admin
- Vérifier le token JWT
- Vérifier les permissions

## 🔧 Debugging

### 1. Console du Navigateur
Ouvrir F12 et vérifier :
```javascript
// Rechercher ces messages :
"Réponse catégories:"
"Réponse produits:"
"Erreur lors du chargement des catégories:"
"Erreur lors du chargement des produits:"
```

### 2. Console du Backend
Vérifier les logs :
```bash
# Rechercher ces messages :
"✅ Serveur (ESM) sur http://localhost:5000"
"✅ MongoDB connecté"
"GET /api/categories"
"GET /api/products"
```

### 3. Test des Endpoints
```bash
# Test avec curl
curl -v http://localhost:5000/api/categories
curl -v http://localhost:5000/api/products

# Vérifier les headers de réponse
# Vérifier le code de statut HTTP
# Vérifier le contenu de la réponse
```

## 📊 Données de Test

### Catégories attendues
```json
[
  {
    "_id": "ObjectId",
    "nom": "Smartphones",
    "description": "Téléphones intelligents et mobiles"
  },
  {
    "_id": "ObjectId", 
    "nom": "Ordinateurs",
    "description": "PC, laptops et accessoires"
  }
]
```

### Produits attendus
```json
[
  {
    "_id": "ObjectId",
    "nom": "iPhone 13 Pro",
    "prix": 999.99,
    "description": "Smartphone Apple",
    "categorie": "ObjectId de la catégorie",
    "quantiteStock": 50,
    "images": []
  }
]
```

## ✅ Critères de Succès

- [ ] Le dropdown des catégories se charge en moins de 3 secondes
- [ ] Toutes les catégories de la base de données sont affichées
- [ ] Le filtre par catégorie fonctionne correctement
- [ ] Les statistiques affichent les bonnes informations
- [ ] Aucune erreur dans la console du navigateur
- [ ] Aucune erreur dans la console du backend

## 🚀 Prochaines Étapes

Une fois les catégories fonctionnelles :
1. Tester l'ajout de produits avec catégories
2. Tester la modification de produits
3. Tester la suppression de produits
4. Tester la recherche et le filtrage
5. Tester l'ajout au panier
