---
layout: page
title: Domaine
permalink: domaine.html
---

### Obtenir son nom de domaine

## L’obtention et la configuration d’un nom de domaine

L’obtention d’un nom de domaine permet d’attribuer une adresse unique et personnalisée à votre site internet.
Il facilite l’accès à votre portfolio et renforce votre identité professionnelle.
Il est relié à votre hébergeur par un système appelé DNS (Domain Name System), permettant de traduire
votre adresse internet en une adresse IP correspondant au serveur hébergeant votre site.

Plusieurs plateformes permettent de s’en procurer un, notamment :
- [Infomaniak](https://www.infomaniak.com/fr/domaines)
- [OVHcloud](https://www.ovhcloud.com/fr/domains/)
- [Hostinger](https://www.hostinger.com/fr/nom-de-domaine)

Un paiement annuel est généralement nécessaire. Infomaniak propose par exemple un domaine en .ch
à 5 CHF la première année, puis à 10,70 CHF par an. Le prix varie selon l’extension choisie (.ch, .com, .design, etc.).

Privilégiez un nom court, facilement mémorisable et représentatif de votre activité.
Exemples : www.jeandupont.ch, www.dupontdesign.com ou www.dupont.studio.

### Obtention et configuration

1. Recherchez votre nom de domaine sur la plateforme choisie et vérifiez sa disponibilité.
2. Sélectionnez votre extension, créez un compte et procédez au paiement.
3. Accédez à votre éditeur de site (Squarespace, WordPress.com, etc.).
4. Rendez-vous dans Paramètres > Domaines > Connecter un domaine existant.
5. Récupérez les informations DNS fournies et recopiez-les dans l’espace de gestion de votre fournisseur.

Sur [Infomaniak](https://manager.infomaniak.com/), accédez à Nom de domaine > Zone DNS > Ajouter un enregistrement.

Exemple de configuration pour Squarespace (Type / Hôte / Valeur) :
- CNAME / Code personnel fourni / verify.squarespace.com
- CNAME / www / ext-cust.squarespace.com
- A / @ / 198.185.159.144
- A / @ / 198.185.159.145
- A / @ / 198.49.23.144
- A / @ / 198.49.23.145

Pour WordPress.com, vous pouvez également remplacer les serveurs DNS de votre fournisseur par :
- ns1.wordpress.com
- ns2.wordpress.com
- ns3.wordpress.com

Utilisez uniquement les paramètres correspondant à votre plateforme et préservez vos configurations de messagerie.
L’activation du domaine peut prendre jusqu’à 72 heures. Vérifiez ensuite son accessibilité en HTTPS.

### Le référencement naturel (SEO)

Le référencement naturel permet d’améliorer la visibilité de votre site sur les moteurs de recherche.
Par exemple, les recherches « iPhone » ou « AirPods Pro » proposent régulièrement le site officiel d’Apple
grâce à la pertinence de ses contenus, ses mots-clés, sa notoriété et ses liens hypertextes.

Les paramètres SEO de votre éditeur permettent de personnaliser les titres, descriptions et adresses de vos pages.
Exemple : « Jean Dupont – Graphiste indépendant à Lausanne » ou www.jeandupont.ch/creation-logo.

[Google Search Console](https://search.google.com/search-console/) permet également de suivre votre référencement.
Un code de vérification fourni par Google peut être ajouté à votre zone DNS sous forme d’enregistrement TXT :
google-site-verification=VOTRE_CODE_PERSONNEL

Vous pourrez ensuite transmettre votre plan de site (sitemap.xml) et consulter les recherches menant à votre portfolio.