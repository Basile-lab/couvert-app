# Couvert-app — calculateur de semences de couverts végétaux

Application web d'une seule page, sans dépendance : elle s'ouvre directement
dans un navigateur (Windows, iOS, Android) et fonctionne hors-ligne une fois
chargée.

**Utilisation** : https://basile-lab.github.io/couvert-app/

- un couvert par culture suivante, autant de couverts que nécessaire ;
- espèces libres, avec un catalogue de doses et de conditionnements indicatifs ;
- cumul des quantités par espèce sur l'ensemble des couverts, puis arrondi au
  sac supérieur une seule fois — le nombre de sacs à commander est donc juste
  même quand une espèce revient dans plusieurs mélanges ;
- coût par hectare et coût total si les prix sont renseignés ;
- envoi de la commande par SMS / mail, impression PDF ;
- sauvegarde locale automatique, export / import en `.json` pour passer d'un
  appareil à l'autre.

Les couleurs suivent les familles botaniques (graminée, légumineuse,
crucifère, astéracée, divers) et un avertissement s'affiche si une espèce du
mélange appartient à la même famille que la culture suivante.

## Installation sur mobile

- **iPhone / iPad** : ouvrir le lien dans Safari → Partager → « Sur l'écran d'accueil ».
- **Android** : ouvrir le lien dans Chrome → menu → « Installer l'application ».

## Développement

Tout tient dans `index.html` (HTML, CSS et JavaScript). Aucun build, aucune
dépendance : modifier le fichier et pousser sur `main` suffit, GitHub Pages
publie la nouvelle version.
