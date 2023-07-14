# English
>    Here is a list of all available permissions.  
   Sub-permissions give their mother permission. For example, `tigerreports.staff.teleport` gives `tigerreports.staff` permission.  
<br>

| Permission  | Effect  |
| ----------- | ------- |
| `tigerreports.report` | Allows to report a player with `/report` _(not needed if `PermissionRequired` is disabled in config.yml)_.
| `tigerreports.report.exempt` | Prevents other players from reporting us.
| `tigerreports.staff` | Allows to see and process the reports, and access to players statistics (`/reports user <player>` command).
| `tigerreports.staff.teleport` | Allows to teleport to participants of a report.
| `tigerreports.staff.archive` | Allows to archive reports.
| `tigerreports.staff.archive.auto` | Allows to automatically archive a report when processing it.
| `tigerreports.staff.delete` | Allows to delete reports.
| `tigerreports.staff.advanced` | Allows to manage important and done reports and see the advanced data of the reports.
| `tigerreports.staff.*` | Gives all permissions related to reports processing.
| `tigerreports.manage` | Allows to reload the plugin and change players statistics.
| `tigerreports.*` | Gives all permissions.

<br>

--------------------------------------------------------------------------------

# Français
>    Voici une liste des permissions disponibles.  
   Les sous-permissions donnent accès à leur permission mère. Par exemple, `tigerreports.staff.teleport` donne la permission `tigerreports.staff`.  
<br>

| Permission  | Effet  |
| ----------- | ------ |
| `tigerreports.report` | Autorise à signaler un joueur via `/report` _(non nécessaire si `PermissionRequired` est désactivé dans config.yml)_.
| `tigerreports.report.exempt` | Empêche les autres joueurs de nous signaler.
| `tigerreports.staff` | Autorise à voir et traiter tous les signalements, ainsi qu'à accéder aux statistiques des joueurs (commande `/reports user <joueur>`).
| `tigerreports.staff.teleport` | Autorise à se téléporter aux joueurs impliqués dans un signalement.
| `tigerreports.staff.archive` | Autorise à archiver les signalements.
| `tigerreports.staff.archive.auto` | Permet d'archiver automatiquement les signalements que l'on traite.
| `tigerreports.staff.delete` | Autorise à supprimer les signalements.
| `tigerreports.staff.advanced` | Autorise à gérer les signalements importants et traités ainsi qu'à voir les données avancées des signalements.
| `tigerreports.staff.*` | Donne toutes les permissions de gestion des signalements.
| `tigerreports.manage` | Autorise à recharger (reload) le plugin et à modifier les statistiques des joueurs.
| `tigerreports.*` | Donne toutes les permissions du plugin.