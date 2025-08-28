# Test Simple de l'API ElectroShop

## 1. Démarrer le Backend

```bash
cd electropro-backend-esm
npm start
```

**Note :** Si MongoDB n'est pas installé, le serveur affichera un avertissement mais continuera à fonctionner.

## 2. Démarrer le Frontend

```bash
cd frontend
npm run dev
```

## 3. Tester l'API

### Test de santé
```bash
curl http://localhost:5000/api/health
```
**Résultat attendu :** `{"ok":true}`

### Test des catégories
```bash
curl http://localhost:5000/api/categories
```
**Résultat attendu :** Liste des catégories ou tableau vide

### Test des produits
```bash
curl http://localhost:5000/api/products
```
**Résultat attendu :** Liste des produits ou tableau vide

## 4. Tester le Frontend

1. Ouvrir http://localhost:5173 dans le navigateur
2. Vérifier que la page se charge
3. Aller sur la page d'ajout de produit
4. Vérifier que les catégories se chargent

## 5. Problèmes courants

### Backend ne démarre pas
- Vérifier que le port 5000 est libre
- Vérifier que Node.js est installé
- Vérifier que les dépendances sont installées (`npm install`)

### Frontend ne démarre pas
- Vérifier que le port 5173 est libre
- Vérifier que les dépendances sont installées (`npm install`)

### Erreur de catégories
- Vérifier que l'API backend fonctionne
- Vérifier la console du navigateur pour les erreurs
- Vérifier que le champ `nom` est utilisé (pas `name`)

## 6. Vérification rapide

```bash
# Vérifier les ports utilisés
netstat -an | findstr ":5000\|:5173"

# Vérifier les processus Node.js
Get-Process | Where-Object {$_.ProcessName -like "*node*"}
```
