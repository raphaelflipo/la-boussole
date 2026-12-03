# La Boussole — site de présentation

**[Essayer la démo publique 1.0](https://raphaelflipo.github.io/la-boussole/demo.html)** · **[Try the English demo](https://raphaelflipo.github.io/la-boussole/en/demo.html)** · **[Disponibilité des applications](https://raphaelflipo.github.io/la-boussole/telecharger.html)**

La démonstration web se joue dans le navigateur avec des données fictives. Les applications natives 1.0 sont en validation et restent accessibles sur invitation. [Télécharger les fichiers de la vitrine](https://github.com/raphaelflipo/la-boussole/archive/refs/heads/main.zip).

Ce dossier correspond au dépôt autonome `raphaelflipo/la-boussole`. Il ne faut pas le placer dans le dépôt du portfolio sous un dossier du même nom : GitHub Pages publie déjà ce dépôt à l’adresse `/la-boussole/`.

HTML, CSS et JavaScript statiques, sans compilation ni service payant. Aucun paiement n’est activé. Le code de l’application n’est pas dans ce dépôt.

## État présenté

- La démo 1.0 fonctionne dans la mémoire du navigateur, sans compte.
- La page de disponibilité indique les vérifications effectuées par plateforme et les conditions d’accès aux applications natives.
- Les prix 0 €, 19 €/mois et 49 €/mois sont prévus, sans activation de paiement.

## Modifier les contenus

- `index.html` : présentation du projet et de ses objectifs.
- `fonctionnalites.html`, `associations.html`, `tarifs.html`, `faq.html` : détails.
- `telecharger.html` et `downloads.js` : disponibilité et liens par plateforme.
- `styles.css` : apparence partagée, responsive et modes clair/sombre.
- `theme.js` : reprend la préférence `rf-theme` enregistrée par le portfolio ; sans préférence ou sans JavaScript, le site suit le thème système. La page de compte `action.html` conserve son fonctionnement indépendant.
- `demo.html` / `demo.js` : démonstration fictive. Aucun réseau ni compte.
- `interet.html` / `interest.js` : fiche préparée localement, sans envoi.
- `pilote.html` et `en/pilote.html` : préparation de l’essai privé, scénarios de démarrage, validation par appareil, retours et contrôle de confidentialité.
- `action.html` / `action.js` : liens d’action Firebase (confirmation d’adresse et réinitialisation). Conserver les chemins, les paramètres `mode`, `oobCode`, `apiKey` et les identifiants HTML utilisés par le script.

## Ouvrir un téléchargement réel

Ne pas construire de lien vers une version future. Publier et tester d’abord le vrai fichier ou le canal de distribution, avec ses droits de diffusion et ses instructions.

Dans `downloads.js`, modifier uniquement l’entrée concernée de `RELEASES` :

1. Renseigner `version` et `url` avec les valeurs de la version réellement publiée.
2. Pour une archive/APK, utiliser `delivery: 'file'` et saisir son empreinte `sha256` (64 caractères hexadécimaux).
3. Pour iOS via TestFlight/App Store, utiliser `delivery: 'store'` et l’URL officielle HTTPS (`testflight.apple.com` ou `apps.apple.com`). L’empreinte n’est pas utilisée pour ces liens Apple.
4. Vérifier manuellement que le lien public fonctionne sans connexion au compte du développeur, correspond au bon fichier et que l’installation est documentée. Passer ensuite `verified` à `true` pour cette plateforme seulement.
5. Mettre à jour le texte de disponibilité et de compatibilité dans `telecharger.html`, y compris pour les visiteurs sans JavaScript. Enlever la mention globale « aucun fichier » dès qu’une version est effectivement ouverte.

Le script contrôle la forme de la configuration ; il ne certifie pas le contenu d’un binaire. Sans configuration complète et explicitement vérifiée, le bouton reste une demande de nouvelles par e-mail. Il n’envoie aucun message lui-même.

## Prévisualiser

Depuis ce dossier : `python3 -m http.server 8000`, puis ouvrir `http://localhost:8000/`. Le fonctionnement du site ne dépend pas de Python une fois hébergé sur GitHub Pages.

## Vérifier la démo

`node scripts/audit.mjs` contrôle les liens locaux, la présence de la politique de sécurité et la syntaxe des scripts. Avec Playwright et Chromium déjà disponibles, lancer `node scripts/demo-smoke.cjs` pour tester les pages FR et EN, huit largeurs, les sept rôles, la réservation familiale, la liste d’attente, les départs, les sous-groupes, les messages, l’adhésion et la réinitialisation. Le contrôle intercepte les ressources du site dans le navigateur de test et vérifie l’absence de nouvelles requêtes et d’écriture dans les stockages pendant les interactions.

Les liens `demo.html?role=owner#administration` et `demo.html?role=parent#activites` ouvrent les scénarios locaux documentés dans le guide. Les anciennes URL continuent d’ouvrir le rôle membre par défaut.

## Déploiement

Copier les fichiers de ce dossier à la racine du dépôt `raphaelflipo/la-boussole`, conserver `.nojekyll`, puis publier sur la branche configurée pour Pages. Ne pas remplacer le dépôt privé de l’application. Les pages de compte Firebase ont été conservées.

Baseline de cette révision : `222db96151b2c59339259953807ae1aa740fb771`.

© 2026 Raphaël Flipo. Tous droits réservés.

## Référence 1.0

La page de disponibilité distingue Mac, Android, Windows et l’installation personnelle iPhone. La capture Mac 1.0 montre le scénario familial fictif vérifié.

La refonte graphique et la navigation mobile du commit 8f37d8b ont été intégrées à la référence 1.0, sans remplacement des pages de compte ni des paramètres Firebase. Les polices proviennent du répertoire `/fonts/` du portfolio sur le même domaine.

Contrôles 1.0 : 12 pages et 266 liens locaux, syntaxe JavaScript, 11 pages affichées à 390 et 1440 px sans débordement horizontal. Menu mobile ouvert puis fermé avec Échap, thèmes clair/sombre, contrastes des textes principaux supérieurs à 5,3:1, grossissement visuel 200 % puis restauration. Aucun service worker.


## Refonte mobile 1.0 — captures et vérifications du 12 novembre 2026

La refonte Qt 6/QML est présentée avec son périmètre de validation. Les cinq emplacements de `parcours.html#mobile` portent les attributs `data-native-shot` : `home`, `event`, `ride`, `family`, `organizer`. Les cinq images proviennent du produit iOS build 10006 sur simulateur iPhone 18 Pro sous iOS 27.2. Elles sont encodées en WebP sans perte, sans redimensionnement, avec identité des pixels décodés vérifiée. Aucun écran synthétique ni capture QML de bureau n'est présenté comme capture de téléphone. La galerie porte `data-native-captures="verified-simulator"`.

Les images fournies ont leurs dimensions réelles, un texte alternatif descriptif et une légende indiquant simulateur, plateforme et build. Leur rendu a été vérifié dans Chrome sur ordinateur et au format 375 × 667, en modes clair et sombre. Le menu mobile et sa fermeture avec Échap ont été contrôlés. Conserver les données fictives et ne pas publier identifiant personnel, secret ni document d'exploitation privé. La validation du seul écran ne prouve pas un parcours réseau complet.

La page de confidentialité distingue les fonctions techniques observées de la politique finale à valider. Le brouillon détaillé et le manifeste des captures restent hors de ce dépôt public. Les prix demeurent indicatifs ; aucun paiement, téléchargement ni inscription publique n'est activé par ces modifications. Les statuts par plateforme proviennent des vérifications natives : parcours croisé iOS Simulator / émulateur Android, lancement iPhone physique accepté mais parcours physique incomplet, démarrage Mac ARM/Rosetta, Windows non construit. Aucun gain de performance Android n’est annoncé.

Contrôles de cette mise à jour : 12 pages, 279 liens et ancres locaux résolus, 7 images avec textes alternatifs et dimensions, 6 scripts existants syntaxiquement valides. Les cinq WebP totalisent 678 806 octets contre 1 849 742 octets pour les PNG d’origine, à pixels identiques. Les scripts, les pages d’action de compte et la charte antérieure sont préservés.
