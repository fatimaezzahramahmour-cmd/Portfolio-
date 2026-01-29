# Portfolio – Fatima-Ezzahra Mahmour

Portfolio web professionnel, moderne et responsive pour une étudiante en Génie Informatique.

## Structure du projet

```
portfolio/
├── index.html       # Accueil (Hero)
├── about.html       # À propos + Objectif
├── skills.html      # Compétences techniques
├── projects.html    # Projets
├── experience.html  # Expérience + Formation
├── profile.html     # Langues + Activités & Intérêts
├── contact.html     # Contact + GitHub
├── css/
│   └── styles.css   # Styles responsive et animations
├── js/
│   └── main.js      # Menu mobile, scroll, animations
└── README.md
```

Chaque lien du menu ouvre une page dédiée. La page en cours est mise en évidence dans la navigation.

## Déploiement sur GitHub Pages

1. Créer un dépôt GitHub (ex. `username.github.io` pour un site utilisateur, ou tout repo).
2. Cloner le dépôt, copier les fichiers du portfolio dans le dossier du repo.
3. Committer et pousser :
   ```bash
   git add .
   git commit -m "Portfolio initial"
   git push origin main
   ```
4. Sur GitHub : **Settings** → **Pages** → **Source** : choisir la branche (ex. `main`) et le dossier `/ (root)`.
5. Le site sera disponible à l’adresse indiquée (ex. `https://username.github.io/repo-name/`).

Pour un site utilisateur (`username.github.io`), placer `index.html` à la racine du repo pour que le site soit à `https://username.github.io`.

## Technologies

- HTML5
- CSS3 (variables, Grid, Flexbox, media queries)
- JavaScript (vanilla)

## Navigateurs supportés

Navigateurs modernes (Chrome, Firefox, Safari, Edge). Design responsive (mobile, tablette, desktop).
