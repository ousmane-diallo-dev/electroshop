# Test de l'API ElectroShop

## Test de l'ajout de produit

### 1. Vérifier que le backend fonctionne
```bash
# Le backend devrait être accessible sur http://localhost:5000
curl http://localhost:5000/api/products
```

### 2. Test de connexion admin
```bash
# Se connecter en tant qu'admin
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@example.com","password":"password"}'
```

### 3. Test d'ajout de produit
```bash
# Ajouter un produit (nécessite un token admin)
curl -X POST http://localhost:5000/api/products \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -F "nom=Test Produit" \
  -F "prix=99.99" \
  -F "description=Description de test" \
  -F "categorie=CATEGORY_ID" \
  -F "quantiteStock=10" \
  -F "images=@test-image.jpg"
```

## Test du frontend

### 1. Vérifier que le frontend fonctionne
- Ouvrir http://localhost:5173 dans le navigateur
- Vérifier que la page se charge correctement

### 2. Test de la page d'ajout de produit
- Se connecter en tant qu'admin
- Aller sur la page d'ajout de produit
- Tester l'ajout d'un produit avec des images

## Points à vérifier

- [ ] Le backend démarre sans erreur
- [ ] Le frontend démarre sans erreur
- [ ] L'authentification admin fonctionne
- [ ] L'ajout de produit fonctionne
- [ ] L'upload d'images fonctionne
- [ ] La validation des formulaires fonctionne
- [ ] Les messages d'erreur s'affichent correctement






