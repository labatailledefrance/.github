# La Bataille de France

Jeu vidéo open source de reconquête de la France face aux zombies, en 2030 : monde à l'échelle 1:1, temps réel, une seule partie multijoueur persistante ; client natif pour Linux, Windows et macOS.

Site : https://labatailledefrance.fr

| Dépôt | Rôle |
|---|---|
| `beta1-common` | Code partagé : géographie, formats des tiles, du graphe routier et de la carte, catalogue, protocole |
| `beta1-server` | Serveur de simulation (Bevy sans rendu) |
| `beta1-client` | Client natif Linux, Windows et macOS (Bevy) |
| `beta1-datachain` | Chaîne de données : sources IGN et INSEE vers tiles, graphe routier, carte et lieux ; météo de Météo-France |
| `beta1-assets` | Manifeste des assets tiers, téléchargement et conversion (Blender) |
| `beta1-helm` | Chart `game` : serveur, Jobs de données (tiles, assets), météo, serveur de données |
| `beta1-editor` | Éditeur de scénario : pose les objets du catalogue sur le relief et écrit le TOML du scénario d'un mod |
| `documentation` | Conception du jeu : vision, unités, systèmes, problèmes ouverts et décisions |
| `prototypes` | Prototypes techniques jetables, qui ont fixé l'architecture |
| `website` | Site du jeu, labatailledefrance.fr |
| `.github` | CONTRIBUTING, SECURITY, workflows réutilisables de l'organisation |
| `agent` | Instructions de Claude Code pour le projet |

Le code est sous licence AGPL-3.0-or-later, la documentation sous CC-BY-SA-4.0. Pour contribuer : [CONTRIBUTING.md](https://github.com/labatailledefrance/.github/blob/main/CONTRIBUTING.md).
