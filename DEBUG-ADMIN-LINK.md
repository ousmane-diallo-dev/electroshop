# 🔍 Debug - Lien Admin Manquant

## 📋 Problème
Le lien "👑 Admin" n'apparaît pas dans le header, même après connexion.

## 🔍 Diagnostic

### 1. **Vérifier l'état de connexion**
- [ ] Êtes-vous connecté ? (voir l'encadré jaune de debug)
- [ ] Le composant `AuthDebug` affiche-t-il "✅ Connecté" ?
- [ ] Votre email et nom sont-ils visibles ?

### 2. **Vérifier le rôle utilisateur**
- [ ] Votre rôle est-il affiché comme "admin" ?
- [ ] Si non, quel rôle est affiché ?
- [ ] Le token est-il présent dans le localStorage ?

### 3. **Vérifier la console du navigateur**
Ouvrez les outils de développement (F12) et regardez la console :
- [ ] Y a-t-il des erreurs JavaScript ?
- [ ] Y a-t-il des logs d'authentification ?
- [ ] L'API `/api/auth/me` retourne-t-elle le bon rôle ?

## 🚀 Solutions

### **Solution 1: Vérifier la base de données**
Connectez-vous à votre base de données MongoDB et vérifiez :

```javascript
// Dans MongoDB Compass ou mongo shell
use electropro
db.users.findOne({ email: "votre-email@example.com" })

// Vérifiez que le champ "role" est bien "admin"
```

### **Solution 2: Créer un utilisateur admin**
Si vous n'avez pas d'utilisateur admin, créez-en un :

```javascript
// Dans MongoDB
db.users.insertOne({
  nom: "Admin",
  email: "admin@electropro.com",
  motDePasse: "motdepasse123", // Sera hashé par bcrypt
  role: "admin",
  dateInscription: new Date()
})
```

### **Solution 3: Modifier un utilisateur existant**
Pour changer le rôle d'un utilisateur existant :

```javascript
// Dans MongoDB
db.users.updateOne(
  { email: "votre-email@example.com" },
  { $set: { role: "admin" } }
)
```

### **Solution 4: Vérifier l'API backend**
Testez l'endpoint d'authentification :

```bash
# Testez la connexion
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@example.com","motDePasse":"motdepasse123"}'

# Testez la récupération du profil
curl -X GET http://localhost:5000/api/auth/me \
  -H "Authorization: Bearer VOTRE_TOKEN"
```

## 🔧 Tests à effectuer

### **Test 1: Connexion simple**
1. Déconnectez-vous complètement
2. Supprimez le token du localStorage
3. Reconnectez-vous
4. Vérifiez l'encadré de debug

### **Test 2: Vérification du token**
1. Ouvrez la console du navigateur
2. Tapez : `localStorage.getItem('token')`
3. Vérifiez que le token est présent

### **Test 3: Vérification de l'utilisateur**
1. Dans la console : `localStorage.getItem('user')`
2. Ou vérifiez l'état React avec React DevTools

### **Test 4: Test de l'API**
1. Ouvrez l'onglet Network des outils de développement
2. Rechargez la page
3. Vérifiez l'appel à `/api/auth/me`
4. Vérifiez la réponse de l'API

## 🐛 Problèmes courants

### **1. Rôle mal défini**
- Le champ `role` dans la base de données n'est pas "admin"
- Le champ `role` est en majuscules ("ADMIN" au lieu de "admin")
- Le champ `role` est manquant

### **2. Token invalide**
- Le token a expiré
- Le token est mal formaté
- L'API ne peut pas décoder le token

### **3. Problème de contexte React**
- Le contexte d'authentification n'est pas bien configuré
- Les composants ne se re-rendent pas après la connexion
- Problème de synchronisation entre localStorage et état React

### **4. Problème de route**
- L'API `/api/auth/me` ne fonctionne pas
- L'API retourne une erreur
- L'API ne retourne pas le bon format de données

## ✅ Vérifications finales

Après avoir appliqué une solution :

- [ ] L'encadré de debug affiche "✅ Connecté"
- [ ] Votre rôle est affiché comme "admin"
- [ ] Le lien "👑 Admin" est visible dans le header
- [ ] Vous pouvez cliquer sur le lien et accéder à `/admin`
- [ ] Le tableau de bord admin s'affiche correctement

## 🆘 Si le problème persiste

1. **Vérifiez les logs du backend** pour voir s'il y a des erreurs
2. **Testez l'API directement** avec Postman ou curl
3. **Vérifiez la structure de la base de données** MongoDB
4. **Regardez les erreurs dans la console** du navigateur
5. **Vérifiez que tous les composants** sont bien importés et rendus

---

**Note :** Ce guide de debug vous aidera à identifier et résoudre le problème du lien admin manquant. Suivez les étapes dans l'ordre pour un diagnostic efficace.
