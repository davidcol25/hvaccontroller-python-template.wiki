Les modifications apportés sont les suivantes:
- Ajout des fichiers de configuration de kubernetes: les fichiers lab3_configmap.yml, lab3_secrets.yml, lab3_deployment.yml, lab3_docker_secrets.yml
- Ajout des variables d'environnement DB_HOST, DB_USERNAME, DB_PASSWORD, DB_NAME: Aussi, le lien de connection vers la BD mysql donc le lien est: 
  *mysql+mysqlconnector://DB_USERNAME:DB_PASSWORD@DB_HOST/DB_NAME*
- Ce lien nous permet de faire la connexion avec la BD de PlanetScale.

# Utilisation de la librairie [SQLALCHEMY](https://www.sqlalchemy.org/) pour faire la connexion et la creation des tables
L'utilisation de SQLACHEMY qui est un ORM très utilisé en python pour aider à faire le lien entre les entités en python et les tables en mysql.
Avec SQLALCHEMY, nous avons crée les tables Temperature et Evenements afin de sauvegarder les données qui sont recues par le simulateur.

![image](https://user-images.githubusercontent.com/8601759/163026060-6fe1c0c0-bcd7-4cc3-a7be-abf1da65ba12.png)

Ensuite, lorsque nous recevons des données, nous utilisons encore une fois les methodes de SQLALCHEMY pour faire l'insertion des données:

![image](https://user-images.githubusercontent.com/8601759/163026196-79e4a36f-2b47-4823-925a-291c57e1b83e.png)