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
  - `stamp.svg` → badge vectoriel (logo cartouche extrait de ton PDF Capinsight, page 1), utilisé près de la photo et en pied de page — remplaçable par un vrai tampon rond si tu en as un séparément
  - `hero.svg` → fond abstrait du hero (remplaçable par une photo de Paris/Seine)

## Statistiques de fréquentation (GoatCounter)

Un compteur GoatCounter est intégré aux 3 pages (`<script async src="https://gc.zgo.at/count.js" data-goatcounter="...">`).

1. Créer un compte gratuit sur [goatcounter.com](https://www.goatcounter.com), y ajouter le site (`chadisleiman-hue.github.io/chadisleimanavocat`).
2. Copier le **code du site** fourni (format `xxxxx.goatcounter.com`).
3. Remplacer `VOTRE-CODE` dans `index.html`, `deals.html` et `mentions-legales.html` (attribut `data-goatcounter`), puis pousser.
4. Les vues apparaissent alors dans le tableau de bord GoatCounter (vues totales, par page, référents, pays, appareils).

Sans cookie ni donnée personnelle : conforme RGPD (mention ajoutée dans `mentions-legales.html`).

## Publier gratuitement sur GitHub Pages

1. Dépôt public `chadisleimanavocat` créé, branche `main` poussée.
2. Pages activé via la branche **`gh-pages`** (pousser `main` vers `gh-pages` active Pages automatiquement).
3. **À chaque modification : pousser sur `main` ET sur `gh-pages`** (ex. `git push origin main:gh-pages`), le site se met à jour en ~1 min.
4. Adresse : `https://chadisleiman-hue.github.io/chadisleimanavocat/`.

## Test local

`python3 -m http.server 8000` dans ce dossier, puis ouvrir `http://localhost:8000/`.

## Précautions déontologiques (avocat)

- Compléter `mentions-legales.html` (numéro de toque, identité complète, hébergeur).
- Ne jamais publier de noms de clients ou de dossiers couverts par le secret professionnel en dehors des opérations déjà rendues publiques.
- Vérifier que les coordonnées publiées respectent le règlement intérieur du Barreau de Paris.
