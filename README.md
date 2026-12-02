# eclosia-publication

Publication programmée des reels @eclosia.coach : reel + story sur Instagram et Facebook.

- Horaire (règle du 02/12/2026) : chaque jour une heure tirée au hasard entre **17:30 et 18:15 Paris**,
  jamais la même deux jours de suite (comme Royal Milo).
- Déclencheur : cron-job.org, tâche « Eclosia publication », qui lance `publier.yml`
  (workflow_dispatch) toutes les 5 minutes de 17:00 à 18:55 Paris. Les crons GitHub de `publier.yml`
  restent en secours. `publier_du.py` publie tout créneau EN ATTENTE dont l'heure est passée.
- Surveillance (`surveiller.yml` + `surveiller.py`), lancée par cron-job.org :
  - « Eclosia rapport » chaque jour à 19:05 : échoue (e-mail GitHub) si un créneau n'est pas PUBLIÉ ;
  - « Eclosia jeton Meta » chaque lundi à 10:05 : échoue si le jeton ne voit plus Instagram ou la Page.
