[English](README.en.md)

# Paiement Stripe, coupons et historique d'achats (travail d'équipe)

Suite du TP1 : panier, paiement par carte avec Stripe et enregistrement de la commande, coupons de rabais, remboursements, courriel de confirmation et historique d'achats.

## Contexte

- **Cours** : Applications web transactionnelles
- **Session** : Automne 2026
- **Établissement** : Collège Ahuntsic (AEC Programmation web)

## Travail d'équipe

Projet en équipe avec un autre étudiant (code mélangé). Le code d'Auth vient de Laravel Breeze. William a fait la partie paiement Stripe, coupons et remboursements, le HTML du panier et l'affichage des messages d'erreur ; son coéquipier a fait la confirmation par courriel, l'historique et une partie du CSS.


## Fonctionnalités

- Panier d'achats
- Paiement par carte avec Stripe (clés à fournir séparément)
- Coupons de réduction
- Remboursements
- Confirmation par courriel
- Historique d'achats
- Affichage des messages d'erreur

## Technologies

- Laravel (PHP)
- Blade
- Tailwind CSS
- Vite
- Stripe
- SQLite

## Lancer le projet

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
npm run dev
php artisan serve
```

Le paiement demande ses propres clés Stripe (aucune clé n'est dans ce dépôt).

Le code est à la racine du dépôt.

## Structure

- `app/Models/` — Modèles (Produit, Commande, Coupon, Panier, Remboursement, Statut, User)
- `app/Providers/` — Providers (AppServiceProvider)
- `app/View/Components/` — Composants (AppLayout, GuestLayout)
- `app/Http/Controllers/` — Contrôleurs (AuthController, CommandeController, PanierController, ProduitController, ProfileController, RemboursementController)
- `app/Http/Requests/` — Form requests (LoginRequest, ProfileUpdateRequest, — Form requests (LoginRequest, ProfileUpdateRequest)
- `database/factories/` — Factory (UserFactory)
- `database/seeders/` — Seeders (DatabaseSeeder, CommandeSeeder, CouponSeeder, PanierSeeder, ProduitSeeder, RemboursementSeeder, StatutSeeder)

## Licence

MIT (voir LICENSE)

## Auteur

William Duplessis