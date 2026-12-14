---
name: validate-change
description: Vérifie une modification avant revue ou livraison en exécutant les contrôles pertinents et en rapportant les résultats.
---

# Validate Change

1. Inspecte le diff et identifie les zones affectées.
2. Détermine les tests ciblés, lint, format, typecheck et build appropriés à partir des scripts réellement présents.
3. Vérifie les changements de sécurité et de dépendances.
4. Exécute les contrôles disponibles dans un ordre proportionné.
5. N'invente aucune commande : lis `package.json`, `pyproject.toml`, Makefile, scripts CI ou documentation.
6. Rapporte chaque commande et son résultat : réussi, échoué, non exécuté.
7. Pour chaque échec, indique s'il est lié au changement ou préexistant, avec preuve.
8. N'effectue pas de commit, push ou déploiement.
9. Termine par un verdict : prêt pour revue, corrections nécessaires ou bloqué.
