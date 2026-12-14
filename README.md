# Mondial Mobilier — site e-commerce (100 % mobilier de bureau)

Boutique en une seule page (`index.html`, autonome : logo et catalogue intégrés).

- 1 073 produits de bureau, prix en DH
- Arborescence inspirée de saharamobilier.com : 4 rayons et leurs sous-catégories
  - **Bureaux** : direction, individuels, fabrication, ensembles, piètements
  - **Sièges de bureau** : direction, opérateur, visiteur, collectivité, ensembles, banquettes, tabourets, accessoires
  - **Mobilier de bureau** : bench/marguerite, comptoirs d'accueil, tables de réunion, rangement, tables basses, coffres-forts, porte-manteaux
  - **Mobilier métallique** : armoires, rayonnages, rayonnages mi-lourds, vestiaires
- Menu déroulant par rayon (desktop), menu mobile avec sous-catégories, URL `#cat-…` et `#sub-…`
- Photos : à ajouter (colonne image vide = « Photo bientôt disponible »). Mettre les photos fournisseur dans `assets/img/`, renseigner le nom de fichier en 7e colonne et régler `IMG='assets/img/'`.
- `assets/products.json` : `[nom, prix, prix barré, prix max, rayon B/S/M/X, sous-catégorie, image]`
- Couleurs du logo : anthracite `#262424`, bordeaux `#81171B`
