# InkStudio

Un petit studio pour fabriquer des vidéos « whiteboard » : un dessin qui se trace à la main sur l'écran, calé sur une voix off. Tout tourne dans le navigateur, rien n'est envoyé sur un serveur.

C'est un fork d'[Inkplainer](https://github.com/NadirWeb-App/Inkplainer-OS) (Apache-2.0). Je garde son moteur d'animation et j'ajoute ce qui me manquait pour monter une vraie vidéo explicative : plusieurs scènes par projet, et une piste de voix off qui pilote le timing.

Il faut un écran de bureau (1280 px de large minimum). Ce n'est pas fait pour le mobile. L'export MP4 demande Chrome ou Edge (WebCodecs) ; Firefox et Safari retombent sur du WebM. L'application de bureau n'est construite que pour Windows.

## Ce que j'ai ajouté

**Scènes.** Un projet est une liste de scènes, chacune avec ses calques et son fond. On les ajoute, duplique, réordonne et renomme depuis la bande de vignettes sous le canevas. « Lire tout » enchaîne les scènes, et l'export les assemble dans une seule vidéo. Les transitions disponibles sont : coupe, fondu, glissement, volet.

**Voix off.** On importe un fichier audio ou on enregistre au micro. La forme d'onde s'affiche sous les scènes, avec zoom et lecture/seek. On peut rogner le début et la fin, régler le volume, et poser un repère de scène à l'endroit voulu. Pendant la lecture et l'export, c'est l'audio qui fait horloge : chaque scène démarre sur son repère. Les boutons « Scènes » et « Calques » détectent les pauses et les phrases pour placer les repères et caler les départs des dessins ; je corrige ensuite à la main. L'audio est mixé dans la vidéo exportée (AAC en MP4, Opus ou Vorbis en WebM).

**Précision.** Alignement en un clic, guides magnétiques pendant le déplacement (Alt pour les désactiver), déplacement à la flèche (Maj = 10 px), rotation, retournement. Chaque calque a un départ et une durée de tracé propres.

**Montage et export.** Caméra automatique qui suit le dessin en cours, formes tracées à la main (flèches, bulles, soulignements, traits de vitesse), GIF animés, sous-titres incrustés avec export SRT/VTT, musique de fond avec baisse automatique sous la voix, filigrane, import de polices, SVG, et préréglages TikTok/Reels/Shorts, YouTube et carré. Les projets s'exportent en fichier `.inkstudio.json` avec tout dedans (images et voix comprises).

**Corrections par rapport à l'amont.** Un conflit d'identifiants de calques au rechargement d'un projet, et les boutons de direction et de style des textes animés qui n'avaient aucun gestionnaire.

La transcription automatique n'existe pas : les sous-titres se tapent à la main, la détection de paroles ne fait que placer des cases vides.

## Lancer

Dans un navigateur :

```bash
git clone https://github.com/Abdoulrazack1/inkstudio.git
cd inkstudio
npx serve .
```

L'export vidéo utilise WebCodecs, donc il faut `localhost` ou du HTTPS.

Application de bureau (Electron, Windows) :

```bash
npm install
npm start        # mode développement
npm run dist     # installeur dans dist/
```

Les tests portent sur la logique pure extraite dans `src/pure.js` :

```bash
npm test
```

## Où est quoi

| Fichier | Rôle |
|---|---|
| `index.html` | l'application : interface, orchestration des animations, stockage, export |
| `animations.js` | moteur d'animation (styles, détection de contours), repris d'Inkplainer |
| `js/scenes.js` | système de scènes et pilote d'export |
| `js/audio.js` | voix off, forme d'onde, repères, mixage |
| `js/subtitles.js` | sous-titres, incrustation, SRT/VTT |
| `js/studio.js` | zoom, GIF, zone de sécurité, autocollants, préréglages |
| `js/pro.js` | préréglages d'export, filigrane, polices, silences, points de sauvegarde |
| `js/extras.js` | fichiers de projet portables, raccourcis |
| `src/pure.js` | logique pure testée |
| `electron/main.js` | enveloppe Electron |

## Licence

Apache-2.0. Le moteur d'animation vient d'[Inkplainer-OS](https://github.com/NadirWeb-App/Inkplainer-OS) ; les scènes, la voix off, les sous-titres et le reste sont de moi.
