# EFX CARD

*Créez • Personnalisez • Impressionnez*

Plateforme web de création de cartes et billets recto verso, installable comme application.

## Fonctionnalités

- 15 types : visite, mariage, vœux, invitations, félicitations, lettres d’amour, déclarations, demandes en mariage, invitations à un date, remerciements, naissance et baptême, condoléances, excuses et réconciliation, diplômes et certificats, menus de réception.
- 50 modèles par type : 18 gratuits et 32 payants.
- Éditeur : déplacer, modifier, ajouter et supprimer des textes, polices, couleurs, taille, gras, italique, alignement, photo ou logo au verso.
- Téléchargement du recto et du verso en PNG.
- Espace « Mon espace », comptes par e-mail, abonnements et page d’administration.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Application complète |
| `manifest.json` | Nom, couleurs et icônes de l’application installée |
| `sw.js` | Cache des fichiers du site pour un usage hors ligne partiel |
| `icon-192.png`, `icon-512.png` | Icônes du raccourci |
| `supabase.sql` | Base de données (fourni à part) |

## Installation

1. Dans Supabase, ouvrir **SQL Editor** et exécuter `supabase.sql` une seule fois.
2. Déposer les fichiers à la racine d’un dépôt GitHub, puis activer **Settings → Pages**.
3. Dans Supabase, **Authentication → URL Configuration**, saisir l’adresse du site dans « Site URL ».
4. Sur le site, créer un compte et confirmer l’e-mail.
5. Donner à ce compte les droits d’administrateur :

```sql
insert into cr_admins select id from auth.users where email='votre@email.com';
```

Pour un autre projet Supabase, remplacer l’URL et la clé publique dans `index.html`. Ne jamais y placer la clé `service_role`.

## Abonnements (tarifs par défaut)

| Formule | Prix | Durée |
|---|---|---|
| Mensuelle | 1 000 FCFA | 30 jours |
| Trimestrielle | 2 500 FCFA | 90 jours |
| Semestrielle | 4 500 FCFA | 180 jours |
| Annuelle | 8 500 FCFA | 365 jours |

Paiement MoMo / OM : +237 689 054 370 ou +237 678 166 542.

Sans abonnement : 5 modèles enregistrés au maximum.

## Administration

1. L’utilisateur paie, puis saisit la référence de la transaction.
2. L’administrateur vérifie sur son téléphone la référence **et le montant**.
3. Il clique sur **Valider** ou **Refuser**.

La même page permet de modifier les formules (`nom;prix;jours`), les moyens de paiement (`nom;numéro`) et le logo.

## Base de données

`cr_admins`, `cr_config`, `cr_paiements`, `cr_creations`, `cr_compteurs`. La sécurité par ligne (RLS) est activée sur chaque table.

## Limites connues

- Les paiements sont vérifiés à la main.
- Les modèles sont générés dans le navigateur : le verrouillage des designs payants peut être contourné par un utilisateur averti.
- Changer le logo dans l’administration ne change pas l’icône du raccourci : remplacer les deux fichiers d’icônes.
- La connexion nécessite Internet et un site hébergé.
- L’application n’a pas encore été testée en conditions réelles.

## Liste de tests avant ouverture au public

- [ ] Création de compte et connexion
- [ ] Enregistrement de 5 modèles, puis refus du 6ᵉ
- [ ] Envoi et validation d’un paiement
- [ ] Ouverture d’un modèle payant après validation
- [ ] Téléchargement recto et verso sur téléphone
- [ ] Installation sur l’écran d’accueil
