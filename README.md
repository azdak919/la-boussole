# La Boussole — journal étudiant fictif

> **Ceci est un journal fictif de test.** Le « Cégep de Val-Fictif », ses personnes et ses articles n’existent pas. Ce dépôt sert uniquement à vérifier qu’une équipe étudiante peut installer et utiliser [Le Kiosque](https://github.com/azdak919/le-kiosque) et [Le Socle](https://github.com/azdak919/le-socle) à partir de zéro. L’indexation par les moteurs de recherche est bloquée.

- **Site publié :** <https://azdak919.github.io/la-boussole/>
- **Plateforme :** [Le Kiosque](https://github.com/azdak919/le-kiosque) (<https://kiosque.le-radar.ca/>) et [Le Socle](https://github.com/azdak919/le-socle) (<https://socle.le-radar.ca/>)

## Démarrage local et vérification

```bash
git clone https://github.com/azdak919/la-boussole.git
cd la-boussole
npm ci
npm test
npm run build
```

Commandes principales définies dans `package.json` :

- `npm test` : exécute la suite de tests du dépôt.
- `npm run build` : reconstruit le site statique à partir du contenu du dépôt.
- `npm run site` : génère la vitrine et la démonstration locale.
- `npm run typecheck` : vérifie les types TypeScript.

## Structure et guides du dépôt

```
la-boussole/
├── content/                # Articles et contenus éditoriaux fictifs
├── media/                  # Photos et médias (Wikimedia Commons, crédits indiqués)
├── theme/                  # Personnalisation visuelle du journal
├── kiosque-config.json     # Configuration du journal
├── kiosque.config.ts       # Configuration technique du générateur
├── AJOUTER-UN-ARTICLE.md   # Guide rapide pour publier un article
├── OWNERS.md               # Liste des responsables (fictifs)
├── RELEVE.md               # Guide de passation d’une cohorte à l’autre
└── RESTAURATION.md         # Procédure de restauration d’une sauvegarde
```

## Licence et crédits

- **Auteur du code :** Azdak (2026) — [azdak-qc@proton.me](mailto:azdak-qc@proton.me)
- **Licence du code :** [GNU GPL v2](LICENSE) (`GPL-2.0-only`), telle que définie dans `LICENSE` et `package.json`.
- **Photos et composants tiers :** photos issues de Wikimedia Commons avec crédits et licences indiqués sur chaque image ; liste complète des composants tiers dans [`THIRD_PARTY.md`](THIRD_PARTY.md).
