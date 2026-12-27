# Panel des fournisseurs approuvés GSFS

| Fichier | Rôle |
|---|---|
| index.html | Consultation (chefs de sites) |
| admin.html | Import / export Excel et génération de data.json |
| data.json | Panel et notations publiés |

## Avant la mise en ligne
Un site GitHub Pages est accessible à toute personne qui en a l'adresse. Les coordonnées des contacts et les notes y seraient visibles. Obtenir l'accord de GSFS avant publication.

## Mise en ligne
1. github.com : New repository (nom : panel-fournisseurs-gsfs). Avec un compte gratuit, GitHub Pages exige un dépôt public.
2. Add file > Upload files : déposer les 4 fichiers, puis Commit changes.
3. Settings > Pages > Deploy from a branch > main / (root) > Save.
4. Adresse : https://VOTRE-COMPTE.github.io/panel-fournisseurs-gsfs/

## Mise à jour
1. Ouvrir .../admin.html, puis Espace administrateur.
2. Importer le panel ou la notation, vérifier l'aperçu, générer data.json.
3. Déposer data.json dans le dépôt (Upload files), puis Commit.
4. Attendre quelques minutes et actualiser le site.

admin.html n'est pas protégé par mot de passe : un visiteur peut l'ouvrir, mais ne peut pas modifier le site sans accès en écriture au dépôt.
