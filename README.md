# Agent voyage

Une petite app web pour trouver et comparer des vacances : un questionnaire, une recherche dans Claude, puis les offres côte à côte (prix par personne, note, ce qui est compris, ce qui reste à payer, liens).

## Mettre en ligne avec GitHub Pages

1. Crée un dépôt et ajoute `index.html` et `README.md` à la racine.
2. Ouvre **Settings**, puis **Pages**.
3. Dans **Branch**, choisis `main` et `/ (root)`, puis **Save**.
4. L'adresse de l'app s'affiche au bout de quelques minutes.

Avec un compte GitHub gratuit, le dépôt doit être public.

## Utilisation

1. Remplis le questionnaire.
2. Touche **Ouvrir dans Claude**, puis envoie la demande avec la recherche web active.
3. Copie la réponse, colle-la dans l'app et compare.

**Enregistrer le voyage** crée un fichier `voyage.json`, à importer sur un autre appareil.

## Données

- Pas de serveur ni de clé API. La recherche utilise ton propre compte Claude.
- Le questionnaire et les offres restent dans ton navigateur.
- Ne publie pas tes fichiers `voyage.json` : ils contiennent tes dates d'absence.
- Les polices viennent de Google Fonts.
