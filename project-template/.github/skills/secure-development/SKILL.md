---
name: secure-development
description: Applique une démarche Security by Design lors de la conception, de l'implémentation ou de la revue d'une fonctionnalité, API ou application.
---

# Secure Development

1. Identifie les actifs, les données sensibles, les utilisateurs et les frontières de confiance.
2. Établis les scénarios d'abus plausibles et les contrôles nécessaires.
3. Vérifie authentification, autorisation, validation serveur, encodage de sortie et gestion des erreurs.
4. Vérifie stockage des secrets, chiffrement, TLS, sessions, journaux et configuration.
5. Vérifie dépendances, licences, maintenance et vulnérabilités connues avec les outils disponibles.
6. Ajoute des tests négatifs : utilisateur non autorisé, entrée invalide, ressource absente, données trop volumineuses et erreurs externes.
7. Exécute les contrôles disponibles et rapporte les résultats réels.
8. Classe les risques et bloque la recommandation de livraison en présence d'un risque critique ou élevé non traité.

Ne lance pas de test intrusif sur une cible externe ou de production sans autorisation explicite.
