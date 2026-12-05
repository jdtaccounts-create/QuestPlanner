# QuestPlanner

QuestPlanner est une application Windows communautaire, gratuite et non officielle pour préparer les items nécessaires aux quêtes et succès DOFUS.

## Présentation

QuestPlanner permet de sélectionner des quêtes, des succès ou des suites de quêtes, puis d'agréger automatiquement les items demandés. Les besoins sont répartis en équipements, consommables et ressources, avec un plan de craft récursif pour distinguer les crafts principaux, les sous-crafts et les ingrédients directement nécessaires.

Le launcher DofusCompanion synchronise le catalogue DofusDB commun et les images dans le dossier local partagé. QuestPlanner lit ces données en lecture seule et conserve ses données de quêtes curatées séparément. L’import des quêtes reste en attente tant qu’un registre n’indique pas la source de vérité de chaque quête.

## Fonctionnalités

- Recherche et sélection de quêtes, succès et suites de quêtes.
- Choix guidés pour les embranchements de quêtes connus.
- Parsing d'une liste de quêtes depuis le presse-papier.
- Agrégation exacte des besoins et des doublons.
- Séparation par équipements, consommables et ressources.
- Quantités possédées ajustables au clavier ou à la molette au survol.
- Cases à cocher synchronisées avec les quantités.
- Plan de craft récursif avec base à craft, sous-crafts et ingrédients.
- Gestion cohérente des ressources partagées entre plusieurs crafts.
- Tri enrichi des ressources par récoltables, origines de monstres, familles, types et ordre alphabétique.
- Liens directs vers les fiches DofusDB.
- Modes clair et sombre.
- Utilisation hors ligne du catalogue commun synchronisé par DofusCompanion.
- Mises à jour de QuestPlanner gérées par DofusCompanion à partir des releases signées.

## Données hors ligne

La base locale commune est stockée dans :

```text
%LOCALAPPDATA%\DofusCompanionData
```

Elle contient le catalogue DofusDB, les recettes, les panoplies, les images utiles et les échecs d'images déjà connus. DofusCompanion est responsable de la synchronisation et du nettoyage; QuestPlanner ne modifie pas ces fichiers.

Les données de quêtes propres à QuestPlanner restent dans l'application et dans son stockage local. Si le catalogue commun manque, lance DofusCompanion et laisse sa synchronisation se terminer.

## Installation et mise à jour

Installez et mettez à jour QuestPlanner depuis [DofusCompanion](https://github.com/jdtaccounts-create/DofusCompanion). Le launcher récupère les releases signées et gère leur installation.

## Désinstallation

La désinstallation Windows retire l'application installée. Le dossier `%LOCALAPPDATA%\DofusCompanionData` n'est pas supprimé automatiquement, car il peut être partagé par plusieurs outils locaux utilisant les mêmes données DOFUS.

Pour tout supprimer après avoir désinstallé les outils concernés, supprimer manuellement :

```text
%LOCALAPPDATA%\DofusCompanionData
```

## Développement local

```powershell
npm ci
npm run smoke
npm run build
npm run dev
```

`npm run smoke` s’exécute sous Windows avec Microsoft Edge et un catalogue complet déjà présent dans `%LOCALAPPDATA%\DofusCompanionData`. Le chemin peut être remplacé avec `QUESTPLANNER_CATALOG_PATH`.

Ouvrir ensuite `http://127.0.0.1:5174`.

## Publication

La procédure de build signé et de release est décrite dans [RELEASE.md](RELEASE.md). La clé privée de signature ne doit jamais être affichée ni commitée.

La CI Windows vérifie le build frontend et la compilation Tauri sans créer de paquet ni publier de release.

## Crédits et droits

QuestPlanner n'est affilié ni à Ankama ni à DofusDB. Les crédits détaillés, conditions d'utilisation des données et mentions de droits figurent dans [NOTICE.md](NOTICE.md).
