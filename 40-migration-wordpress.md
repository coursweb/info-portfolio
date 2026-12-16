---
layout: page
title: Migration WordPress
permalink: migration.html
---

Ce guide explique comment prendre un site WordPress qui tourne **en local** (dans l'app Local) et le mettre **en ligne**, sur **Infomaniak** (offre étudiant) ou sur **GitHub Pages**, grâce à l'extension **Simply Static**.

---

## 1. Le principe en 30 secondes

Ton site dans Local n'existe que **sur ton ordinateur** : son adresse (`http://mon-site.local`) ne marche que chez toi.

WordPress a besoin de PHP et d'une base de données pour fonctionner. **Simply Static** fait une sorte de **photocopie** de ton site : il visite toutes les pages et les enregistre en fichiers simples (HTML, CSS, images). Ces fichiers peuvent être mis sur n'importe quel hébergement.

```
 Local (WordPress)  ──►  Simply Static  ──►  fichier ZIP  ──►  Infomaniak  ou  GitHub Pages
   ton ordi              "photocopie"         les fichiers        le site en ligne
```

À retenir :

- Tu continues à **modifier ton site dans Local**, comme d'habitude.
- La version en ligne est une **copie figée**. Après chaque modification : nouvel export + nouvel envoi des fichiers (voir [section 6](#6-mettre-à-jour-le-site-en-ligne)).
- Ce qui a besoin de WordPress "vivant" ne marche pas en ligne avec la version gratuite : **formulaires de contact, recherche, commentaires**.

---

## 2. Démarrer le site dans Local

1. Ouvre **Local** et clique sur ton site dans la liste.
2. Clique sur **Start site** (en haut à droite).

![Démarrer le site dans Local](img/01-local-demarrer.png)

3. Quand le site tourne (point vert), clique sur **WP Admin** pour ouvrir l'administration WordPress.

![Ouvrir WP Admin depuis Local](img/02-local-wp-admin.png)

Ton site doit rester **démarré** pendant tout l'export : Simply Static a besoin de le visiter.

![Le site en local](img/03-site-en-local.png)

---

## 3. Installer Simply Static

1. Dans WordPress : **Plugins → Add Plugin**.
2. Dans la recherche, tape **Simply Static**.
3. Sur la carte **"Simply Static – The Static Site Generator"**, clique sur **Install Now**.

![Chercher et installer Simply Static](img/04-wp-ajouter-extension.png)

4. Clique ensuite sur **Activate**.

![Activer Simply Static](img/05-wp-activer.png)

5. Un nouveau menu **Simply Static** apparaît à gauche.

![Le menu Simply Static](img/06-wp-menu-simply-static.png)

---

## 4. Régler Simply Static

### 4.1 L'adresse du futur site (le réglage le plus important)

Va dans **Simply Static → Settings → General**, partie **Replacing URLs**.

1. Laisse **Absolute URLs** coché.
2. Dans **Static site URL**, écris **l'adresse où le site sera en ligne** (pas l'adresse `.local`).
3. Clique sur **Save Settings**.

Pourquoi ? Simply Static remplace partout `http://mon-site.local` par cette adresse. Si elle est fausse, le site en ligne s'affichera **sans style et sans images**.

Quelle adresse écrire :

| Où tu mets le site | Ce que tu écris dans *Static site URL* |
|---|---|
| Infomaniak avec ton domaine | `https://mon-portfolio.ch` |
| GitHub Pages | `https://mon-pseudo.github.io/nom-du-depot/` |
| Exemple réel de l'école (GitHub Pages) | `https://code.eracom-pedagogique.ch/font-selector/` |

**Exemple Infomaniak :**

![Adresse pour Infomaniak](img/07-ss-url-infomaniak.png)

**Exemple GitHub Pages :** attention, sur GitHub l'adresse finit par **le nom du dépôt** (`/mon-portfolio/`). Il ne faut pas l'oublier.

![Adresse pour GitHub Pages](img/08-ss-url-github.png)

### 4.2 Le mode d'export : ZIP

Va dans **Settings → Deployment** et vérifie que **Deployment method** est sur **ZIP Archive** (c'est le réglage par défaut).

![Deployment : ZIP Archive](img/09-ss-deployment-zip.png)

---

## 5. Exporter le site

### 5.1 Lancer l'export

Va dans **Simply Static → Dashboard** :

1. Laisse **Full Site**.
2. Clique sur **Push**.

![Lancer l'export](img/10-ss-push.png)

L'export prend de quelques secondes à quelques minutes selon la taille du site.

### 5.2 Télécharger le ZIP

Quand c'est fini, dans **Activity Log**, clique sur **Click here to download**.

![Télécharger le ZIP](img/11-ss-telecharger-zip.png)

Dans **Export Log**, tu peux voir quelques erreurs **404** (par exemple de petites icônes du thème). Ce n'est en général pas grave : vérifie surtout que le site s'affiche bien une fois en ligne.

### 5.3 Décompresser et vérifier

1. Double-clique sur le ZIP : un dossier apparaît à côté.

![Le ZIP et le dossier décompressé](img/12-zip-finder.png)

2. Ouvre le dossier. Tu dois y voir un fichier **`index.html`** : c'est ta **page d'accueil**.

![index.html dans le dossier](img/13-dossier-index-html.png)

**Règle d'or :** en ligne, `index.html` doit être **directement à la racine** (dans le dossier du site sur Infomaniak, ou à la racine du dépôt sur GitHub), pas dans un sous-dossier.

Ce qu'on envoie en ligne, c'est **le contenu de ce dossier** (tous les fichiers et dossiers qu'il contient).

---

## Chemin A : Infomaniak (offre étudiant)

Il te faut un **Hébergement Web** Infomaniak avec un site créé dessus.

### A.1 Ouvrir le gestionnaire de fichiers (Web FTP)

1. Va sur le **Manager Infomaniak** → **Web & Domains** → **Websites**.

![Manager Infomaniak : Websites](img/21-infomaniak-websites.png)

2. Clique sur ton **hébergement**.
3. Dans le menu de gauche, clique sur **FTP / SSH**.
4. Clique sur le bouton **Web FTP** : le gestionnaire de fichiers s'ouvre dans le navigateur (pas besoin de mot de passe FTP).

Guide officiel : <https://faq.infomaniak.com/1130>

### A.2 Envoyer les fichiers

1. Ouvre le **dossier de ton site** (en général `/sites/mon-portfolio.ch/`).
2. S'il contient déjà une page par défaut (`index.html`), supprime-la ou remplace-la.
3. Deux cas :

**Ton ZIP fait moins de 50 Mo** (cas le plus simple) :

- Glisse-dépose le **fichier ZIP** dans la fenêtre Web FTP.
- Fais un clic droit sur le ZIP → **Décompresser**.
- Vérifie que `index.html` est **directement** dans le dossier du site. Si les fichiers sont dans un sous-dossier (`simply-static-1-…`), déplace-les d'un niveau vers le haut.
- Supprime le ZIP.

**Ton ZIP fait plus de 50 Mo** (le Web FTP refuse les fichiers de plus de 50 Mo) :

- Installe un logiciel FTP gratuit, par exemple **FileZilla** ou **Cyberduck**.
- Tes identifiants (hôte, utilisateur, mot de passe) sont dans le Manager → ton hébergement → **FTP / SSH**.
- Glisse **le contenu du dossier décompressé** dans le dossier du site.

Guide officiel : <https://faq.infomaniak.com/1083>

### A.3 Vérifier

Ouvre `https://mon-portfolio.ch` dans le navigateur.

Si le domaine n'est pas encore prêt, Infomaniak donne une **adresse de prévisualisation** : Manager → ton site → **Avancé** → *URL de prévisualisation* (`xxx.preview.infomaniak.website`). Guide : <https://faq.infomaniak.com/2060>

---

## Chemin B : GitHub Pages

### B.0 Un exemple réel : le site de l'école

L'outil **font-selector** de l'école est publié exactement comme ça :

- Le **dépôt** GitHub : <https://github.com/eracom/font-selector>, avec un **`index.html` à la racine** (1). C'est le même principe que le dossier exporté par Simply Static.
- L'**adresse du site** est indiquée à droite (2).

![Le dépôt eracom/font-selector](img/14-exemple-eracom-depot.png)

- Le **site en ligne** : <https://code.eracom-pedagogique.ch/font-selector/>. L'école a son propre domaine ; sans domaine, l'adresse serait du type `https://eracom.github.io/font-selector/`. Dans les deux cas, l'adresse finit par **le nom du dépôt**.

![Le site font-selector en ligne](img/15-exemple-eracom-site.png)

Pour toi, ce sera : `https://mon-pseudo.github.io/mon-portfolio/`.

### B.1 Créer le dépôt

Sur GitHub : bouton **+** en haut → **New repository**.

1. **Repository name** : le nom de ton site, par ex. `mon-portfolio`. Ce nom sera dans l'adresse du site (c'est le même que dans le réglage [4.1](#41-ladresse-du-futur-site-le-réglage-le-plus-important)).
2. **Public** (obligatoire pour GitHub Pages gratuit).
3. **Create repository**.

![Créer un nouveau dépôt](img/16-github-nouveau-depot.png)

### B.2 Envoyer les fichiers

1. Dans le dépôt : **Add file → Upload files**.

![Add file → Upload files](img/17-github-add-file.png)

2. Glisse **le contenu du dossier décompressé** dans la zone (1) : `index.html` et tous les dossiers. Pas le ZIP, et pas le dossier lui-même.
3. Clique sur **Commit changes** (2).

![Glisser les fichiers puis Commit changes](img/18-github-upload.png)

**Attention aux limites de GitHub :**

- Par le navigateur : **100 fichiers maximum** à la fois et **25 Mo maximum** par fichier.
- Aucun fichier ne peut dépasser **100 Mo**, même avec GitHub Desktop.

Un portfolio exporté contient vite des milliers de fichiers (dans notre exemple : 2 853 fichiers, 450 Mo, dont une vidéo de 271 Mo). Dans ce cas :

- utilise l'app gratuite **GitHub Desktop** : tu ouvres ton dépôt sur l'ordinateur, tu copies le contenu du dossier exporté dedans, puis **Commit** et **Push** ;
- les **grosses vidéos** : compresse-les ou mets-les sur YouTube / Vimeo et intègre-les dans la page.

### B.3 Activer GitHub Pages

1. Dans le dépôt : **Settings**.
2. Menu de gauche : **Pages**.
3. Sous **Source**, ouvre le menu.
4. Choisis **Deploy from a branch**.

![Settings → Pages → Deploy from a branch](img/19-github-pages-source.png)

5. Dans **Branch**, choisis **main** et le dossier **/ (root)**, puis **Save**.

### B.4 Vérifier

Attends 1 à 2 minutes et recharge la page **Settings → Pages**. L'adresse du site s'affiche en haut : **Your site is live at …**

![Le site est en ligne](img/20-github-pages-live.png)

Cette adresse doit être **exactement** celle que tu as mise dans *Static site URL* ([4.1](#41-ladresse-du-futur-site-le-réglage-le-plus-important)). Sinon, corrige le réglage, refais l'export et renvoie les fichiers.

---

## 6. Mettre à jour le site en ligne

À chaque modification :

1. Modifie ton site dans **Local** (WordPress, comme d'habitude).
2. **Simply Static → Push** → télécharge le nouveau ZIP → décompresse.
3. Renvoie les fichiers :
   - **Infomaniak** : remplace les anciens fichiers dans le dossier du site.
   - **GitHub** : **Add file → Upload files** (ou GitHub Desktop) avec les nouveaux fichiers → **Commit changes**.

---

## 7. Problèmes fréquents

| Problème | Cause probable | Solution |
|---|---|---|
| Le site s'affiche sans style, sans images | Mauvaise adresse dans *Static site URL* (ex. oubli de `/nom-du-depot/` sur GitHub) | Corriger [4.1](#41-ladresse-du-futur-site-le-réglage-le-plus-important), refaire le Push, renvoyer les fichiers |
| Erreur 404 sur la page d'accueil | `index.html` n'est pas à la racine (il est dans un sous-dossier) | Remonter les fichiers d'un niveau |
| Les liens renvoient vers `.local` | L'export a été fait avant d'enregistrer l'adresse | Vérifier *Static site URL* → **Save Settings** → refaire le Push |
| GitHub refuse un fichier | Fichier trop lourd (plus de 25 Mo par le navigateur, plus de 100 Mo dans tous les cas) | GitHub Desktop, ou compresser / héberger la vidéo ailleurs |
| Infomaniak Web FTP refuse le ZIP | ZIP de plus de 50 Mo | Utiliser FileZilla ou Cyberduck |
| Le formulaire de contact ne marche pas | Normal : un site statique n'a pas de PHP | Lien `mailto:` ou service externe de formulaire |
| Le site en ligne montre encore l'ancienne version | Cache du navigateur | Recharger avec `Cmd + Shift + R`, attendre quelques minutes |
