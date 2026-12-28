# Contribuer à La Bataille de France

Merci de votre intérêt. Ce guide vaut pour tous les dépôts de l'organisation, sauf s'ils ont le leur.

## Langue

Le projet est français : issues, PR, documentation et commentaires du code en **français**.

Dans le code, les **termes techniques restent en anglais** : `handshake`, `encode`, `Reader`, `hash`, `broadcast`, `queue`, `--listen`… Les traduire les rend méconnaissables et les éloigne de la documentation des bibliothèques. Le vocabulaire du jeu (tile, zombie, unité, ravitaillement, commune) et les textes affichés au joueur sont en français.

## Licence et DCO

Le code est sous **AGPL-3.0-or-later**, la documentation (dépôt `documentation`) sous **CC-BY-SA-4.0**. En contribuant, vous certifiez le [Developer Certificate of Origin](https://developercertificate.org/) : vous avez le droit de soumettre votre contribution sous la licence du dépôt. Chaque commit porte la ligne :

```
Signed-off-by: Prénom Nom <adresse@exemple.fr>
```

`git commit -s` l'ajoute. La CI refuse une PR dont un commit n'en a pas, ou dont la ligne ne correspond pas à l'auteur.

## Commits signés

La branche `main` n'accepte que des **commits signés** (GPG, SSH ou S/MIME) et vérifiés par GitHub. Voir [la documentation de GitHub](https://docs.github.com/fr/authentication/managing-commit-signature-verification). Un commit : `git commit -s -S`.

## Proposer une modification

1. Forkez le dépôt et créez une branche.
2. Faites passer localement : `cargo fmt --check`, `cargo clippy --all-targets --locked -- -D warnings`, `cargo nextest run --locked` (ou `cargo test --locked`).
3. Dans un dépôt Rust du jeu, faites la **revue d'analyse** de votre branche avec l'outil [analyse](https://github.com/labatailledefrance/analyse) : `analyse revue <dépôt>`. Elle mesure ce que vos changements touchent (fonctions longues, appels vers d'autres domaines, cycles, ressemblances, règles d'architecture) et pose les questions à se poser sur l'implémentation. Corrigez ce qui doit l'être, et résumez la revue dans la PR. La CI la fait aussi sur chaque PR : elle est dans le résumé du job « règles d'architecture ».
4. Ouvrez une PR vers `main`. Toutes les vérifications de la CI doivent passer, dont les règles d'architecture (`analyse regles`) ; l'historique reste linéaire (rebase, pas de commit de fusion).

## Règles du code

- **Rust**, édition 2024, version de la chaîne fixée par `rust-toolchain.toml`.
- **Pas de code `unsafe`** : les crates le refusent (`unsafe_code = "forbid"`). Une exception se justifie dans la PR et dans le code.
- **Dépendances** : versions exactes (`=x.y.z`), dernière version publiée, sous une licence compatible AGPL (vérifié par `cargo deny`).
- **Déterminisme** : la simulation donne le même résultat quel que soit le nombre de threads ; un calcul en tâche de fond rend son résultat à un tick fixé à son lancement.
- **Architecture** : chaque dépôt fixe ses règles dans `analyse.toml` (longueur des fonctions et des fichiers, un domaine n'écrit que ses données, pas de cycle entre modules, pas de doublon, la cadence du tick jamais en dur : `TICKS_PER_SECOND`). Ce qui les enfreignait à leur arrivée est la dette d'`analyse-dette.toml`, qui ne peut que rétrécir : la CI refuse toute nouvelle infraction. Une exception légitime à un motif s'écrit dans le code : `// analyse: autorise <motif> : raison`.
- **Systèmes** : le serveur tourne sous Linux ; le client et l'éditeur de scénario aussi sous Windows et macOS, où la CI passe clippy. Le code propre à un système passe par `cfg!(target_os = …)` (compilé partout, donc vérifié partout) plutôt que `#[cfg(…)]` quand c'est possible ; les chemins par `Path`, jamais en dur.

## Serveur : plugins et phases

Le serveur (`beta1-server`) est une application Bevy découpée en **un plugin par domaine** (tiles, zombies, unités, combat, logistique…). Règles vérifiées en revue :

- Un plugin **possède** ses composants, ses systèmes et ses messages : il lit les composants des autres, il **n'écrit que les siens**.
- Les plugins ne s'appellent pas : ils échangent des **messages** (`combat` émet `ZombieAbattu`, un autre plugin le consomme).
- Chaque système se range dans une **phase** du tick ; l'ordre des phases est déclaré à un seul endroit, `src/app.rs`.
- La **détection d'ambiguïté** est en erreur : deux systèmes qui touchent la même donnée sans ordre déclaré empêchent le démarrage. Déclarez l'ordre, ne la désactivez pas.
- Chaque plugin se teste seul, dans une `App` minimale avec un petit catalogue de test.

## Données du jeu : TOML dans des mods

Ce qui **décrit** le jeu (unités, armes, munitions, ressources, constructions, lieux, scénario, paramètres des zombies) est en **données** ; ce qui le **fait tourner** est en Rust. Une valeur de jeu n'a rien à faire dans le code.

- Un fichier **TOML par objet**, référencé par identifiant, dans un mod ; le contenu officiel est le mod `base` (`beta1-server/mods/base/`). Les textes affichés sont des clés de traduction Fluent.
- **Validation stricte** au démarrage : champs inconnus refusés, références et bornes vérifiées. Vérifiez avec `beta1-server --check` (lancé aussi par la CI) ; le JSON Schema du dépôt doit rester à jour.
- Le catalogue compilé entre dans le hash d'état : changer une donnée, c'est redémarrer le monde.

## Mods

Un mod est un **dossier autonome** : `mod.toml` (identifiant, version, dépendances), ses fichiers TOML, ses textes et ses assets (`assets.toml`). Il ne contient **que des données** : aucun code de mod n'est chargé à l'exécution. Pour changer un comportement, **forkez** le serveur (sous AGPL, votre fork doit publier son code à ses joueurs). Les mods ne sont pas isolés : un opérateur ne charge que des mods auxquels il fait confiance. La partie officielle ne charge que `base`.

## Assets

Aucun asset tiers (modèle, texture, son, police) n'est versionné. Pour en ajouter un, inscrivez-le au manifeste de `beta1-assets` (URL, empreinte, licence, auteur). Licences acceptées pour le mod `base` : CC0-1.0, CC-BY-3.0, CC-BY-4.0, CC-BY-NC-4.0, OFL-1.1 ; ODbL pour les monuments modélisés d'après OpenStreetMap ; tout autre modèle seulement avec l'autorisation de son auteur (`LicenseRef-autorisation-auteur`). Les autres mods déclarent leurs licences. Les modèles 3D faits par IA sont acceptés, aux mêmes conditions de licence et de qualité que les autres ; dites-le dans la PR.

## Sécurité

Ne signalez pas une vulnérabilité dans une issue publique : voir [SECURITY.md](SECURITY.md).
