---
description: Règles de qualité pour le code frontend.
applyTo: "**/*.{js,jsx,ts,tsx,vue,svelte,css,scss,html}"
---

- Respecte la direction artistique et les tokens existants.
- Ne copie pas un template ou un design externe.
- Privilégie accessibilité sémantique, navigation clavier et états explicites.
- Évite les dépendances supplémentaires sans besoin démontré.
- En JS/TS, `const` par défaut, `let` si réaffectation, pas de `var` en nouveau code sans justification.
- En TypeScript, évite `any` ; valide les données externes à la frontière.
- N'expose jamais de secrets ou de contrôles d'autorisation uniquement côté client.
- Ajoute ou adapte les tests pertinents.
