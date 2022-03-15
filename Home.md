Welcome to the hvaccontroller-python-template wiki!

Documentation relative à l'exécution du projet.

## Prérequis.

- [Python](https://www.python.org/)

  Version 3

- [Docker](https://www.docker.com/)

- Éditeur de texte
  - [PyCharm](https://www.jetbrains.com/pycharm/features/)
  - [Visual Studio Code](https://code.visualstudio.com/)

## Configuration
1. Clonez ce dépôt (_repository_).
2. [Installation et activation](https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/) de l'environnement virtuel
3. Installer les librairies nécessaires avec la commande: `pip install -r requirements.txt` 
4. Lancez le script `main.py` à l'aide de la commande: `python main.py`
### Variables d'environnement
* `HVAC_HOST`: Lien HTTP de l'API du capteur de température.
* `HVAC_TOKEN`: API token nécessaire pour faire les requêtes HTTP
* `MIN_TEMP`: Température minimale pour que le capteur déclenche l'induction de chaleur
* `MAX_TEMP`: Température minimale pour que le capteur déclenche l'induction de froid
* `NB_TICK`: Nombre de ticks durant lesquels le capteur va induire de la chaleur ou du froid.
## Structure des branches.
Nous avons utilisé la structure de branche basé sur [Gitflow](https://www.atlassian.com/fr/git/tutorials/comparing-workflows/gitflow-workflow). Cela nous a permis de vérifier en plusieurs étapes, l'intégralité du code et sa conformité aux exigences avant de le déployer en production.

### `main`
Branche principale, déploiement en production.
Il est interdit de pousser un commit directement sur cette branche, il faut merge les changements depuis la branche `develop` ou à partir d'une branche `hotfix`
### `develop`
Branche où  on teste l'ensemble des fonctionnalités. C’est dans cette branche que chaque morceau de fonctionnalité est testé avec l'ensemble de l'application. En bref cette branche s'assure que les fonctionnalités vont fonctionner avec l'ensemble de l'application avant qu'elles soient mises en production.
### `feature`
Branche utilisée pour commencer les développements et les tests de nouvelles fonctionnalités. Lorsqu'une fonctionnalité a fini d'être développé, un pull request pointant vers `develop` doit être créé et approuvé pour être merger.
### `bug`
Branche utilisée pour lister et regler les erreurs dans le code.
### `hotfix`
Branche utilisé pour regler les erreurs directement sur la branche principale (main)
#### Note
les branches `feature`, `bug` et `hotfix` sont des branches à cycle de vie court. Une fois que la fonctionnalité développée ou bug corrigé, la branche est effacée.
## Nommage des branches
### `feature/`
Une branche commençant de cette façon implique qu'elle est liée à une issue de type `enhancement`
### `bug/`
Une branche commençant de cette façon implique qu'elle liée à un issue de type `bug`
### `hotfix/`
Une branche commençant de cette façon implique qu'elle contient du code qui sera immédiatement mergé dans main, ainsi elle doit contenir un minimum de code (juste assez pour régler le problème) 
