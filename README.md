# Claude design & motion rules

Des règles de design et d'animation à donner à Claude Code (ou à tout agent IA) pour qu'il cesse de produire des interfaces « IA par défaut ».
*Design and motion rules for Claude Code (or any AI agent), so it stops shipping default-looking AI interfaces.*

## Ce que ça couvre / What it covers

- **Visuel** : palettes OKLCH, bordures en alpha, rayons imbriqués, `100dvh`
- **Direction artistique** : sujet en très grand, texture physique, trois couleurs avec un accent décalé de 120° ou plus
- **Accessibilité** : plancher WCAG 2.2 AA, qui prime sur toutes les autres règles
- **Motion** : easings, durées, stagger, press à 0.97, popovers ancrés sur leur déclencheur, pas de rebond, `prefers-reduced-motion`

## Installation

Pour toutes tes sessions / globally :

```bash
mkdir -p ~/.claude && cat CLAUDE.md >> ~/.claude/CLAUDE.md
```

Pour un seul projet / one project: copy `CLAUDE.md` to the project root, or append it to the existing one.

Ça marche aussi avec Cursor (`.cursor/rules/`) et avec tout agent qui lit un fichier d'instructions.

## Licence

MIT
