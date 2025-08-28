# 🧪 Guide de Test - Ajout de Produits

## 🎯 Objectif
Vérifier que l'ajout de produits fonctionne correctement avec toutes les validations et la gestion d'erreurs.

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

# 4. Vérifier que l'endpoint d'ajout de produit existe
curl -X POST http://localhost:5000/api/products
```

### Test 2: Vérification du Frontend
```bash
# 1. Démarrer le frontend
cd frontend
npm run dev

# 2. Ouvrir http://localhost:5173 dans le navigateur
# 3. Se connecter en tant qu'admin
# 4. Aller sur la page d'ajout de produit
```

## 📋 Checklist de Vérification

### ✅ Prérequis
- [ ] Backend démarré sur le port 5000
- [ ] Frontend démarré sur le port 5173
- [ ] Utilisateur connecté avec rôle admin
- [ ] Au moins une catégorie existante dans la base de données
- [ ] Token JWT valide dans le localStorage

### ✅ Interface Utilisateur
- [ ] Page d'ajout de produit se charge sans erreur
- [ ] Formulaire affiche tous les champs requis
- [ ] Dropdown des catégories se charge et affiche les catégories
- [ ] Indicateur de chargement visible pendant le chargement des catégories
- [ ] Bouton d'ajout désactivé si aucune catégorie n'est disponible

### ✅ Validation des Champs
- [ ] Nom : validation de longueur (3-120 caractères)
- [ ] Prix : validation de valeur positive avec décimales
- [ ] Description : validation de longueur (max 1000 caractères)
- [ ] Catégorie : sélection obligatoire
- [ ] Stock : validation de valeur positive ou zéro
- [ ] Images : au moins une image requise

### ✅ Gestion des Images
- [ ] Sélection multiple d'images fonctionne
- [ ] Validation du type de fichier (images uniquement)
- [ ] Validation de la taille (max 5MB)
- [ ] Aperçu des images sélectionnées
- [ ] Suppression d'images individuelles
- [ ] Compteur d'images affiché

### ✅ Soumission du Formulaire
- [ ] Validation côté client avant envoi
- [ ] Données correctement formatées en FormData
- [ ] Token d'authentification inclus
- [ ] Gestion des états de chargement
- [ ] Messages de succès/erreur appropriés

## 🚨 Problèmes Courants et Solutions

### Problème 1: "Aucune catégorie disponible"
**Cause :** Base de données vide ou erreur de chargement
**Solution :**
- Vérifier que le backend fonctionne
- Créer des catégories via l'interface admin
- Vérifier la console pour les erreurs

### Problème 2: "Validation échouée"
**Cause :** Données ne respectent pas le schéma
**Solution :**
- Vérifier la longueur du nom (3-120 caractères)
- Vérifier que le prix est positif
- Vérifier que la description n'est pas vide
- Vérifier qu'une catégorie est sélectionnée

### Problème 3: "Non autorisé"
**Cause :** Problème d'authentification
**Solution :**
- Se reconnecter en tant qu'admin
- Vérifier le token JWT
- Vérifier les permissions utilisateur

### Problème 4: "Erreur de connexion"
**Cause :** Problème réseau ou backend
**Solution :**
- Vérifier que le backend est démarré
- Vérifier la configuration API
- Vérifier la console du navigateur

## 🔧 Debugging

### 1. Console du Navigateur
Ouvrir F12 et vérifier :
```javascript
// Rechercher ces messages :
"Réponse catégories:"
"Données envoyées:"
"Produit ajouté avec succès:"
"Erreur lors de l'ajout du produit:"
```

### 2. Console du Backend
Vérifier les logs :
```bash
# Rechercher ces messages :
"✅ Serveur (ESM) sur http://localhost:5000"
"✅ MongoDB connecté"
"POST /api/products"
"Validation error"
"Unauthorized"
```

### 3. Test des Endpoints
```bash
# Test avec curl (sans authentification)
curl -v -X POST http://localhost:5000/api/products \
  -H "Content-Type: application/json" \
  -d '{"nom":"Test","prix":99.99}'

# Résultat attendu: 401 Unauthorized
```

## 📊 Données de Test

### Produit valide
```json
{
  "nom": "iPhone 13 Pro Test",
  "prix": "999.99",
  "description": "Smartphone Apple de test pour validation",
  "categorie": "ID_DE_LA_CATEGORIE",
  "quantiteStock": "50"
}
```

### Produit invalide (pour tester la validation)
```json
{
  "nom": "A",  // Trop court
  "prix": "-10",  // Négatif
  "description": "",  // Vide
  "categorie": "",  // Non sélectionnée
  "quantiteStock": "-5"  // Négatif
}
```

## ✅ Critères de Succès

- [ ] Le formulaire se charge en moins de 3 secondes
- [ ] Les catégories se chargent et s'affichent
- [ ] La validation côté client fonctionne pour tous les champs
- [ ] Les images se sélectionnent et s'affichent correctement
- [ ] La soumission fonctionne avec des données valides
- [ ] Les messages d'erreur sont clairs et informatifs
- [ ] Le formulaire se réinitialise après succès
- [ ] Aucune erreur dans la console du navigateur
- [ ] Aucune erreur dans la console du backend

## 🚀 Scénarios de Test

### Scénario 1: Ajout de produit valide
1. Remplir tous les champs avec des données valides
2. Sélectionner au moins une image
3. Soumettre le formulaire
4. Vérifier le message de succès
5. Vérifier que le produit apparaît dans la liste

### Scénario 2: Test de validation
1. Tester chaque champ avec des valeurs invalides
2. Vérifier que les messages d'erreur s'affichent
3. Vérifier que le formulaire ne se soumet pas
4. Corriger les erreurs et vérifier qu'elles disparaissent

### Scénario 3: Test des images
1. Sélectionner des fichiers non-images
2. Sélectionner des images trop volumineuses
3. Sélectionner des images valides
4. Supprimer des images individuelles
5. Vérifier le compteur d'images

### Scénario 4: Test d'erreurs réseau
1. Arrêter le backend
2. Tenter d'ajouter un produit
3. Vérifier le message d'erreur
4. Redémarrer le backend
5. Réessayer l'ajout

## 📞 Support

Si les erreurs persistent :
1. Vérifier les logs du backend
2. Vérifier la console du navigateur
3. Vérifier la base de données
4. Tester avec des données minimales
5. Vérifier la configuration des middlewares
6. Consulter le guide de débogage des catégories
