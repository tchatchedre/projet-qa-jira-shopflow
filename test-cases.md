# Test Cases – ShopFlow

## TC-001 – Connexion valide
**Précondition :** utilisateur sur la page de login
**Étapes :**
1. Saisir un email valide
2. Saisir un mot de passe valide
3. Cliquer sur “Se connecter”
**Résultat attendu :**
L'utilisateur est redirigé vers la page d'accueil.

## TC-002 – Connexion invalide
**Étapes :**
1. Saisir un email invalide
2. Saisir un mot de passe invalide
3. Cliquer sur “Se connecter”
**Résultat attendu :**
Un message d'erreur clair est affiché.

## TC-003 – Recherche produit existant
**Étapes :**
1. Saisir un nom de produit dans la barre de recherche
2. Valider la recherche
**Résultat attendu :**
Le produit apparaît dans la liste des résultats.

## TC-004 – Ajout au panier
**Étapes :**
1. Ouvrir la fiche produit
2. Cliquer sur “Ajouter au panier”
**Résultat attendu :**
Le produit est ajouté au panier et le compteur panier est mis à jour.

## TC-005 – Retrait du panier
**Étapes :**
1. Ouvrir le panier
2. Cliquer sur “Retirer”
**Résultat attendu :**
Le produit disparaît du panier.

## TC-006 – Checkout avec champs obligatoires vides
**Étapes :**
1. Ouvrir le checkout
2. Laisser les champs vides
3. Cliquer sur “Continuer”
**Résultat attendu :**
Des messages d'erreur s'affichent sur les champs obligatoires.

## TC-007 – Checkout valide
**Étapes :**
1. Renseigner prénom, nom, adresse et code postal
2. Cliquer sur “Continuer”
**Résultat attendu :**
L'utilisateur accède à l'étape suivante du checkout.
