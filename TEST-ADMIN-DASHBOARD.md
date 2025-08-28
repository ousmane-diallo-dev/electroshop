# 🧪 Guide de Test - Tableau de Bord Admin

## 📋 Vue d'ensemble
Ce guide teste la nouvelle structure du tableau de bord administrateur avec :
- Header avec logo et menu admin
- Sidebar de navigation
- Statistiques rapides
- Gestion CRUD complète (produits, catégories, commandes, utilisateurs)
- Interface moderne et responsive

## 🚀 Tests à effectuer

### 1. **Accès au Tableau de Bord**
- [ ] Se connecter en tant qu'admin
- [ ] Vérifier l'accès à `/admin`
- [ ] Vérifier que seuls les admins peuvent accéder

### 2. **Header et Navigation**
- [ ] Logo ElectroPro visible
- [ ] Indicateur "Administration" visible
- [ ] Lien "Voir le site" fonctionne
- [ ] Affichage du nom/email de l'admin
- [ ] Bouton déconnexion fonctionne

### 3. **Sidebar de Navigation**
- [ ] Menu "Gestion de la Boutique" visible
- [ ] Liens vers toutes les sections :
  - [ ] 📊 Tableau de bord
  - [ ] 📦 Gestion Produits
  - [ ] 🏷️ Gestion Catégories
  - [ ] 📋 Gestion Commandes
  - [ ] 👥 Gestion Utilisateurs
- [ ] Route active mise en surbrillance
- [ ] Navigation entre les pages fonctionne

### 4. **Statistiques Rapides**
- [ ] 4 cartes de statistiques visibles :
  - [ ] 💰 Ventes Totales (avec pourcentage)
  - [ ] 📋 Commandes (avec pourcentage)
  - [ ] 👥 Utilisateurs (avec pourcentage)
  - [ ] 📦 Produits (avec pourcentage)
- [ ] Animations et couleurs correctes
- [ ] Données mises à jour

### 5. **Actions Rapides**
- [ ] 4 cartes d'actions visibles :
  - [ ] Gestion Produits (bleu)
  - [ ] Gestion Catégories (vert)
  - [ ] Gestion Commandes (violet)
  - [ ] Gestion Utilisateurs (orange)
- [ ] Liens vers les pages correspondantes
- [ ] Effets hover et animations

### 6. **Gestion des Produits** (`/admin/products`)
- [ ] Page de gestion des produits accessible
- [ ] Barre de recherche fonctionne
- [ ] Filtre par catégorie fonctionne
- [ ] Statistiques de produits visibles
- [ ] Tableau des produits avec actions
- [ ] Bouton "Ajouter un Produit" fonctionne
- [ ] Actions modifier/supprimer fonctionnent

### 7. **Gestion des Catégories** (`/admin/categories`)
- [ ] Page de gestion des catégories accessible
- [ ] Formulaire d'ajout/modification visible
- [ ] Validation des champs fonctionne
- [ ] Liste des catégories avec statistiques
- [ ] Actions modifier/supprimer fonctionnent
- [ ] Protection contre suppression de catégories avec produits

### 8. **Gestion des Commandes** (`/admin/orders`)
- [ ] Page de gestion des commandes accessible
- [ ] Filtres par statut fonctionnent
- [ ] Recherche par numéro/client fonctionne
- [ ] Statistiques des commandes visibles
- [ ] Détails des commandes avec produits
- [ ] Changement de statut fonctionne
- [ ] Actions contextuelles disponibles

### 9. **Gestion des Utilisateurs** (`/admin/users`)
- [ ] Page de gestion des utilisateurs accessible
- [ ] Filtres par rôle et statut fonctionnent
- [ ] Recherche par nom/email fonctionne
- [ ] Statistiques des utilisateurs visibles
- [ ] Tableau des utilisateurs avec actions
- [ ] Changement de rôle fonctionne
- [ ] Changement de statut fonctionne
- [ ] Détails utilisateur visibles

### 10. **Responsive Design**
- [ ] Interface s'adapte aux écrans mobiles
- [ ] Sidebar se cache sur mobile
- [ ] Tableaux sont scrollables horizontalement
- [ ] Grilles s'adaptent aux différentes tailles

### 11. **Fonctionnalités Avancées**
- [ ] Loading states avec spinners
- [ ] Messages d'erreur et de succès
- [ ] Confirmations pour actions destructives
- [ ] Navigation fluide entre les pages
- [ ] État persistant des filtres

## 🔧 Tests Techniques

### 1. **Authentification**
```bash
# Se connecter en tant qu'admin
POST /api/auth/login
{
  "email": "admin@example.com",
  "motDePasse": "password123"
}
```

### 2. **Routes Protégées**
- [ ] `/admin` - accessible uniquement aux admins
- [ ] `/admin/products` - accessible uniquement aux admins
- [ ] `/admin/categories` - accessible uniquement aux admins
- [ ] `/admin/orders` - accessible uniquement aux admins
- [ ] `/admin/users` - accessible uniquement aux admins

### 3. **Composants React**
- [ ] `AdminLayout` - wrapper principal
- [ ] `AdminStats` - statistiques
- [ ] `AdminProducts` - gestion produits
- [ ] `AdminCategories` - gestion catégories
- [ ] `AdminOrders` - gestion commandes
- [ ] `AdminUsers` - gestion utilisateurs

## 🐛 Problèmes Courants

### 1. **Erreur d'authentification**
- Vérifier que l'utilisateur a le rôle 'admin'
- Vérifier que le token JWT est valide
- Vérifier les headers d'autorisation

### 2. **Navigation qui ne fonctionne pas**
- Vérifier que React Router est correctement configuré
- Vérifier que les routes sont bien définies
- Vérifier les composants `Link` et `useNavigate`

### 3. **Données qui ne se chargent pas**
- Vérifier les appels API
- Vérifier la gestion des erreurs
- Vérifier les états de loading

### 4. **Problèmes de style**
- Vérifier que Tailwind CSS est chargé
- Vérifier les classes CSS personnalisées
- Vérifier la responsivité

## ✅ Critères de Réussite

- [ ] Toutes les pages admin sont accessibles
- [ ] Navigation entre les sections fonctionne
- [ ] Statistiques s'affichent correctement
- [ ] CRUD fonctionne pour tous les modules
- [ ] Interface responsive sur tous les écrans
- [ ] Gestion d'erreurs appropriée
- [ ] Performance acceptable (pas de lag)

## 📱 Tests sur Différents Appareils

- [ ] Desktop (1920x1080)
- [ ] Laptop (1366x768)
- [ ] Tablet (768x1024)
- [ ] Mobile (375x667)

## 🔍 Debug

### Console Browser
- Vérifier les erreurs JavaScript
- Vérifier les appels réseau
- Vérifier les états React

### React DevTools
- Vérifier les props des composants
- Vérifier les états locaux
- Vérifier la hiérarchie des composants

### Network Tab
- Vérifier les requêtes API
- Vérifier les codes de statut
- Vérifier les temps de réponse

---

**Note :** Ce guide couvre la structure complète du tableau de bord admin. Tous les tests doivent passer pour valider l'implémentation.
