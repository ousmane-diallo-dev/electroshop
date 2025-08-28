# 🐛 Guide de Débogage - Erreurs d'Ajout de Catégorie

## 🔍 Diagnostic des Erreurs

### 1. Vérifier la Console du Navigateur
Ouvrir les outils de développement (F12) et vérifier la console pour les erreurs :
```javascript
// Erreurs courantes à rechercher :
- "Network Error"
- "Request failed"
- "Unauthorized"
- "Validation failed"
```

### 2. Vérifier la Console du Backend
Dans le terminal du backend, rechercher les erreurs :
```bash
# Erreurs courantes :
- "MongoDB connection failed"
- "Validation error"
- "Unauthorized access"
- "Route not found"
```

## 🚨 Erreurs Courantes et Solutions

### Erreur 1: "Cette catégorie existe déjà"
**Cause :** Tentative d'ajouter une catégorie avec un nom déjà existant
**Solution :** 
- Vérifier que le nom est unique
- Utiliser un nom différent
- Vérifier la base de données pour les doublons

### Erreur 2: "Validation failed"
**Cause :** Les données ne respectent pas le schéma de validation
**Solution :**
- Nom : 2-120 caractères requis
- Description : max 500 caractères
- Vérifier que les champs ne sont pas vides

### Erreur 3: "Unauthorized"
**Cause :** L'utilisateur n'a pas les droits admin
**Solution :**
- Se connecter en tant qu'admin
- Vérifier le token JWT
- Vérifier le rôle de l'utilisateur

### Erreur 4: "MongoDB connection failed"
**Cause :** Base de données non accessible
**Solution :**
- Vérifier que MongoDB est démarré
- Vérifier l'URL de connexion
- Vérifier les permissions

## 🛠️ Tests de Diagnostic

### Test 1: Vérifier l'API de santé
```bash
curl http://localhost:5000/api/health
# Résultat attendu: {"ok":true}
```

### Test 2: Vérifier l'authentification
```bash
# Se connecter en tant qu'admin
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@example.com","password":"password"}'
```

### Test 3: Tester l'ajout de catégorie
```bash
# Avec token admin
curl -X POST http://localhost:5000/api/categories \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"nom":"Test Category","description":"Test Description"}'
```

## 🔧 Solutions par Type d'Erreur

### Erreur de Validation
```javascript
// Vérifier les données envoyées
const categoryData = {
  nom: "Nom de la catégorie",        // 2-120 caractères
  description: "Description optionnelle"  // max 500 caractères
};

// Validation côté client
if (!nom.trim() || nom.length < 2 || nom.length > 120) {
  toast.error("Nom invalide");
  return;
}
```

### Erreur d'Authentification
```javascript
// Vérifier le token
const token = localStorage.getItem("token");
if (!token) {
  // Rediriger vers la connexion
  return;
}

// Vérifier l'expiration du token
// Vérifier le rôle admin
```

### Erreur de Base de Données
```javascript
// Vérifier la connexion MongoDB
mongoose.connection.readyState
// 0 = déconnecté
// 1 = connecté
// 2 = connexion en cours
// 3 = déconnexion en cours
```

## 📋 Checklist de Vérification

- [ ] Backend démarré sur le port 5000
- [ ] MongoDB accessible et connecté
- [ ] Utilisateur connecté avec rôle admin
- [ ] Token JWT valide et non expiré
- [ ] Formulaire rempli correctement
- [ ] Validation côté client passée
- [ ] Validation côté serveur passée
- [ ] Base de données accessible en écriture

## 🚀 Test de Fonctionnement

1. **Démarrer le backend :**
   ```bash
   cd electropro-backend-esm
   npm start
   ```

2. **Démarrer le frontend :**
   ```bash
   cd frontend
   npm run dev
   ```

3. **Tester l'ajout de catégorie :**
   - Aller sur la page des catégories
   - Remplir le formulaire
   - Soumettre et vérifier les messages
   - Vérifier la console pour les erreurs

## 📞 Support

Si les erreurs persistent :
1. Vérifier les logs du backend
2. Vérifier la console du navigateur
3. Vérifier la base de données
4. Tester avec des données minimales
5. Vérifier la configuration des middlewares
