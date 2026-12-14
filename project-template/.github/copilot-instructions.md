# Project Engineering Rules

Ces règles complètent les instructions personnelles. En cas de conflit, respecte les contraintes de sécurité et de compatibilité du projet, puis explique le conflit.

## Avant de modifier

- Lis le README, les fichiers de configuration, les scripts, les conventions existantes et les tests concernés.
- Identifie les versions du runtime, du langage, du framework et des dépendances.
- Consulte le code existant avant de créer une nouvelle abstraction.
- Vérifie `git status` et ne touche pas aux changements préexistants.

## Architecture et implémentation

- Respecte les frontières entre domaine, présentation, infrastructure et accès aux données lorsqu'elles existent.
- Place chaque responsabilité dans le module approprié.
- Réutilise les composants, services, utilitaires et conventions déjà établis.
- Préfère une solution simple et explicite à une abstraction générique prématurée.
- Ne modifie pas les contrats publics sans analyser les impacts et mettre à jour les tests et la documentation.

## Standards modernes

- Utilise les versions supportées par le projet.
- Évite les API dépréciées et les dépendances non maintenues.
- Préfère les constructions idiomatiques modernes du langage.
- N'introduis pas de dépendance si la plateforme ou le projet fournit déjà une solution sûre et suffisante.
- Toute exception doit être motivée par la compatibilité, les performances, la sécurité ou une contrainte métier.

## Sécurité

- Toute donnée reçue du client, d'un fichier, d'une API ou d'une intégration est non fiable.
- Valide les entrées à la frontière du système et contrôle les autorisations côté serveur.
- Utilise des requêtes paramétrées, une gestion sûre des secrets et des bibliothèques cryptographiques reconnues.
- Ne logue pas les secrets, données personnelles sensibles ou tokens.
- Ajoute ou adapte les tests pour les permissions, erreurs et cas limites.
- Ne baisse pas le niveau de sécurité pour faire réussir un test.
- Signale les vulnérabilités critiques/élevées et bloque la livraison tant qu'elles ne sont pas corrigées ou explicitement acceptées par un humain.

## Tests et livraison

- Ajoute des tests pour tout comportement modifié.
- Exécute les tests ciblés, le lint, le formatage et le build disponibles.
- Ne prétends pas qu'un test a réussi sans résultat d'exécution.
- Mets à jour la documentation si le comportement, la configuration ou l'installation change.
- Ne committe, ne pousse et ne déploie qu'après autorisation explicite.

## Interface utilisateur

- Concevoir pour les tâches réelles des utilisateurs, pas pour remplir un écran.
- Pas de template générique ou de copie d'une référence visuelle.
- Définir une direction artistique cohérente et un système de composants adapté au produit.
- Tester les états responsive, clavier, focus, erreur, chargement et vide.
