# 🧪 Guide de Test - Système de Paiement

## 🎯 Objectif
Vérifier que le système de paiement fonctionne correctement avec toutes les méthodes de paiement et validations.

## 🔍 Tests à Effectuer

### Test 1: Vérification de l'API Backend
```bash
# 1. Démarrer le backend
cd electropro-backend-esm
npm start

# 2. Tester l'API de santé
curl http://localhost:5000/api/health

# 3. Tester l'API de paiement
curl -X POST http://localhost:5000/api/payments
```

### Test 2: Vérification du Frontend
```bash
# 1. Démarrer le frontend
cd frontend
npm run dev

# 2. Ouvrir http://localhost:5173 dans le navigateur
# 3. Se connecter en tant qu'utilisateur
# 4. Ajouter des produits au panier
# 5. Tester le processus de commande et paiement
```

## 📋 Checklist de Vérification

### ✅ Prérequis
- [ ] Backend démarré sur le port 5000
- [ ] Frontend démarré sur le port 5173
- [ ] Utilisateur connecté
- [ ] Produits dans le panier
- [ ] Commande créée avec succès

### ✅ Panier (Cart)
- [ ] Affichage correct des produits
- [ ] Gestion des quantités
- [ ] Calcul correct du total
- [ ] Suppression de produits
- [ ] Vidage du panier
- [ ] Formulaire de commande

### ✅ Formulaire de Commande
- [ ] Champs obligatoires (adresse, mode de paiement)
- [ ] Validation des données
- [ ] Création de la commande
- [ ] Redirection vers le paiement
- [ ] Gestion des erreurs

### ✅ Page de Paiement
- [ ] Affichage du résumé de commande
- [ ] Sélection des méthodes de paiement
- [ ] Formulaires adaptés selon la méthode
- [ ] Validation des champs
- [ ] Traitement du paiement
- [ ] Messages de succès/erreur

### ✅ Méthodes de Paiement
- [ ] Carte bancaire (validation complète)
- [ ] Paiement mobile (numéro de téléphone)
- [ ] Espèces à la livraison (aucun champ requis)
- [ ] Virement bancaire (email + informations bancaires)

## 🚨 Problèmes Courants et Solutions

### Problème 1: "Aucune commande à payer"
**Cause :** Accès direct à la page de paiement sans passer par le panier
**Solution :**
- Vérifier que la navigation se fait depuis le panier
- Vérifier le state de navigation
- Rediriger vers le panier si nécessaire

### Problème 2: "Validation échouée"
**Cause :** Données de paiement invalides
**Solution :**
- Vérifier le format du numéro de carte (16 chiffres)
- Vérifier le format de la date (MM/YY)
- Vérifier le code de sécurité (3-4 chiffres)
- Vérifier l'email pour le virement

### Problème 3: "Erreur lors du paiement"
**Cause :** Problème avec l'API ou les données
**Solution :**
- Vérifier la console du navigateur
- Vérifier que le backend fonctionne
- Vérifier la structure des données envoyées

### Problème 4: "Redirection ne fonctionne pas"
**Cause :** Problème avec useNavigate ou le state
**Solution :**
- Vérifier que useNavigate est correctement utilisé
- Vérifier le state de navigation
- Vérifier les routes React Router

## 🔧 Debugging

### 1. Console du Navigateur
Ouvrir F12 et vérifier :
```javascript
// Rechercher ces messages :
"Données de commande:"
"Données de paiement:"
"Paiement créé:"
"Erreur lors du paiement:"
```

### 2. Console du Backend
Vérifier les logs :
```bash
# Rechercher ces messages :
"✅ Serveur (ESM) sur http://localhost:5000"
"✅ MongoDB connecté"
"POST /api/payments"
"Validation error"
```

### 3. Vérification du State de Navigation
```javascript
// Dans la console du navigateur
console.log("Location state:", location.state);
console.log("Order data:", orderData);
```

## 📊 Scénarios de Test

### Scénario 1: Paiement par carte bancaire
1. Ajouter des produits au panier
2. Remplir le formulaire de commande
3. Sélectionner "Carte bancaire"
4. Remplir tous les champs de la carte
5. Valider le paiement
6. Vérifier le message de succès
7. Vérifier la redirection

### Scénario 2: Paiement mobile
1. Ajouter des produits au panier
2. Remplir le formulaire de commande
3. Sélectionner "Paiement mobile"
4. Entrer le numéro de téléphone
5. Valider le paiement
6. Vérifier le message de succès

### Scénario 3: Paiement en espèces
1. Ajouter des produits au panier
2. Remplir le formulaire de commande
3. Sélectionner "Espèces à la livraison"
4. Valider le paiement
5. Vérifier qu'aucun champ n'est requis
6. Vérifier le message de succès

### Scénario 4: Virement bancaire
1. Ajouter des produits au panier
2. Remplir le formulaire de commande
3. Sélectionner "Virement bancaire"
4. Entrer l'email
5. Vérifier les informations bancaires
6. Valider le paiement
7. Vérifier le message de succès

### Scénario 5: Test de validation
1. Tester chaque méthode de paiement
2. Entrer des données invalides
3. Vérifier que les messages d'erreur s'affichent
4. Vérifier que le formulaire ne se soumet pas
5. Corriger les erreurs et vérifier la validation

## ✅ Critères de Succès

- [ ] Le panier affiche correctement les produits et le total
- [ ] Le formulaire de commande valide les données
- [ ] La création de commande fonctionne
- [ ] La redirection vers le paiement fonctionne
- [ ] Toutes les méthodes de paiement sont disponibles
- [ ] Les formulaires s'adaptent selon la méthode sélectionnée
- [ ] La validation fonctionne pour tous les champs
- [ ] Le traitement du paiement fonctionne
- [ ] Les messages de succès/erreur sont appropriés
- [ ] La redirection après paiement fonctionne
- [ ] Aucune erreur dans la console du navigateur
- [ ] Aucune erreur dans la console du backend

## 🚀 Prochaines Étapes

Une fois le système de paiement fonctionnel :
1. Tester la gestion des commandes
2. Tester la gestion des paiements
3. Tester la sécurité des données
4. Tester la gestion des erreurs
5. Tester la persistance des données
6. Tester la notification des utilisateurs

## 📞 Support

Si les erreurs persistent :
1. Vérifier les logs du backend
2. Vérifier la console du navigateur
3. Vérifier le state de navigation
4. Vérifier la structure des données
5. Vérifier les validations
6. Consulter les guides de débogage existants

## 🔒 Sécurité

### Points de vérification
- [ ] Validation côté client et serveur
- [ ] Chiffrement des données sensibles
- [ ] Protection contre les injections
- [ ] Gestion des sessions
- [ ] Logs de sécurité
- [ ] Gestion des erreurs sans exposition de données sensibles






