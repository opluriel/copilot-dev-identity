---
description: Règles de qualité pour le code backend et les API.
applyTo: "**/*.{py,php,java,go,rs,cs,rb,sql}"
---

- Valide les données à la frontière du système.
- Vérifie les autorisations côté serveur pour chaque ressource et action protégée.
- Utilise des requêtes paramétrées et des transactions adaptées.
- Ne logue pas de secrets ou de données sensibles.
- Protège les endpoints avec contrôles de taille, délais, quotas et limitation de débit lorsque nécessaire.
- Gère les erreurs sans exposer les détails internes.
- Ajoute des tests de permissions, erreurs et cas limites.
