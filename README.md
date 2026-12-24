# Brief marchés

Pipeline Python qui génère et publie automatiquement, chaque jour ouvré, un brief de marchés : taux, actions, pétrole, change, courbes de taux, banques centrales et inflation, accompagnés d'un commentaire sourcé rédigé par Claude.

**Page en ligne : https://jeanfontenas.github.io/brief-marches/** (les briefs précédents sont dans « Archives »)

Projet développé avec Claude Code.

## Fonctionnement

1. **Déclenchement** : GitHub Actions lance le pipeline du lundi au vendredi. Un contrôle horaire garantit un seul brief par jour et gère l'heure d'été et l'heure d'hiver.
2. **Collecte** : les données sont récupérées auprès de sources publiques, principalement par API, puis ajoutées à un historique local de 5 ans.
3. **Calculs** : variations, spread OAT-Bund, point mort d'inflation, pentes et déformation des courbes de taux.
4. **Commentaire** : l'API Claude reçoit les chiffres calculés, recherche l'actualité sur le web et renvoie un commentaire structuré en JSON, avec ses sources.
5. **Publication** : la page est publiée sur GitHub Pages et une notification est envoyée via ntfy.

## Choix de conception

- **Chiffres** : Claude a pour consigne de recopier les chiffres de marché fournis, sans les recalculer. Un contrôle signale dans les journaux ceux du commentaire qui sont absents des données.
- **Tolérance aux pannes** : si une source ne répond pas, le brief sort avec la dernière valeur connue et le signale. Si l'API Claude est indisponible, il sort sans commentaire.
- **Suivi des coûts** : le coût estimé de chaque appel à Claude est enregistré dans `data/couts_claude.csv`.
- **Configuration séparée du code** : indicateurs, courbes, calendriers et modèle se règlent dans `config.yaml`.

## Sources des données

| Donnée | Source |
|---|---|
| Taux français (TEC 1 à 30 ans) | Banque de France, Webstat |
| Taux allemands (6 mois à 30 ans) | Bundesbank, courbe de Svensson |
| Taux américains, point mort 10 ans | US Treasury (courbes nominale et réelle) |
| CAC 40, S&P 500, Brent, WTI, Dubai, euro/dollar | Yahoo Finance (non officiel) |
| Taux de dépôt BCE, IPCH zone euro et France | BCE, Data Portal |
| Fourchette cible de la Fed | Fed de New York, FRED en secours |
| CPI, PCE | FRED (Fed de Saint-Louis) |
| Calendrier de l'inflation en zone euro | Eurostat |

Le site du Financial Times, qui interdit l'usage de son contenu par l'IA, est exclu des recherches de Claude.

## Limites

- L'heure visée est 8 h (heure de Paris), mais la publication peut être nettement plus tardive selon le déclenchement de GitHub Actions.
- Les taux français et allemands sont des valeurs officielles calculées en cours de journée, pas des cours de clôture.
- Il n'existe pas de source quotidienne gratuite pour les BTF français à 3 et 6 mois, ni pour l'Allemagne à 3 mois.
- Les calendriers de la Fed, de la BCE et des publications américaines sont mis à jour à la main dans `config.yaml`.

## Exécution locale

```bash
pip install -r requirements.txt
python -m brief.main --force --no-commentary   # sans appel à Claude
pip install pytest && python -m pytest -q     # tests
```

| Variable d'environnement | Usage |
|---|---|
| `ANTHROPIC_API_KEY` | commentaire de Claude |
| `FRED_API_KEY` | CPI, PCE et sources de secours |
| `BDF_API_KEY` | historique des taux français |

Dans GitHub Actions, ces clés sont stockées en secrets, avec `NTFY_TOPIC` pour les notifications.

## Organisation du dépôt

| Fichier | Rôle |
|---|---|
| `config.yaml` | Réglages : indicateurs, courbes, calendriers, modèle Claude |
| `.github/workflows/brief.yml` | Planification, exécution, publication, notification |
| `brief/gate.py` | Contrôle de l'heure et de l'unicité du brief |
| `brief/sources.py` | Téléchargement des données, une fonction par source |
| `brief/store.py` | Historique local des séries |
| `brief/build.py` | Variations, courbes, banques centrales, inflation, jours fériés |
| `brief/commentary.py` | Appel à Claude, contrôle des chiffres, estimation du coût |
| `brief/render.py` | Génération de la page et des archives |
| `brief/main.py` | Enchaînement des étapes |
| `templates/page.html` | Gabarit de la page |
| `tests/` | Tests automatiques |
| `data/`, `site/` | Historique et pages publiées, mis à jour à chaque brief |ons |
