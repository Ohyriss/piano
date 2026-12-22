# Accords sans réfléchir — notes de maintenance

Appli web d'entraînement au piano (un seul fichier `index.html`), publiée par GitHub Pages
sur https://ohyriss.github.io/piano/ et utilisée surtout sur une Galaxy Tab S9 FE
(Chrome, installée en appli plein écran) avec un Yamaha P-145 branché en USB (Web MIDI).

## Fichiers
- `index.html` : toute l'appli (HTML, CSS, JS inline). Aucune dépendance à part Google Fonts.
- `manifest.json`, `icon-192.png`, `icon-512.png` : installation en appli (display fullscreen).

## Structure du code (index.html)
- Le sommaire du cours n'est PAS dans le dépôt : l'utilisatrice l'importe une fois dans l'onglet
  Programme (texte collé, gardé en local dans `DB.programme`, avec `DB.courseBase` pour les liens).
  Format : ligne `@ <url de base>`, puis `# <idmodule> | <module>` et `<idpage> | <titre>`.
  Le texte à coller lui est donné dans la conversation, jamais commité.
- `READY` : identifiants des leçons déjà intégrées (sinon la leçon est grisée).
- `EX` : exercices par identifiant de leçon, liste de `[clé, libellé]`.
  Clés : `note`, `build`, `name`, `song:<id>`.
- `SONGS` : grilles d'accords des morceaux. Identifiants d'accords : `M<i>` / `m<i>` où `i`
  indexe `ROOTS.M` / `ROOTS.m` (ex. `M0` = Do, `M7` = Sol, `m9` = La mineur, `M5` = Fa).
- Modes (onglets) : `prog`, `build` (jouer l'accord), `name` (nommer), `deg` (degrés d'une tonalité majeure,
  `S.degDir` = `play`|`name`, `S.degKey` = `C`|`all`), `note` (trouver la note), `song` (morceau, `S.song`).
  Clés d'exercice : `deg:play`, `deg:name`, `song:<id>`.
- Accords diminués : `q = 'd'`, affichés avec `°` (ex. `Si°`).
- Rythmes du mode Morceau : `S.rhythm` (`D`, `GD`, `GD-D`, `GD-D-D-D`).
- Stats et réglages : `localStorage` clé `accords-sans-reflechir-v1` (ne pas renommer : l'utilisatrice perdrait sa progression).

## Procédure à chaque nouveau cours
1. L'utilisatrice colle la transcription (et éventuellement une grille PDF).
2. En extraire uniquement les faits musicaux (accords, grilles, rythmes, notions) ; proposer les exercices.
3. Ajouter l'identifiant de la leçon à `READY`, ses exercices dans `EX` (nouveau mode si besoin),
   le morceau dans `SONGS`. Ne jamais mettre de titres de leçons dans le code.
4. Tester (Playwright, 1280×712 paysage et 800×1280 portrait, aucune erreur console), committer, pousser sur `main`.

## Règles
- Dépôt et site PUBLICS : ne jamais copier le texte des cours (contenu payant), ni leur sommaire,
  ni le nom ou l'adresse de la plateforme, ni mélodies ou paroles de morceaux protégés.
  Les grilles d'accords et les notions sont OK.
- La page porte `noindex` : ne pas le retirer.
- Interface en français ; notation Do Ré Mi par défaut, C D E en option (nom français en petit).
- Garder l'affichage tablette paysage : l'exercice doit tenir à l'écran sans défiler.
