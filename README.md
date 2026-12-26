# Site de Maria Aiach, architecte DPLG

Site vitrine de Maria Aiach, reconstruit à partir de son ancien site Wix
(mariaaiach.wixsite.com/monsite) : mêmes textes, mêmes photos, rendues plus nettes et plus lumineuses
de façon naturelle.

En ligne sur **https://mariaaiacharchitecte.fr** (domaine acheté le 25/11/2026).

## Le voir sur l'ordinateur

Dans un terminal ouvert dans ce dossier :

```
cd site
python -m http.server 8090
```

Puis ouvrir http://127.0.0.1:8090 dans Chrome.

## Mettre en ligne

Le site est publié par GitHub Pages, gratuitement, sans étape de fabrication :
chaque envoi (push) sur la branche `main` publie le dossier `site/` tel quel
(`.github/workflows/pages.yml`). `netlify.toml` permet aussi de le publier sur Netlify si besoin.

## Modifier le site

Presque tout se règle en haut de `tools/build.py`, puis on relance la fabrication :

```
python tools/build.py
```

| Quoi | Où, dans `tools/build.py` |
|---|---|
| Téléphone, e-mail, adresse, SIRET | `PHONE`, `EMAIL`, `ADDRESS`, `SIRET` |
| Projets : ordre, nom, lieu, surface, année, durée, type, phrase courte, photo de couverture | `PROJECTS` (les plus beaux en premier) |
| Nombre de projets sur l'accueil avant « Voir tous les projets » | `SHOWN` (9) |
| Diaporama d'ouverture | `HERO` (le grand séjour de la rue Oudinot toujours en premier) |
| Espaces paysagers | `GARDENS` |
| Avis Google : note, nombre, sujets, résumé, avis complets | `GOOGLE_RATING`, `GOOGLE_COUNT`, `REVIEW_TOPICS`, `REVIEW_SUMMARY`, `REVIEWS` |

Règles gardées :
- Les avis complets (`REVIEWS`) ne contiennent que des textes collés mot pour mot depuis sa page Google.
  `REVIEW_SUMMARY` est un résumé écrit par nous : jamais présenté comme une citation.
- Les photos originales envoyées par Maria sont montrées sans retouche de couleur.
- Une photo ou un fichier CSS/JS modifié change d'adresse (`?v=…`) : les navigateurs ne gardent jamais l'ancien.

### Ajouter une vidéo
Mettre le fichier dans `videos/<slug du projet>.mp4`, puis dans `PROJECTS` donner au projet
`video=<seconde de l'image d'aperçu>`. Un projet sans photo prend cette image comme couverture.
La fabrication copie la vidéo dans `site/video/`.

### Ajouter des dessins (page Art)
Mettre les photos de Maria dans `originaux/art/<dossier>/`, puis les lister dans `ART_EXPO` en haut de
`tools/build.py`, chacune avec son cadrage en pixels (pour enlever le cadre et le fond) et une courte description
(texte lu par Google et les lecteurs d'écran, pas affiché). Les couleurs ne sont pas retouchées.
Ordre sur la page Art et dans le bandeau de l'accueil : l'exposition du jardin partagé (`ART_EXPO`, avec ses vidéos dans `videos=`), puis les dessins récents
(`ART_RECENT`), puis les anciennes œuvres du site Wix. Un même dessin photographié plusieurs fois n'est mis qu'une fois.
`ART_SOWN` : des dessins semés un à un parmi les « Autres œuvres » (les plus anciennes), un toutes les cinq environ.
Les nouveaux dessins sont glissés un peu partout dans `ART_RECENT` plutôt qu'en bloc. Un 5e élément `True` garde le cadre
(ex. le portrait aux petits pois et son cadre doré) : le fond rouge autour est remplacé par la couleur de la page.

### Premier prix de l'Institut Liszt (page Art)
`LISZT` dans `tools/build.py` : la photo de la remise des prix (`originaux/art/liszt-2026/remise-des-prix.jpg`) s'affiche en haut
de la page Art (2e image : les dessins se rangent en colonnes), avec « Premier prix · Institut Liszt » écrit dessus ; les détails s'affichent quand on clique dessus.
Tant que la photo n'est pas dans ce dossier, rien ne s'affiche.

### Ajouter un projet à partir de ses photos
Mettre les photos dans `originaux/projets/<slug>/`, puis ajouter le projet dans `PROJECTS` avec `key=""`,
`photos=[(fichier, légende)]` (la 1re = couverture) et, si elle a des photos avant/après, `before_after=[(avant, après, légende)]`
(affichées côte à côte : ses photos ne sont pas prises du même endroit). `blur={fichier: (x1, y1, x2, y2)}` floute une zone
(ex. une personne dans un miroir). Exemple : `paris-15-rue-dutot`.

### QR code
`qrcode/` : QR code vers https://mariaaiacharchitecte.fr/art/ (PNG, SVG) et une affiche A4 à imprimer (PDF).

### Avant / après
Les paires de l'accueil sont décrites dans `data/before_after.json` (les meilleures en premier) ;
les photos `site/img/ba-*` sont découpées et alignées par `tools/before_after.py` et `tools/align_ba.py`.

## Ce qu'il y a dedans

| Dossier / fichier | Rôle |
|---|---|
| `site/` | Le site fini, publié tel quel : pages HTML, photos (`img/`), vidéos, polices, style (`assets/`) |
| `data/` | Textes et listes de photos lus sur l'ancien site Wix, paires avant/après, mesures de netteté |
| `videos/` | Vidéos envoyées par Maria (Lacretelle, Marcadet, Eugène Gibez, carnet de dessins) |
| `originaux/` | Photos originales de Maria : `raw/` brute, `enhanced/` nettoyée, à la racine la version utilisée |
| `cache/`, `work/` | Fichiers de travail, non enregistrés dans git (recréés par les outils) |

Outils (`tools/`) :

| Fichier | Rôle |
|---|---|
| `build.py` | Fabrique toutes les pages de `site/` |
| `source.py` | Transforme ce qui a été lu sur Wix (`data/raw/`) en `data/source.json` |
| `images.py` | Télécharge les photos depuis Wix, en WebP 1000 et 2000 px, éclaircit celles trop sombres |
| `upscale.py`, `compare_page.py` | Rend les petites photos nettes avec Real-ESRGAN (IA) et montre un comparatif |
| `enhance_original.py` | Nettoie une photo originale de Maria (compression WhatsApp, exposition, balance des blancs) |
| `calm_wood.py` | Calme un parquet trop orange sans toucher au reste de la photo |
| `before_after.py`, `align_ba.py` | Prépare et aligne les paires avant/après |
| `sharpness.py` | Mesure la netteté de chaque photo |
| `phone_shots.py` | Capture d'une page entière vue sur téléphone (serveur local lancé) |
| `review.py` | Affiche le texte et le nombre de photos de chaque page, pour vérifier |

## Reste à faire

- Rue Marcadet et rue Eugène Gibez : surface, année, durée et vrai texte de présentation.
- Avis Google complets : coller les textes depuis sa page Google dans `REVIEWS`.
- Page Mentions légales : elle indique Netlify comme hébergeur, alors que le site est publié par GitHub Pages.
- Page Art : la phrase sur l'exposition au jardin (11 décembre 2026) est datée ; à changer à la prochaine exposition.
- Vérifier que le site est déclaré dans Google Search Console, avec `sitemap.xml`.
