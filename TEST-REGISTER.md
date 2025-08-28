# 🧪 Guide de Test - Système d'Inscription Amélioré

## 🎯 Objectif
Vérifier que le système d'inscription fonctionne correctement avec toutes les validations, la gestion des erreurs et l'interface utilisateur moderne.

## 🔍 Tests à Effectuer

### Test 1: Vérification de l'API Backend
```bash
# 1. Démarrer le backend
cd electropro-backend-esm
npm start

# 2. Tester l'API de santé
curl http://localhost:5000/api/health

# 3. Tester l'API d'inscription (sans données)
curl -X POST http://localhost:5000/api/auth/register
```

### Test 2: Vérification du Frontend
```bash
# 1. Démarrer le frontend
cd frontend
npm run dev

# 2. Ouvrir http://localhost:5173 dans le navigateur
# 3. Naviguer vers la page d'inscription
# 4. Tester tous les scénarios d'inscription
```

## 📋 Checklist de Vérification

### ✅ Prérequis
- [ ] Backend démarré sur le port 5000
- [ ] Frontend démarré sur le port 5173
- [ ] Base de données MongoDB accessible
- [ ] Multer configuré pour l'upload de photos

### ✅ Interface Utilisateur
- [ ] Design moderne avec gradient de fond
- [ ] Formulaire bien structuré avec labels clairs
- [ ] Icônes et emojis appropriés
- [ ] Responsive design (mobile et desktop)
- [ ] Animations et transitions fluides

### ✅ Champs du Formulaire
- [ ] Champ nom complet avec validation
- [ ] Champ email avec validation
- [ ] Sélection du type de compte (client/admin)
- [ ] Champ mot de passe avec indicateurs de force
- [ ] Confirmation du mot de passe
- [ ] Upload de photo de profil (optionnel)

### ✅ Validation des Données
- [ ] Validation en temps réel des champs
- [ ] Messages d'erreur clairs et contextuels
- [ ] Validation du format des emails
- [ ] Validation de la force du mot de passe
- [ ] Validation de la correspondance des mots de passe
- [ ] Validation des types de fichiers pour les photos

### ✅ Gestion des Erreurs
- [ ] Affichage des erreurs de validation
- [ ] Gestion des erreurs API
- [ ] Messages d'erreur informatifs
- [ ] Gestion des erreurs de fichier
- [ ] Gestion des erreurs de réseau

## 🚨 Problèmes Courants et Solutions

### Problème 1: "Email déjà utilisé"
**Cause :** Tentative d'inscription avec un email existant
**Solution :**
- Vérifier que l'email n'existe pas déjà
- Utiliser un email différent
- Vérifier la base de données

### Problème 2: "Validation échouée"
**Cause :** Données de formulaire invalides
**Solution :**
- Vérifier le format de l'email
- Vérifier la force du mot de passe
- Vérifier la correspondance des mots de passe
- Vérifier la longueur des noms

### Problème 3: "Erreur d'upload de photo"
**Cause :** Fichier invalide ou trop volumineux
**Solution :**
- Vérifier le type de fichier (image uniquement)
- Vérifier la taille (max 5MB)
- Utiliser un format supporté (JPG, PNG, GIF)

### Problème 4: "Erreur lors de l'inscription"
**Cause :** Problème avec l'API ou la base de données
**Solution :**
- Vérifier que le backend fonctionne
- Vérifier la connexion MongoDB
- Vérifier les logs du serveur

## 🔧 Debugging

### 1. Console du Navigateur
Ouvrir F12 et vérifier :
```javascript
// Rechercher ces messages :
"Erreur lors de l'inscription:"
"Photo sélectionnée avec succès"
"Formulaire réinitialisé"
```

### 2. Console du Backend
Vérifier les logs :
```bash
# Rechercher ces messages :
"✅ Serveur (ESM) sur http://localhost:5000"
"✅ MongoDB connecté"
"POST /api/auth/register"
"Erreur lors de l'inscription:"
"Validation error"
```

### 3. Base de Données
Vérifier la collection users :
```bash
# Dans MongoDB
use electroshop
db.users.find().pretty()
```

## 📊 Scénarios de Test

### Scénario 1: Inscription Client Standard
1. Ouvrir la page d'inscription
2. Remplir le nom complet (ex: "Jean Dupont")
3. Entrer un email valide (ex: "jean.dupont@email.com")
4. Sélectionner "Client" comme type de compte
5. Créer un mot de passe fort (ex: "MotDePasse123")
6. Confirmer le mot de passe
7. Valider l'inscription
8. Vérifier le message de succès
9. Vérifier la redirection

### Scénario 2: Inscription avec Photo
1. Suivre le scénario 1
2. Ajouter une photo de profil
3. Vérifier l'aperçu de la photo
4. Valider l'inscription
5. Vérifier que la photo est sauvegardée

### Scénario 3: Inscription Administrateur
1. Suivre le scénario 1
2. Sélectionner "Administrateur" comme type de compte
3. Valider l'inscription
4. Vérifier que le rôle est correctement assigné

### Scénario 4: Test de Validation - Nom
1. Tester avec un nom vide
2. Tester avec un nom trop court (1 caractère)
3. Tester avec un nom trop long (101 caractères)
4. Tester avec des caractères spéciaux invalides
5. Vérifier les messages d'erreur appropriés

### Scénario 5: Test de Validation - Email
1. Tester avec un email vide
2. Tester avec un format d'email invalide
3. Tester avec un email trop long
4. Tester avec un email déjà utilisé
5. Vérifier les messages d'erreur appropriés

### Scénario 6: Test de Validation - Mot de Passe
1. Tester avec un mot de passe vide
2. Tester avec un mot de passe trop court (5 caractères)
3. Tester avec un mot de passe sans minuscule
4. Tester avec un mot de passe sans majuscule
5. Tester avec un mot de passe sans chiffre
6. Vérifier les indicateurs de force
7. Vérifier les messages d'erreur appropriés

### Scénario 7: Test de Validation - Confirmation
1. Tester avec une confirmation vide
2. Tester avec une confirmation différente
3. Vérifier les messages d'erreur appropriés

### Scénario 8: Test de Validation - Photo
1. Tester avec un fichier non-image
2. Tester avec un fichier trop volumineux (>5MB)
3. Tester la suppression de photo
4. Vérifier les messages d'erreur appropriés

### Scénario 9: Test de Réinitialisation
1. Remplir partiellement le formulaire
2. Cliquer sur "Réinitialiser"
3. Confirmer la réinitialisation
4. Vérifier que tous les champs sont vidés
5. Vérifier que la photo est supprimée

### Scénario 10: Test de Navigation
1. Tester le lien vers la connexion
2. Vérifier que la navigation fonctionne
3. Tester le retour à la page d'accueil

## ✅ Critères de Succès

- [ ] L'interface est moderne et responsive
- [ ] Tous les champs sont correctement validés
- [ ] Les messages d'erreur sont clairs et informatifs
- [ ] L'upload de photos fonctionne correctement
- [ ] La validation en temps réel fonctionne
- [ ] La gestion des erreurs est robuste
- [ ] L'inscription crée un utilisateur en base
- [ ] Le token JWT est généré et retourné
- [ ] La redirection après succès fonctionne
- [ ] Aucune erreur dans la console du navigateur
- [ ] Aucune erreur dans la console du backend

## 🚀 Prochaines Étapes

Une fois le système d'inscription fonctionnel :
1. Tester la connexion avec le compte créé
2. Tester la gestion des profils
3. Tester les permissions selon le rôle
4. Tester la récupération de mot de passe
5. Tester la validation d'email
6. Tester la gestion des sessions

## 📞 Support

Si les erreurs persistent :
1. Vérifier les logs du backend
2. Vérifier la console du navigateur
3. Vérifier la base de données
4. Vérifier la configuration Multer
5. Vérifier les validations Joi
6. Consulter les guides de débogage existants

## 🔒 Sécurité

### Points de vérification
- [ ] Validation côté client et serveur
- [ ] Chiffrement des mots de passe
- [ ] Protection contre les injections
- [ ] Validation des types de fichiers
- [ ] Limitation de la taille des fichiers
- [ ] Gestion des erreurs sans exposition de données sensibles

## 📱 Responsive Design

### Breakpoints à tester
- **Mobile** : < 768px
- **Tablet** : 768px - 1024px
- **Desktop** : > 1024px

### Éléments à vérifier
- [ ] Formulaire s'adapte à la taille d'écran
- [ ] Boutons sont accessibles sur mobile
- [ ] Textes restent lisibles
- [ ] Navigation fonctionne sur tous les appareils

## 🎨 Interface Utilisateur

### Éléments visuels
- [ ] Gradient de fond bleu
- [ ] Cartes avec ombres
- [ ] Icônes et emojis appropriés
- [ ] Couleurs cohérentes
- [ ] Typographie lisible
- [ ] Espacement équilibré

### Interactions
- [ ] Hover effects sur les boutons
- [ ] Focus states sur les champs
- [ ] Transitions fluides
- [ ] Feedback visuel immédiat
- [ ] Indicateurs de chargement






