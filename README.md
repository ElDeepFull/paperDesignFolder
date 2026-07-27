# Paper Design Folder

Ce dépôt sert d'espace de travail pour les projets **Paper Design** : conception, prototypage et itération sur des maquettes avant leur passage en développement.

## Objectif

Centraliser les livrables de design (wireframes, maquettes, specs, assets) d'un ou plusieurs projets, de manière organisée et versionnée avec Git.

## Structure proposée

```
paperDesignFolder/
├── projets/            # Un sous-dossier par projet ou par feature
│   └── nom-du-projet/
│       ├── sketches/   # Croquis, wireframes bas-fidélité
│       ├── mockups/    # Maquettes haute-fidélité (exports Figma, images, PDF)
│       ├── specs/      # Spécifications de composants, notes de design
│       └── assets/     # Icônes, images, polices, tokens de design
├── templates/          # Modèles réutilisables (specs, checklists, etc.)
└── README.md
```

Adaptez cette arborescence selon vos besoins réels ; l'important est de garder une convention cohérente entre les projets.

## Workflow suggéré

1. **Créer un dossier de projet** dans `projets/` pour chaque nouvelle initiative.
2. **Itérer du croquis à la maquette** : commencer dans `sketches/`, affiner dans `mockups/`.
3. **Documenter les décisions** dans `specs/` (anatomie des composants, variantes, états, accessibilité).
4. **Versionner régulièrement** avec des commits clairs décrivant l'évolution du design.
5. **Exporter les assets finaux** dans `assets/` une fois validés, prêts pour l'intégration.

## Conventions

- Noms de fichiers en minuscules, avec tirets (`-`) comme séparateurs.
- Préfixer les versions itératives si nécessaire (`v1-`, `v2-`, ...).
- Privilégier des formats ouverts et légers (SVG, PNG, PDF) pour les exports.

## Contribuer

- Créer une branche par projet ou par lot de modifications.
- Décrire dans le message de commit *pourquoi* le changement a été fait, pas seulement *quoi*.
