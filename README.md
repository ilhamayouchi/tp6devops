# TP 6 DevOps — Tests et intégration continue

[![CI](https://github.com/ilhamayouchi/tp6devops/actions/workflows/ci.yml/badge.svg)](https://github.com/ilhamayouchi/tp6devops/actions/workflows/ci.yml)

Cette calculatrice Node.js expose trois fonctions dans `src/calculator.js` : `add`, `subtract` et `multiply`. Jest vérifie chaque opération.

## Exécution locale

```bash
git clone https://github.com/ilhamayouchi/tp6devops.git
cd tp6devops
npm ci
npm test
npm run test:coverage
```

Ouvrir `coverage/lcov-report/index.html` pour explorer la couverture.

## De l’échec à la réussite

1. Les tests d’addition et de soustraction passent. En remplaçant temporairement la somme par zéro, Jest signale que 5 était attendu et renvoie le code 1.
2. [Échec volontaire sur GitHub Actions](https://github.com/ilhamayouchi/tp6devops/actions/runs/52299982349) — Le test exige que `multiply(2, 3)` renvoie 6. La fonction manque encore, donc deux tests passent et un échoue.
3. [Correction de la multiplication](https://github.com/ilhamayouchi/tp6devops/actions/runs/52300099971) — Le même test passe après l’ajout de la fonction. Jest renvoie le code 0.

## Rapports

À chaque push sur `main` et pour chaque pull request vers cette branche, GitHub Actions installe les dépendances avec `npm ci` sous Node.js 18 et lance Jest. Dans le résumé de l’exécution, télécharger **test-report** pour le XML JUnit ou **coverage-report** pour les fichiers HTML et LCOV. Les rapports sont archivés même si un test échoue.

![Capture du rapport de couverture Jest](rapport.png)
