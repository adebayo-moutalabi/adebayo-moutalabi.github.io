# Notes du portfolio : décisions, état, prochaines étapes

Fichier de suivi tenu à jour à chaque session de travail sur le site
https://adebayomoutalabi.fr (dépôt `adebayo-moutalabi/adebayo-moutalabi.github.io`).

## Règles de travail

- On travaille sur une branche, puis pull request (v3.0 : branche `logo-am`).
- **Déployer au fur et à mesure** (demande d'Adebayo du 12/11/2026) : chaque lot de modifications passe par une
  pull request, puis est fusionné dans `main` dès que la CI est verte, pour que la dernière version soit toujours en ligne.
- Aperçu (captures) avant chaque publication.
- Après toute modification de `js/data/` : `node scripts/generer.js` (sinon la CI échoue).

## v3.7 : nom de domaine adebayomoutalabi.fr (07/12/2026)

- Domaine **adebayomoutalabi.fr** acheté par Adebayo chez Hostinger le 07/12/2026 (même compte que themixrennes.fr).
  Penser au renouvellement automatique : un domaine expiré peut être racheté par un tiers.
- DNS chez Hostinger : 4 × A + 4 × AAAA GitHub Pages sur `@`, CNAME `www` → `adebayo-moutalabi.github.io`.
  Ne pas toucher aux MX/TXT de messagerie (redirection mail pro, voir plus bas).
- GitHub → Settings → Pages : Custom domain `adebayomoutalabi.fr`, Enforce HTTPS. L'ancienne adresse
  `adebayo-moutalabi.github.io` redirige (301) vers le domaine, chemin conservé.
- Code : `SITE_URL` dans `scripts/generer.js`, `lychee.toml` (exclusion du site lui-même), texte de l'image de
  partage (`assets/partage.png` régénérée avec Chrome sans interface, Playwright n'étant pas installé), README et docs.
- À faire à la main : Search Console (propriété « Domaine » + changement d'adresse), GitHub (profil, About,
  README de profil), LinkedIn, CV. Détail dans `docs/NOM-DE-DOMAINE.md`.

## v3.6 : nouvelle réalisation The Mix (05/12/2026)

- **The Mix** ajouté en réalisation « à la une » (2e, après Nox) avec sa page `/projets/the-mix/` : site vitrine
  bilingue du restaurant de shawarma The Mix (28 rue Saint-Hélier, Rennes), en ligne sur https://themixrennes.fr.
- Contenu tiré du projet local `D:\Home\amoutalabi\Documents\the-mix-site` (README, REPRISE.md, DOMAINE.md) et du
  site en ligne : aucun chiffre du restaurant (note Google, prix) repris dans la fiche.
- Captures : `assets/projets/the-mix-accueil.webp` (1200 × 750) et `the-mix-partage.png` (1200 × 630), prises sur
  le site en ligne le 05/12/2026. Page ajoutée à `lighthouserc.json`.
- ⚠️ **Exclusion temporaire** dans `lychee.toml` : `expo-ia.univ-rennes.fr` affiche « 403, accès temporairement
  bloqué » (blocage côté Université de Rennes, constaté le 05/12/2026), ce qui bloquait la publication.
  **À retirer dès que le site d'ExpoIA est rétabli.**

## v3.5.1 : correctif Parcours (12/11/2026)

- En remplaçant les styles de la stack (v3.5), le bloc CSS de la section **Parcours** (historique Git) avait été
  supprimé par erreur : la section s'affichait sans mise en forme. Bloc restauré à l'identique ; vérifié que
  plus aucune autre règle n'avait disparu (seules manquent celles des anciens designs retirés volontairement).

## v3.5 : stack « suivie à la trace », nouvel en-tête et pied des pages de projet (12/11/2026)

- **Compétences** : la pile 3D (jugée peu fiable) est remplacée par une **carte de l'infrastructure** : un visiteur →
  Web → Agents IA → Conteneurs → Cloud → Réseaux, avec CI/CD qui déploie et Systèmes qui surveille. Liaisons
  dessinées en SVG d'après la position réelle des blocs, « paquets » lumineux qui circulent, verbe sur chaque
  liaison, survol d'un bloc = ses liaisons s'allument, rôle de l'outil au survol. Sur téléphone : blocs empilés
  et fil vertical. Réglages dans `competences.js` → `carte`.
- **Pages de projet et « Tous les projets »** : en-tête en pilule flottante (logo + nom, liens, « Écrivez-moi »),
  qui se cache en descendant et revient en remontant, ligne dorée de progression de lecture, menu déroulant
  sur téléphone (`js/page.js`). Nouveau pied de page : appel à écrire, plan du site, liste des projets, liens.

## v3.4 : stack en couches, méthode en pipeline (12/11/2026)

Retours d'Adebayo sur la v3.3 :
- **Ce que je fais** : retour aux trois cartes de la v3.2 (il préférait, pas de clic pour ouvrir) ; phrase
  « Je fais passer une idée… » retirée.
- **Compétences** : la boîte à outils (jugée générique) est remplacée par une **pile de couches en 3D** (du
  réseau en bas jusqu'aux agents IA en haut, ordre dans `competences.js` → `pile`). Au défilement, la pile
  s'ouvre et la couche courante monte, sa fiche (outils + rôles) s'affiche à côté ; la liste des couches
  permet d'y sauter. Sur téléphone : pile fixe et fiches en carrousel horizontal.
- **Méthode** : présentée comme une **exécution de pipeline CI** (`methode.yml`) : quatre jobs qui passent
  « en cours » puis « réussi » quand la section arrive à l'écran, chacun avec ses étapes et son artefact
  (le livrable).
- **Dock en mode sombre** : les deux versions du logo s'affichaient côte à côte, corrigé.

## v3.3 : sections plus vivantes (12/11/2026)

Retours d'Adebayo sur la v3.2 en ligne :
- **TODJUMI retiré** (on en reparlera quand il sera reconstruit).
- **Vraies captures** pour Floriale (écran d'accueil du jeu) et pour le portfolio.
- **Logos des outils** seulement dans la boîte à outils, la phrase d'ouverture et les cartes de projets (plus dans
  Méthode ni dans les domaines).
- **Compétences = « Ma boîte à outils »** (repris du site v4) : les outils tombent dans une boîte, on les attrape et
  on les lance (Matter.js, chargé seulement quand la section approche), filtres par famille, rôle de l'outil au
  survol. Liste complète repliée dessous (lecture, référencement). Grille simple si « réduire les animations ».
  Le filtre « Utilisés dans » et le point doré sont supprimés.
- **Ce que je fais** : grande phrase d'ouverture avec logos (« Je fais passer une idée du premier commit à la
  production… », reprise du site v4), puis trois panneaux reliés par un fil doré ; le panneau actif s'élargit,
  défilement automatique jusqu'à ce que le visiteur interagisse. Plus d'espace sous le hero (la section collait).
- **Pages de projet et « Tous les projets »** : barre de navigation fixe (Accueil, Réalisations, Tous les projets,
  Parcours, Écrivez-moi) et, en bas des études de cas, projet précédent / tous les projets / projet suivant.
- **Logo AM** : le logo flottant en haut à gauche de l'accueil est retiré ; il devient le bouton « Accueil » du dock.

## v3.2 : inspiré du site v4 d'Adebayo (12/11/2026)

Source : l'archive `portfolio-v4.zip` envoyée par Adebayo (son propre essai de site).
- **Réalisations en cartes empilées** : chaque projet à la une est une grande carte teintée (champ `couleur`) qui
  reste collée en haut au défilement et se fait recouvrir par la suivante ; grand numéro en filigrane, capture dans
  un cadre de navigateur légèrement incliné. Sur mobile, les cartes s'enchaînent sans effet collant.
- **Petites cartes « En savoir plus »** pour les autres projets : Floriale, TODJUMI (nouveaux, textes repris du site
  v4), Portfolio CI/CD.
- **Logos des outils** dans les pastilles (compétences et projets) : `assets/outils/*.svg` (CC0, gilbarbara/logos,
  crédits dans `assets/outils/CREDITS.json`), correspondance dans `js/data/logos.js`.
- Non repris pour l'instant : la « boîte à outils » physique (icônes qu'on attrape et lance), le thème cobalt.

## v3.1 : la v2.0, corrigée (12/11/2026)

Base : le site de la v2.0 (hero banner gardé), avec :
- **Logo AM** (le M à l'orbite) : en-tête, pied de page, favicon et icônes, manifest, image de partage, JSON-LD.
- **Mascotte Atom gardée** (demande d'Adebayo) pour l'écran de chargement et la barre de progression au
  défilement (bulles à chaque section). Le logo AM sert partout ailleurs.
- **Marque personnelle** : intitulé « Cloud, DevOps & IA », aucune étiquette candidat / indépendant ; accroche
  « Je construis, j'automatise, je livre. » ; contact « Un projet, une mission ou une opportunité ? Écrivez-moi. »
  avec « Ouvert aux missions ponctuelles et à une alternance M2 en 2027. »
- **Nouvelle section « Ce que je fais »** : 3 domaines (infrastructure et déploiement, web, agents IA et automatisations).
- **Sections retirées** : « Par où commencer ? » (chacun vient pour sa raison) et le Labo (démos).
- **Compétences redessinées** : carte de la stack en grille (7 familles, Agents IA en grand), filtre
  « Utilisés dans » qui allume les outils d'une réalisation, point doré = outil utilisé dans un projet en ligne,
  rôle de l'outil au survol.
- **Réalisations redessinées** : les projets « à la une » (`une: true` : Nox, Continental IT, ExpoIA) en grandes
  lignes alternées (capture dans un cadre de navigateur, numéro, résumé, stack, « Lire l'étude de cas »,
  « Aperçu rapide », lien du site) ; les autres en petit sous « Aussi ».
- **Nouvelle page `/projets/`** (« Tous les projets ») : index de tous les projets avec filtres par catégorie et
  aperçu de la capture qui suit la souris. Générée par `scripts/generer.js`, ajoutée au sitemap et à Lighthouse.
  Le site d'inspiration (localhost d'Adebayo) n'était pas accessible depuis la session cloud.
- **Copywriting revu** : Compétences (« Ma stack, couche par couche »), Méthode,
  Réalisations (« Des projets en ligne, du besoin au résultat » au lieu de « Peu de projets, mais vérifiables »),
  résumés des projets. Vraies captures dans les cartes de projets ; page `/projets/expoia/`.
- **Bugs de l'audit corrigés** : titres de section qui s'arrêtent sous la barre de progression ; indicateur de
  section exact (section qui traverse le milieu de l'écran).
- Lighthouse local : accueil 97/100/100/100, pages de projet 99-100/100/100/100.

## ⚠️ Retour à la v2.0 (12/11/2026)

Après mise en ligne, Adebayo n'a pas accroché avec la v3.0 (marque personnelle, nouveau design) : **retour au site
de la v2.0** (commit `03dc68a`). Republié immédiatement par `deploy.yml` (champ version), puis code du site remis
à l'état v2.0 par pull request (`git read-tree -u --reset 03dc68a`). Conservés : workflows des versions et du
retour arrière, notes, `docs/NOM-DE-DOMAINE.md`. La v3.0 reste disponible (tag et Release `v3.0`) si on veut en
reprendre des éléments (logo AM, icônes, page ExpoIA, nouvel en-tête…). Les sections ci-dessous sur la v3.0 sont
gardées pour mémoire. Version proposée pour ce retour : **v3.1** (« retour au contenu de la v2.0 »).

## Positionnement : marque personnelle (décision du 12/11/2026, à réévaluer vers juin 2027)

- Le site présente **qui je suis, ce que je construis et ce que j'ai livré**, et laisse chacun me contacter pour sa
  raison. Ni « candidat » (pas de CV en vitrine), ni « prestataire » (pas de section Services, pas de méthode façon
  agence, pas de mentions légales tant qu'il n'y a pas de micro-entreprise).
- En-tête : « Adebayo Moutalabi — Cloud, DevOps & IA » ; phrase : « Je construis et j'automatise des
  infrastructures, des pipelines et des agents IA. » Variantes proposées (non retenues pour l'instant) :
  « Je conçois, déploie et automatise des infrastructures cloud, des pipelines CI/CD et des agents IA. » ;
  « Des infrastructures fiables, des déploiements automatisés et des agents IA utiles : voilà ce que je construis. »
- Jamais « Ingénieur » (M1) ni « étudiant » dans le titre ou l'accroche.
- Contact : « Un projet, une mission ou une opportunité ? Écrivez-moi. » avec, en petit, « Ouvert aux missions
  ponctuelles et à une alternance M2 en 2027. »
- Ne plus mettre en avant le « pont Europe-Afrique francophone » ; jamais présenté comme YouTubeur ou créateur de contenu.
- Aucun témoignage ni chiffre inventé.
- **Juin 2027** (fin du stage Le Casier Français) : réévaluer le positionnement (alternance, missions, micro-entreprise).
- LinkedIn : https://www.linkedin.com/in/adebayo-moutalabi/ ; GitHub : https://github.com/adebayo-moutalabi

## Design v3.0 (12/11/2026)

- Base : l'identité v1.0 (Fraunces éditorial, or et sable, nom animé, frise git, fenêtre de message), améliorée.
  Pas de site générique : sections visuelles, peu de listes à puces.
- En-tête : nom en très grande typographie, lettre par lettre (graisse variable qui suit la souris, révélation à
  l'arrivée) ; logo AM en haut à gauche ; navigation fine et collante (Réalisations, Ce que je fais, Parcours,
  Contact) qui se compacte au défilement, menu replié sur mobile ; photo petite, cerclée d'une orbite (écho au
  logo) ; ligne de déploiement animée (git push → build → tests → déploiement → en ligne).
- Réalisations : Nox en grand, Continental IT et ExpoIA ; vraies captures dans un cadre de navigateur ; une page
  dédiée par réalisation.
- Ce que je fais : 3 domaines, chacun avec une petite visualisation animée (pipeline, jauges Lighthouse, échange avec Nox).
- Technologies : la pile, couche par couche. Parcours : `git log --graph` (filtre par branche, détail du commit).
- Contact : fenêtre de message (ouvre la messagerie du visiteur) et tuiles e-mail, LinkedIn, GitHub, lieu.
- Supprimés (audit) : écran de chargement, robot Atom (remplacé par le logo AM), gros plans du visage, « Par où
  commencer ? », Labo, textes défensifs, fond en réseau de points animé, palette de commandes et dock.
- Corrigés (audit) : libellés de section cachés sous la barre de progression, indicateur qui affichait la section
  précédente (la section active est celle qui traverse le milieu de l'écran).
- Animations coupées si « réduire les animations » ; contenu entièrement lisible sans JavaScript.
- Pas de skill « frontend-design » disponible dans la session (recherche faite le 12/11/2026).

## Décisions de contenu (12/11/2026)

- Stage Le Casier Français (janv.–juin 2027) : **pas affiché pour l'instant**.
- Réalisations (v3.0) : **Nox** (`/projets/nox/`), **Continental IT** (`/projets/continental-it/`),
  **ExpoIA** (`/projets/expoia/`). Le pipeline du portfolio est cité dans « Ce que je fais ».
- Continental IT : site officiel https://continentalit.org (WordPress 7 + Elementor). Contexte et résultat tirés du
  site ; « ce que j'ai fait » repris de l'ancienne fiche du portfolio (le site ne crédite pas son auteur) : à
  confirmer par Adebayo.
- Nox : fiche écrite uniquement à partir du dépôt `adebayo-moutalabi/nox` (README, CHANGELOG, docs) et de
  get-nox.github.io. Points à garder en tête : le README cite le modèle `gpt-realtime-2.1` pour la voix ; le nombre
  de tests diffère selon les documents (26 dans le README, 52 dans docs/SUBMISSION.md), donc le site dit seulement
  « tests de bout en bout automatisés » ; version 1.4.0 d'après package.json et CHANGELOG ; aucun résultat du
  hackathon n'est affiché (non documenté).
- Retirés : Sock Shop, n8n auto-hébergé, BoursIA, AWS hybride, VirtuStage, LogiScout,
  gRPC, multi-VLAN, StageBenin. Adebayo va construire de nouveaux projets de zéro.
- Disponibilité affichée (contact, en petit) : missions ponctuelles et alternance M2 en 2027.
- Stack : ajout de GitHub Actions, API LLM, Electron ; WordPress gardé (Continental IT) ; retrait de Render, Laravel, Flutter.
- Les entrées du parcours sont inchangées.

## État v2.0 (en ligne depuis le 12/11/2026, avant la v3.0)

PR #1 fusionnée dans `main` (commit `03dc68a`), déployée par le run « Vérifier et déployer » n° 7 (tout vert).
Vérifié en ligne : accueil, /projets/nox/, /projets/continental-it/, sitemap.xml, robots.txt, llms.txt,
google2f457726f419ac07.html (200) ; NOTES, docs, scripts non publiés (404).

Contenu publié :
- SEO/GEO : contenu lisible sans JS (10 400 caractères au lieu de 52), h1 avec nom + métier, title et
  description, Open Graph + image de partage, JSON-LD ProfilePage/Person, robots.txt, sitemap.xml, llms.txt,
  favicon, URL canonique, liens GitHub et LinkedIn (rel="me").
- Accessibilité : lien « Aller au contenu », titres dans le bon ordre, HTML valide.
- CI : 4 contrôles (cohérence + contenu généré, html-validate, lychee, Lighthouse CI) avant déploiement.
- Lighthouse en local : performance 99, accessibilité 100, bonnes pratiques 100, SEO 100.
- Profil GitHub : README de profil, bio, lien LinkedIn et épingle du portfolio **faits par Adebayo**.
  Reste : épingler `nox`, description/topics des dépôts (voir `docs/github/A-FAIRE-SUR-GITHUB.md`).
- Search Console : fichier de vérification `google2f457726f419ac07.html` à la racine (**ne jamais le supprimer**,
  hors sitemap, contrôlé par `scripts/verifier.js`). Procédure dans `docs/SEARCH-CONSOLE.md`.
- Page projet générée : `projets/nox/index.html` (JSON-LD WebPage + SoftwareApplication + fil d'Ariane),
  ajoutée au sitemap, à llms.txt, au JSON-LD de l'accueil et aux contrôles CI (html-validate, lychee, Lighthouse).
- Lighthouse local : accueil 99/100/100/100, pages Nox et Continental IT 100/100/100/100.

## Versions (tags Git annotés + Releases GitHub)

| Version | Commit | Contenu |
|---|---|---|
| v1.0 | `5880c02` | Site d'origine (avant la PR #1) |
| v2.0 | `03dc68a` | Positionnement Cloud, DevOps & IA, SEO/GEO, pipeline (PR #1) |
| v3.0 | fusion de la PR de refonte (branche `logo-am`) | Marque personnelle, nouveau design, logo AM inclus |

La PR #2 (logo seul) est remplacée par la PR de la v3.0, qui contient le logo : il n'y a pas de v2.1.

Règle : **chaque fusion sur `main` = une nouvelle version** (v3.1, v3.2… pour une évolution, v4.0 pour une refonte).

**Créer une version** (après la fusion) : Actions → « Créer une version » → Run workflow → version, titre, notes.
Le workflow `.github/workflows/release.yml` crée le tag annoté sur le dernier commit de `main`, sert cette
version en local, la photographie (bureau 1440 × 900 et mobile) et publie la Release avec les captures.
En ligne de commande (avec l'outil `gh` installé sur ton ordinateur) :

```bash
gh workflow run release.yml -f version=v3.0 -f titre="Marque personnelle, nouveau design et logo AM"
```

Note 12/11/2026 : les tags v1.0 et v2.0 n'ont pas pu être poussés depuis la session Claude (le proxy Git de
l'environnement refuse les tags). Ils seront créés par ce workflow, une fois sur `main`, avec
`commit=5880c02` pour v1.0 et `commit=03dc68a` pour v2.0.

**Revenir à une version, en une commande :**

- Remettre **le site en ligne** dans l'état d'une version (le code de `main` ne change pas) :

  ```bash
  gh workflow run deploy.yml -f version=v2.0
  ```

  (ou Actions → « Vérifier et déployer » → Run workflow → version = v2.0). Les contrôles sont sautés, le tag est
  republié tel quel. Le prochain push sur `main` remettra la version courante.
- Remettre **le code** dans l'état d'une version (sur une branche, puis pull request) :

  ```bash
  git read-tree -u --reset v2.0 && git commit -m "Retour au contenu de v2.0"
  ```

  `read-tree -u --reset` remplace tous les fichiers suivis par ceux de v2.0 (y compris en supprimant les fichiers
  ajoutés depuis), sans réécrire l'historique : le retour est lui-même un commit, annulable.

## Logo (12/11/2026)

- Source : `assets/logo/logo-am.svg` (monogramme AM doré, orbite, check), fourni par Adebayo sur la branche `logo-am`.
- Variante claire `assets/logo/logo-am-clair.svg` : orbite arrière et nœuds en brun doré (#8A6A3A), sinon
  invisibles sur fond clair. La bonne variante s'affiche selon le thème (CSS `.logo .l-sombre / .l-clair`).
- Présent : en-tête et pied de page de l'accueil et des pages de projet, image de partage, JSON-LD
  (`Person.brand.logo` : Person n'a pas de propriété `logo` dans schema.org).
- Icônes générées par `node outils/generer-icones.js` : favicon.svg (logo sur carré sombre arrondi, lisible
  dans les deux thèmes), favicon.ico 32 px, apple-touch-icon 180 px, icônes 192 et 512 px, `site.webmanifest`.

## Nom de domaine (plus tard)

Démarche complète dans `docs/NOM-DE-DOMAINE.md`. En bref :
1. Acheter le domaine (renouvellement automatique, verrouillage).
2. DNS : 4 × A et 4 × AAAA vers GitHub Pages pour l'apex, CNAME `www` → `adebayo-moutalabi.github.io`,
   TXT de vérification du domaine sur GitHub.
3. GitHub → Settings → Pages : Custom domain, puis Enforce HTTPS ; github.io redirige alors tout seul (301).
4. Code : changer **une seule variable**, `SITE_URL` en haut de `scripts/generer.js`, puis
   `node scripts/generer.js` (canonical, Open Graph, JSON-LD, sitemap, robots.txt, llms.txt) ; à la main :
   `lychee.toml`, texte de l'image de partage, docs.
5. Liens : GitHub (profil, About, README de profil, dépôt nox), LinkedIn, CV.
6. Search Console : propriété « Domaine » validée par TXT DNS, renvoi du sitemap, outil de changement d'adresse
   depuis l'ancienne propriété ; Bing Webmaster Tools.

## Prochaines étapes

1. ✅ Réglage GitHub Pages fait par Adebayo (12/11/2026) : **Source = GitHub Actions**. Seul le pipeline publie.
   À vérifier après la fusion de la v3.0 : un seul run sur `main` (« Vérifier et déployer »), plus de
   « pages build and deployment », et les fichiers de travail (NOTES, docs, scripts) en 404 en ligne.
2. Après la fusion de la v3.0 : lancer « Créer une version » trois fois : v1.0 (commit `5880c02`),
   v2.0 (commit `03dc68a`), v3.0 (dernier commit de `main`).
3. Après déploiement : Search Console → valider avec le fichier HTML, envoyer le sitemap, inspecter `/` et `/projets/nox/`.
4. À la main sur github.com : fermer la PR #2 (remplacée par la v3.0), épingler `nox`, descriptions et topics (portfolio et nox), ajouter Nox au README de profil.
5. Nouveaux projets : un bloc dans `js/data/projets.js` avec sa capture (voir README) : carte et page générées.
6. Plus tard : ajouter le stage Le Casier Français quand Adebayo le décidera.

## Journal

- 12/11/2026 : audit, création de ce fichier.
- 12/11/2026 : décisions sur le stage et les projets.
- 12/11/2026 : missions 2 (SEO/GEO), 3 (GitHub, préparé) et 4 (CI) réalisées sur la branche ; PR #1 ouverte, CI verte.
- 12/11/2026 : profil GitHub fait par Adebayo ; ajout du fichier Google Search Console ; Nox en réalisation
  principale avec page `/projets/nox/`.
- 12/11/2026 : Continental IT ajouté en 2e réalisation (`/projets/continental-it/`) ; relecture complète avant fusion.
- 12/11/2026 : PR #1 fusionnée par Claude (autorisation d'Adebayo), déploiement vérifié en ligne ; double publication Pages constatée.
- 12/11/2026 : logo AM intégré partout (variante claire, icônes, manifest, JSON-LD) ; SITE_URL unique ; docs/NOM-DE-DOMAINE.md.
- 12/11/2026 : versions (workflow release.yml, retour arrière via deploy.yml -f version=…) ; tags v1.0 et v2.0 à créer par le workflow.
- 12/11/2026 : décision « marque personnelle » ; refonte v3.0 sur la base du design v1.0 (en-tête éditorial, frise git,
  cartes visuelles) ; architecture : pages entièrement générées, un seul script léger ; réglage Pages = GitHub Actions.
- 12/11/2026 : v3.0 publiée puis non retenue ; retour au site v2.0 (republication immédiate + PR de retour du code).
- 12/11/2026 : v3.1 = v2.0 + logo AM animé (chargement, barre), marque personnelle, « Ce que je fais », copywriting, bugs de la barre corrigés.
