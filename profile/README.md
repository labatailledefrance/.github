# La Bataille de France

Jeu vidéo open source de reconquête de la France face aux zombies, en 2030 : monde à l'échelle 1:1, temps réel, une seule partie multijoueur persistante ; client natif pour Linux.

Site : https://labatailledefrance.fr

| Dépôt | Rôle |
|---|---|
| `beta1-common` | Code partagé : géographie, formats des tiles, du graphe routier et de la carte, catalogue, protocole |
| `beta1-server` | Serveur de simulation (Bevy sans rendu) |
| `beta1-client` | Client natif Linux (Bevy, Vulkan) |
| `beta1-datachain` | Chaîne de données : sources IGN et INSEE vers tiles, graphe routier, carte et lieux ; météo de Météo-France |
| `beta1-assets` | Manifeste des assets tiers, téléchargement et conversion (Blender) |
| `beta1-helm` | Chart `game` : serveur, Jobs de données (tiles, assets), météo, serveur de données |

Le code est sous licence AGPL-3.0-or-later. Pour contribuer : [CONTRIBUTING.md](https://github.com/labatailledefrance/.github/blob/main/CONTRIBUTING.md).
