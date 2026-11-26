# Site de Grosso Modo

Site statique, sans dépendance ni étape de build, publié sur GitHub Pages :
**https://leriom.github.io/grossomodo-site/** (dépôt public `LERIOM/grossomodo-site`).
La source est le dossier `site/` du dépôt de l'app ; le dépôt public n'en est qu'une copie.

Habillage C « Papier et stickers » (docs/HABILLAGE_C.md), refait le 26/11/2026 : papier crème à trame de points
(clair) et ardoise (sombre, via `prefers-color-scheme`), contours à l'encre, ombres dures, stickers, tampons,
surligneur, post-it. HTML/CSS statique, **aucune police, aucun script, aucune ressource externe** (le site promet
« pas de traçage »).

| Fichier | Rôle |
|---|---|
| `index.html` | Accueil : carte héros soleil (logotype, accroche, tampon « Bientôt sur l'App Store », téléphone penché), 6 arguments en cartes papier, carte Grosso Modo+, galerie de 4 captures |
| `confidentialite.html` | Politique de confidentialité (URL exigée par App Store Connect et liée dans l'app) |
| `support.html` | FAQ et contact (« URL d'assistance » d'App Store Connect) |
| `style.css` | Seule feuille de style : jetons de la palette C en variables CSS, clair/sombre, `prefers-reduced-motion`, `prefers-contrast` |
| `img/` | Captures de l'app repeinte (WebP + repli PNG, largeur 640 ou 480 px), `og-grosso-modo.png` (1200×630), icônes |
| `.nojekyll` | Sert les fichiers tels quels (sans Jekyll, qui ignorerait `.well-known/`) |
| `.well-known/apple-app-site-association` | Liens universels (voir plus bas) |
| `_headers` | En-têtes pour Cloudflare Pages ou Netlify ; sans effet sur GitHub Pages |

Les noms `index.html`, `support.html`, `confidentialite.html` et les ancres (`#contact`, `#en-bref`, `#si-pubs`)
sont déclarés ailleurs (App Store Connect, app, STORE.md) : **ne pas les renommer**. `img/fourchette.png` est
vérifié par `scripts/publish_site.sh` : le garder.

### Images

| Fichier | Source (`assets/screenshots/dev/habillage/`) |
|---|---|
| `accueil-clair` / `accueil-sombre` (640 px, choisi selon le thème) | `coque_home_a_jouer_clair` / `_sombre` |
| `fourchette` (480 px) | `jeu_fourchette_clair` |
| `revelation-sombre` | `jeu_reveal_dedans_sombre` |
| `rang-clair` | `coque_rank_clair` |
| `fin-sombre` | `jeu_gameover_sombre` |
| `og-grosso-modo.png` | composée avec Pillow : papier, logotype, accroche, `jeu_reveal_dedans_clair` dans un téléphone penché |

Chaque capture existe en `.webp` (qualité 80) et en `.png` quantifié 256 couleurs (repli dans `<picture>`).
Pour les refaire après de nouvelles captures : Pillow (`/opt/homebrew/bin/python3`), `Image.resize(LANCZOS)`,
`save(..., "WEBP", quality=80, method=6)` et `quantize(256)` + `optimize=True` ; garder `width`/`height` dans le HTML.
Poids de l'accueil : ≈ 240 Ko avec ses images (WebP).

## Prévisualiser

```bash
cd site && python3 -m http.server 8765    # puis http://127.0.0.1:8765/
```

Vérifier en clair et en sombre, à 390 px et à 1280 px (et 320 px : pas de défilement horizontal). Captures de
contrôle : `assets/screenshots/dev/site/`.

## Publier

```bash
scripts/publish_site.sh --dry-run   # affiche ce qui serait fait, sans rien envoyer
scripts/publish_site.sh             # crée le dépôt public au besoin, pousse site/, active Pages
```

Le script est idempotent : on le relance après chaque modification de `site/`. Il attend que
`confidentialite.html` réponde 200 (jusqu'à 5 min) puis affiche les URLs.

## À faire quand l'app sera publiée

- `index.html` : remplacer le tampon `<p class="stamp stamp-ink" id="app-store">Bientôt sur l'App Store</p>` et la
  note « iPhone et iPad… » par le bouton commenté juste au-dessus (`<a class="btn" id="app-store" …>`, style bouton
  « encre » déjà dans `style.css`), en mettant le vrai identifiant App Store dans l'URL.
- `index.html` : décommenter la balise `apple-itunes-app` (même identifiant).
- Les arguments « révélation à suspense », « rangs et série avec jokers » et les 3 questions de la FAQ sur les jokers,
  l'XP et Grosso Modo+ décrivent la **1.1** : ne publier cette version du site qu'avec (ou après) la 1.1, ou retirer
  ces passages d'ici là.
- Si des publicités sont ajoutées : réécrire la section conditionnelle de `confidentialite.html` au présent
  et changer la date (voir aussi `docs/ADMOB.md` et STORE.md §5).
- Si le prix de Grosso Modo+ change : `index.html` (carte Grosso Modo+) et `support.html` (FAQ).

## Liens universels : seulement sur grossomodo.app

`.well-known/apple-app-site-association` déclare l'app `HBYP7C9D4H.com.grossomodo.app` pour `/play`, `/d`
(duel) et `/archive` (docs/UNIVERSAL_LINKS.md). **Il ne sert à rien sur `leriom.github.io/grossomodo-site/`** :
iOS ne lit ce fichier qu'à la racine d'un domaine (`https://<domaine>/.well-known/…`), et l'app ne déclare
que `grossomodo.app`. Il ne servira qu'une fois le domaine `grossomodo.app` acheté et pointé sur ce site
(fichier `CNAME` contenant `grossomodo.app` et DNS chez le registraire, ou hébergement Cloudflare Pages /
Netlify, qui appliquent `_headers` et servent ce fichier en `application/json`), avec l'entitlement
« Associated Domains » côté app. Penser alors à remplacer les URLs `leriom.github.io` dans
`Estime/App/AppLinks.swift`, STORE.md et App Store Connect (avec un domaine personnalisé, GitHub redirige
l'adresse `leriom.github.io` vers lui : les anciens liens continuent de fonctionner).
