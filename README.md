# Page personnelle — Chadi Sleiman (CAP InSight Avocats Associés)

Site statique (HTML/CSS/JS pur, aucune dépendance à installer), prêt pour GitHub Pages.

## Pages

- `index.html` — page d'accueil one-page (hero, à propos, expertises, références, équipe, cabinet, contact WhatsApp)
- `deals.html` — **page « Opérations & liens »** : liste de tous les deals publiés (presse juridique) et liens utiles
- `mentions-legales.html` — mentions légales (à compléter : numéro de toque, etc.)

## Ajouter un deal ou un lien

Ouvrir `deals.html`, copier une ligne `<li>` dans la catégorie voulue :

`<li><a href="URL_DE_L_ARTICLE" target="_blank" rel="noopener">Titre de l'opération</a><span class="link-meta">Source</span></li>`

Règle déontologique : n'y publier que des opérations **déjà rendues publiques** par la presse (Le Monde du Droit, CFNEWS…) — jamais d'informations couvertes par le secret professionnel.

## Fichiers à personnaliser

- `assets/js/main.js` — `WHATSAPP_NUMBER` : numéro WhatsApp au format international sans `+` (actuellement `33630540679`). Tous les boutons WhatsApp sont générés à partir de cette valeur.
- `index.html` — tous les textes (bio, expertises, équipe, coordonnées). E-mail affiché : `contact@capinsightavocats.com` (sections contact et mentions légales).
- `assets/css/style.css` — couleurs dans `:root` (`--navy`, `--gold`, etc.).
- `assets/img/` :
  - `logo-blanc.svg` → logo blanc fond transparent (extrait de ton PDF), utilisé dans le hero
  - `logo-cartouche.jpg` → logo cartouche, utilisé comme favicon
  - `portrait.jpg` → photo retenue (CHADI-2, optimisée web)
  - `portrait-alt.jpg` → photo alternative (DSCF4704) : la renommer en `portrait.jpg` pour l'utiliser
  - `stamp.svg` → **à remplacer** par ton tampon vectoriel (photo + pied de page)
  - `hero.svg` → fond abstrait du hero (remplaçable par une photo de Paris/Seine)

## Publier gratuitement sur GitHub Pages

1. Créer un dépôt **public** sur GitHub (ex. `chadi-sleiman`).
2. Pousser le contenu de ce dossier dans le dépôt (branche `main`).
3. Dans le dépôt : `Settings → Pages → Source : Deploy from a branch → Branch : main / root → Save`.
4. Adresse : `https://<votre-compte>.github.io/<nom-du-depot>/` (disponible en quelques minutes).

## Test local

`python3 -m http.server 8000` dans ce dossier, puis ouvrir `http://localhost:8000/`.

## Précautions déontologiques (avocat)

- Compléter `mentions-legales.html` (numéro de toque, identité complète, hébergeur).
- Ne jamais publier de noms de clients ou de dossiers couverts par le secret professionnel en dehors des opérations déjà rendues publiques.
- Vérifier que les coordonnées publiées respectent le règlement intérieur du Barreau de Paris.
