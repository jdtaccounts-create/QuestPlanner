# État du projet — QuestPlanner

## Données et responsabilités

QuestPlanner lit le catalogue et les images de `%LOCALAPPDATA%\DofusCompanionData` en lecture seule. DofusCompanion possède la synchronisation, le verrou et l’installation/mise à jour des applications. Les données de quêtes, succès, catégories et exclusions restent propres à QuestPlanner. Aucune donnée curatée ni import de quête n’est modifié dans ce chantier; l’import reste suspendu faute de registre de source de vérité par quête.

Le moteur Sync embarqué, sa ressource Windows, les écritures/suppressions d’assets communs et l’updater Tauri d’exécution sont retirés. `latest.json` et les paquets signés restent le canal de distribution consommé par le launcher.

## Refonte UI

Le layout a été reconstruit autour de `DcFrostPanel`, `DcField`, `DcAction`, `DcScrollArea` et `DcFrostOverlay` (stables selon le package), plus `DcCheckControl` et `DcItemAction` (expérimentaux, créés dans DofusCompanionUI pour ce chantier). Les résultats de recherche, objectifs, alternatives et étapes de craft restent des compositions QuestPlanner.

La dépendance locale `file:../DofusCompanionUI-rebuild` ne fonctionne que dans ces worktrees. Un clone GitHub ou une CI isolée ne résout pas ce chemin; avant publication, distribuer un commit du package, repinner le manifest/lockfile et faire tourner la CI Windows sur cette référence. Aucun composant expérimental n’est déclaré conforme et aucune occurrence applicative n’est marquée `COVERED`.

## Vérifications et limites

- Build de DofusCompanionUI : **PASS** (`npm run build`, typecheck, bundle Vite et déclarations de types).
- `npm run build` de QuestPlanner : **PASS** (Vite; bundle principal 134.16 kB).
- `rustfmt`, `cargo metadata`, JSON Tauri et `git diff --check` : **PASS**.
- Build natif Windows / installateur signé : non vérifié dans l’environnement Cloud; la CI Windows n’a pas été exécutée dans cette passe.
- Revue visuelle humaine : en attente; les nouveaux contrôles restent expérimentaux.
- Aucun import ou changement de source des données de quête n’a été réalisé.
- Aucune suite de tests n’a été exécutée dans cette passe.
- Aucun commit, push, changement de visibilité, signature ou release effectué.
