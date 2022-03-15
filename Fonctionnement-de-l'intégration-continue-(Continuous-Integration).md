## Structure des branches.
Nous avons utilisé la structure de branche basé sur [Gitflow](https://www.atlassian.com/fr/git/tutorials/comparing-workflows/gitflow-workflow). Cela nous a permis de vérifier en plusieurs étapes, l'intégralité du code et sa conformité aux exigences avant de le déployer en production.

### `main`
Branche principale, déploiement en production.
Il est interdit de pousser un commit directement sur cette branche, il faut merge les changements depuis la branche `develop` ou à partir d'une branche `hotfix`