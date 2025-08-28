# 🧪 Guide de Test - Déconnexion

## 🎯 Objectif
Vérifier que la déconnexion fonctionne correctement avec nettoyage des données et redirection appropriée.

## 🔍 Tests à Effectuer

### Test 1: Vérification de l'API Backend
```bash
# 1. Démarrer le backend
cd electropro-backend-esm
npm start

# 2. Tester l'API de santé
curl http://localhost:5000/api/health

# 3. Tester l'API de déconnexion (optionnelle)
curl -X POST http://localhost:5000/api/auth/logout
```

### Test 2: Vérification du Frontend
```bash
# 1. Démarrer le frontend
cd frontend
npm run dev

# 2. Ouvrir http://localhost:5173 dans le navigateur
# 3. Se connecter en tant qu'utilisateur ou admin
# 4. Tester la déconnexion depuis différents endroits
```

## 📋 Checklist de Vérification

### ✅ Prérequis
- [ ] Backend démarré sur le port 5000
- [ ] Frontend démarré sur le port 5173
- [ ] Utilisateur connecté (normal ou admin)
- [ ] Token JWT valide dans le localStorage
- [ ] Données utilisateur dans le localStorage (panier, préférences)

### ✅ Boutons de Déconnexion
- [ ] Bouton de déconnexion visible dans le Header
- [ ] Bouton de déconnexion visible dans le Profile
- [ ] Boutons correctement stylés et accessibles
- [ ] Indicateurs de chargement pendant la déconnexion

### ✅ Processus de Déconnexion
- [ ] Confirmation demandée avant déconnexion
- [ ] État de chargement affiché pendant la déconnexion
- [ ] Message de succès affiché après déconnexion
- [ ] Redirection automatique vers la page d'accueil

### ✅ Nettoyage des Données
- [ ] Token JWT supprimé du localStorage
- [ ] Panier supprimé du localStorage
- [ ] Préférences utilisateur supprimées
- [ ] État utilisateur réinitialisé dans le contexte
- [ ] Headers d'autorisation supprimés de l'API

### ✅ Interface Après Déconnexion
- [ ] Boutons de connexion/inscription visibles
- [ ] Boutons de déconnexion masqués
- [ ] Liens protégés masqués
- [ ] Navigation adaptée à l'état non connecté

## 🚨 Problèmes Courants et Solutions

### Problème 1: "Déconnexion échoue"
**Cause :** Erreur dans l'API ou le processus de nettoyage
**Solution :**
- Vérifier la console du navigateur
- Vérifier que le backend fonctionne
- Vérifier les permissions utilisateur

### Problème 2: "Données non supprimées"
**Cause :** Nettoyage incomplet du localStorage
**Solution :**
- Vérifier que tous les éléments sont supprimés
- Vérifier la fonction performLogout
- Vérifier les clés de localStorage

### Problème 3: "Redirection ne fonctionne pas"
**Cause :** Problème avec useNavigate ou la logique de redirection
**Solution :**
- Vérifier que useNavigate est correctement utilisé
- Vérifier la logique de redirection
- Vérifier les routes React Router

### Problème 4: "Interface ne se met pas à jour"
**Cause :** État du contexte non réinitialisé
**Solution :**
- Vérifier que setUser(null) est appelé
- Vérifier que le contexte se met à jour
- Vérifier les composants qui utilisent le contexte

## 🔧 Debugging

### 1. Console du Navigateur
Ouvrir F12 et vérifier :
```javascript
// Rechercher ces messages :
"[AuthContext] Déconnexion demandée"
"[AuthContext] Déconnexion effectuée avec succès"
"[AuthContext] Déconnexion terminée, redirection gérée par le composant"
```

### 2. Console du Backend
Vérifier les logs :
```bash
# Rechercher ces messages :
"✅ Serveur (ESM) sur http://localhost:5000"
"✅ MongoDB connecté"
"POST /api/auth/logout"
```

### 3. Vérification du localStorage
```javascript
// Avant déconnexion
console.log("Token:", localStorage.getItem("token"));
console.log("Cart:", localStorage.getItem("cart"));
console.log("User:", localStorage.getItem("userPreferences"));

// Après déconnexion
console.log("Token:", localStorage.getItem("token")); // null
console.log("Cart:", localStorage.getItem("cart")); // null
console.log("User:", localStorage.getItem("userPreferences")); // null
```

## 📊 Scénarios de Test

### Scénario 1: Déconnexion depuis le Header
1. Se connecter en tant qu'utilisateur
2. Cliquer sur le bouton "🚪 Se déconnecter" dans le Header
3. Confirmer la déconnexion
4. Vérifier le message de succès
5. Vérifier la redirection vers la page d'accueil
6. Vérifier que l'interface s'adapte

### Scénario 2: Déconnexion depuis le Profile
1. Se connecter en tant qu'utilisateur
2. Aller sur la page Profile
3. Cliquer sur le bouton "🚪 Se déconnecter"
4. Confirmer la déconnexion
5. Vérifier le message de succès
6. Vérifier la redirection

### Scénario 3: Déconnexion avec données utilisateur
1. Se connecter et ajouter des produits au panier
2. Modifier des préférences utilisateur
3. Se déconnecter
4. Vérifier que le panier est vide
5. Vérifier que les préférences sont supprimées

### Scénario 4: Déconnexion forcée (token expiré)
1. Se connecter
2. Modifier manuellement le token dans le localStorage
3. Rafraîchir la page
4. Vérifier la déconnexion automatique
5. Vérifier le message d'erreur approprié

## ✅ Critères de Succès

- [ ] La déconnexion se fait en moins de 3 secondes
- [ ] Toutes les données utilisateur sont supprimées
- [ ] L'interface s'adapte correctement à l'état non connecté
- [ ] La redirection fonctionne vers la page d'accueil
- [ ] Les messages de succès/erreur sont appropriés
- [ ] Aucune erreur dans la console du navigateur
- [ ] Aucune erreur dans la console du backend

## 🚀 Prochaines Étapes

Une fois la déconnexion fonctionnelle :
1. Tester la reconnexion après déconnexion
2. Tester la persistance des données entre sessions
3. Tester la gestion des tokens expirés
4. Tester la sécurité des routes protégées
5. Tester la gestion des erreurs de déconnexion

## 📞 Support

Si les erreurs persistent :
1. Vérifier les logs du backend
2. Vérifier la console du navigateur
3. Vérifier le localStorage
4. Vérifier le contexte d'authentification
5. Vérifier les composants de navigation
6. Consulter les guides de débogage existants






