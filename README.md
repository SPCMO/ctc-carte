# Carte des lieux de rendez-vous : Carcassonne Trail Club (CTC)

Deux pages, aucun serveur :

- `index.html` : la carte publique (lecture seule) pour les membres.
- `admin.html` : l'éditeur, à ouvrir **sur ton ordinateur** (jamais à publier).
- `lieux.json` : la liste des lieux. C'est le seul fichier que tu modifies.
- `vendor/leaflet/` : la bibliothèque de carte (Leaflet 1.9.4), copiée dans le dossier pour ne dépendre d'aucun CDN.

Les fonds de carte viennent d'OpenStreetMap (mention obligatoire, déjà affichée).

## Modifier les lieux
1. Ouvre un terminal dans ce dossier et lance : `python -m http.server 8000`
   (ou clique droit sur `admin.html` : si les lieux ne se chargent pas, utilise « Ouvrir lieux.json »).
2. Va sur http://localhost:8000/admin.html
3. Clique sur la carte pour ajouter un lieu, fais glisser un repère pour le déplacer, ou cherche une adresse.
4. Donne un nom et une description, puis « Télécharger lieux.json ».
5. Remplace `lieux.json` du dossier par le fichier téléchargé et publie (voir ci-dessous).

Les positions actuelles sont **approximatives** (trouvées via OpenStreetMap) : ajuste chaque repère sur le point de rendez-vous exact.

## Publier sur GitHub Pages
1. Crée un dépôt GitHub (par exemple `ctc-carte`). Public, sinon Pages n'est pas gratuit sur tous les comptes.
2. Ajoute les fichiers `index.html`, `app.css`, `lieux.json`, `vendor/` (et `README.md`).
   **N'ajoute pas `admin.html`** si tu veux qu'il reste privé, ou ajoute-le : il ne contient aucun secret, mais n'importe qui pourrait l'ouvrir. Il ne peut rien modifier sur le site.
3. Dans le dépôt : Settings > Pages > Source : « Deploy from a branch », branche `main`, dossier `/ (root)`.
4. L'adresse sera de la forme `https://<ton-compte>.github.io/ctc-carte/`.
5. Pour mettre à jour : remplace `lieux.json` dans le dépôt et valide ; le site se met à jour en quelques minutes.

## Lien vers le plan d'entraînement
Le champ « Lien vers le plan d'entraînement » de l'admin ajoute un bouton sur la page publique. Le fichier Google est partagé « par lien » : **toute personne qui ouvre la page publique verrait ce lien**. Laisse le champ vide pour ne pas l'afficher.

## Limites connues
- Un dépôt public rend `lieux.json` public : sans importance pour des lieux de rendez-vous, mais pas adapté à des données de membres.
- Les fonds de carte OpenStreetMap conviennent à un petit club ; pour un trafic important, prévoir un autre fournisseur de tuiles.

## Décision : admin.html reste local
`admin.html` est listé dans `.gitignore` : il n'est jamais envoyé sur GitHub. Il reste sur ton ordinateur, à côté des autres fichiers.
