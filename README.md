# La Boussole

La Boussole aide les associations, les clubs et les groupes scouts à organiser leurs sorties, les covoiturages et les listes d’attente au même endroit.

**[Essayer la démo 1.0 en français](https://raphaelflipo.github.io/la-boussole/demo.html)** · **[Try the English demo](https://raphaelflipo.github.io/la-boussole/en/demo.html)** · [Visiter le site](https://raphaelflipo.github.io/la-boussole/)

![Tableau des trajets aller et retour dans La Boussole pour macOS](captures/mac-tableau-1100.webp)

_Application macOS 1.0, scénario fictif d’organisation des trajets._

## Essayer un parcours

La démo contient des associations et des personnes fictives. Les actions restent dans la mémoire de l’onglet et le scénario redémarre au rechargement.

| Rôle | Actions à essayer |
| --- | --- |
| [Membre](https://raphaelflipo.github.io/la-boussole/demo.html) | Choisir une association, s’inscrire à une activité et consulter les trajets. |
| [Parent](https://raphaelflipo.github.io/la-boussole/demo.html?role=parent#activites) | Réserver pour la famille et suivre une inscription ou une liste d’attente. |
| [Responsable](https://raphaelflipo.github.io/la-boussole/demo.html?role=owner#administration) | Préparer une activité, créer un sous-groupe et fixer un point de rendez-vous. |

Le [guide du pilote](https://raphaelflipo.github.io/la-boussole/pilote.html) présente les scénarios d’essai. La démo est publique et s’ouvre directement dans le navigateur. Les applications natives 1.0 sont en validation sur invitation. [Disponibilité par plateforme](https://raphaelflipo.github.io/la-boussole/telecharger.html)

## Développer la vitrine

Ce dépôt contient le site bilingue et la démo web, écrits en HTML, CSS et JavaScript. GitHub Pages publie la vitrine sous `/la-boussole/`.

```sh
python3 -m http.server 8000
```

Ouvrir `http://localhost:8000/`. Le contrôle statique `node scripts/audit.mjs` vérifie les liens locaux, les politiques de sécurité et la syntaxe des scripts. Le guide de maintenance décrit aussi le test Playwright de la démo. [Maintenance et publication](MAINTENANCE.md)

© 2026 Raphaël Flipo. Tous droits réservés.
