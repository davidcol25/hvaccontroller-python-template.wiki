Notre déploiement sur kubernetes est fait lorsque nous effectuons un fusion de la branche developement vers la branche main. Cinq fichiers de configuration ont été crées pour ce déploiement:

*Fichier Configmap (lab3_configmap.yml)*

Ce fichier permet d'ajouter des variables de configuration qui peuvent être utilisés par les deploiements.

*Fichiers Secrets (lab3_secrets.yml et lab3_docker_secrets.yml)*

Similaire au fichier configmap, ce fichier permet d'initialiser des variables qui peuvent etre utilisés par les deploiements, mais la difference est que ces valeurs ne sont pas visibles afin de garder la securité des variables utilisés. On peut ajouter par exemple les clés d'API, le nom d'usager et mot de passe d'une base des données, etc.

*Fichier Deployment (lab3_deployment.yml)*

Ce fichier contient la configuration des ressources qui seront utilisés par kubernetes afin d'initialiser un déploiement. Ces ressources sont:
- docker-secrets: Ce sont les credentials utilisés pour se connecter à DockerHub et obtenir la dernière image de notre application. Ces secrets sont definies dans le fichier lab3_docker_secrets.yml et ils sont obtenus à l'aide du spec "imagePullSecrets"

- containers: Ce sont les configurations du container qui sera crée par kubernetes à l'aide de l'image Docker obtenue. Ici on peut configurer le nom, le quota des ressources maximale et les variables d'environnement.

- varaibles d'environnement: Ce sont tous les variables qu'on été appliqués à notre cluster de Kubernetes. On peut obtenir ces variables à l'aide de la configuration suivante:
    env:
       - name: HOST
       - valueFrom:
              configMapKeyRef:
                  name: hvac-lab
                  key: hvac_host

Dans cette configuration, on remarque les options valueFrom, configMapKeyRef qui permettent d'aller chercher les valeurs par nom de configmap qui est hvac-lab dans l'exemple et par la clé assigné à la variable, dans l'exemple hvac_host.
