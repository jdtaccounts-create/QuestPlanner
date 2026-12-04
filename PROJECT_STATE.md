# État du projet — QuestPlanner

## Données et responsabilités

QuestPlanner lit le catalogue et les images de `%LOCALAPPDATA%\DofusCompanionData` en lecture seule. DofusCompanion possède la synchronisation, le verrou et l’installation/mise à jour des applications. Les données de quêtes, succès, catégories et exclusions restent propres à QuestPlanner. Aucune donnée curatée ni import de quête n’est modifié dans ce chantier; l’import reste suspendu faute de registre de source de vérité par quête.

Le moteur Sync embarqué, sa ressource Windows, les écritures/suppressions d’assets communs et l’updater Tauri d’exécution sont retirés. `latest.json` et les paquets signés restent le canal de distribution consommé par le launcher.

## Refonte UI

Le layout a été reconstruit autour de `DcFrostPanel`, `DcField`, `DcAction`, `DcScrollArea` et `DcFrostOverlay` (stables selon le package), plus `DcCheckControl` et `DcItemAction` (expérimentaux, créés dans DofusCompanionUI pour ce chantier). Les résultats de recherche, objectifs, alternatives et étapes de craft restent des compositions QuestPlanner.

La dépendance UI est épinglée au commit de revue 092485a5a610c41fcaf20c19daba1cf51f44d499 via HTTPS. Le workflow Windows consomme le secret Actions DOFUSCOMPANION_UI_READ_TOKEN pour lire le dépôt privé, puis supprime les identifiants Git temporaires après npm ci. Le jeton doit avoir uniquement Contents: Read sur DofusCompanionUI et être ajouté à chaque dépôt consommateur. Aucun composant expérimental n’est déclaré conforme et aucune occurrence applicative n’est marquée COVERED.

## Vérifications et limites

- Build de DofusCompanionUI : **PASS** (`npm run build`, typecheck, bundle Vite et déclarations de types).
- `npm run build` de QuestPlanner : **PASS** (Vite; bundle principal 134.16 kB).
- `rustfmt`, `cargo metadata`, JSON Tauri et `git diff --check` : **PASS**.
- GitHub Actions Windows : la précédente exécution s’est arrêtée avant compilation car le dépôt UI privé était inaccessible. Le workflow prend maintenant en charge le secret DOFUSCOMPANION_UI_READ_TOKEN; après l’avoir ajouté au dépôt, relancer le job Windows.
- Revue visuelle humaine : en attente; les nouveaux contrôles restent expérimentaux.
- Aucun import ou changement de source des données de quête n’a été réalisé.
- Aucune suite de tests n’a été exécutée dans cette passe.
- Branche de revue poussée sur le dépôt GitHub existant; aucune visibilité modifiée, aucune signature ou release créée.
