# GATSA — liens

Page « link in bio » de GATSA (streamer Valorant) : liens Twitch, TikTok, Instagram et Discord, et un espace pro (`#pro`) pour les marques, avec compteurs d'abonnés.

- `index.html` — la page complète (HTML/CSS/JS, aucune dépendance)
- `counts.json` — chiffres d'abonnés lus par la page ; Twitch et Discord sont mis à jour chaque nuit par une tâche planifiée

## Mise à jour automatique

Le workflow `.github/workflows/update-counts.yml` tourne chaque nuit : il récupère les followers Twitch (via decapi.me) et les membres Discord (API d'invitation), met à jour `counts.json` et le commit. TikTok et Instagram se modifient à la main dans `counts.json`.

Lancer à la main : onglet **Actions** → « Mise à jour des compteurs » → **Run workflow**.
