## Pre-commit hook
Ce hook est déclenché lorsque nous faisons un commit dans nos répertoires locaux. Ce dernier exécute les tests unitaires et le formatage du code à l'aide de la libraire [Black](https://github.com/psf/black)

## GitHub Action - Run Unit tests
Lorsque nous faisons un push vers le répertoire remote d'une branche '**feature**', le GitHub Action 'Run unit tests' est déclenché, cet action exécute encore une fois les tests unitaires et se termine avec succès si les tests unitaires passent.
Également, lorsque nous créons un pull-request d'une branche '**feature**' vers '**development**' ou de '**development**' vers '**main**', ce GitHub action est exécuté.

## GitHub Action - CI to DockerHub
Lorsque nous faisons un pull-request de développent vers main, le GitHub action CI to DockerHub est exécuté. Ce dernier utilise les actions de GitHub qui construisent l'image de Docker à partir du Dockerfile et ensuite, avec le variables **DOCKERHUB_USERNAME** et **DOCKERHUB_PASSWORD**, qui sont sauvegardées dans des secrets, le GitHub action se connecte à DockerHub et fait le déploiement de la nouvelle image.