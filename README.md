# Copilot Dev Identity — Starter Pack

Environnement personnel de développement pour VS Code + GitHub Copilot.

## Contenu

- `PERSONAL-IDENTITY.md` : règles personnelles à ajouter dans les instructions **User** de VS Code.
- `project-template/.github/copilot-instructions.md` : règles communes du dépôt.
- `project-template/.github/agents/` : agent coordinateur et agents spécialisés.
- `project-template/.github/skills/` : procédures réutilisables.
- `project-template/.github/instructions/` : règles ciblées par type de fichier.

## Installation recommandée sur Windows 10

### A. Ajouter les règles personnelles (une seule fois)

1. Ouvrir VS Code.
2. Ouvrir la vue Chat / Agents.
3. Exécuter `Chat: Open Customizations` depuis `Ctrl+Shift+P`.
4. Ouvrir l'onglet **Instructions**.
5. Dans la section **User**, créer une instruction personnelle.
6. Copier le contenu de `PERSONAL-IDENTITY.md`.
7. Enregistrer puis ouvrir une nouvelle session Copilot pour tester.

L'emplacement exact de l'instruction personnelle est géré par VS Code. Ne déplacez pas manuellement le fichier si VS Code l'a créé dans un autre emplacement.

### B. Installer les règles dans un projet

1. Décompresser l'archive.
2. Ouvrir le dossier `project-template`.
3. Copier son dossier `.github` dans la racine de ton dépôt.
4. Si ton dépôt possède déjà `.github/copilot-instructions.md`, fusionner les règles au lieu d'écraser le fichier.
5. Ouvrir la racine du dépôt dans VS Code.
6. Exécuter `Chat: Open Customizations` et vérifier que les instructions, agents et skills sont détectés.

Structure attendue dans le dépôt :

```text
mon-projet/
└── .github/
    ├── copilot-instructions.md
    ├── agents/
    ├── instructions/
    └── skills/
```

## Comment travailler

- Pour une tâche complexe : commence avec `Engineering Lead` et demande un plan avant toute modification.
- Pour une tâche spécialisée : sélectionne l'agent correspondant.
- Pour une procédure répétable : invoque le skill depuis le menu `/` de Copilot.
- Pour les changements sensibles : demande explicitement une revue à `Security Engineer` et `Code Reviewer`.

## Politique de sécurité

Ce pack fournit des consignes, pas une certification de sécurité. Il ne remplace pas les tests, les revues humaines, les protections GitHub, les contrôles CI/CD ni une analyse spécialisée. Ne donne jamais à un agent un secret réel. Vérifie les commandes proposées avant leur exécution.

## Personnalisation

Ce pack est un point de départ. Il faut adapter les règles au dépôt, à ses versions, à son équipe et à ses contraintes de production. Une règle moderne n'est pas automatiquement appropriée si elle casse la compatibilité ou augmente le risque.
