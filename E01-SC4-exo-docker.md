# 📝  Dockerisation d'une application PHP

**Objectif :** Cloner un projet, créer une image Docker personnalisée et la publier sur le Docker Hub pour la rendre portable.

---

### Étape 1 : Récupération du code source
Nous avons commencé par installer Git et récupérer les fichiers du projet depuis GitHub.

* **Installation :** `sudo apt install git -y`
* **Commande :** `git clone https://github.com/O-clock-Aldebaran/E01-SC4-exo-docker-ValT-13`

> **Le terminal montrant le clonage réussi avec le token.** 
> ![Clonage du dépôt](install_de_git.png)

---

### Étape 2 : Analyse du Dockerfile
Vérification du contenu du fichier de configuration.

* **Commande :** `cat Dockerfile`

> **Le contenu du Dockerfile affiché dans le terminal.** 
> ![Contenu du Dockerfile](dockerfile.png)

---

### Étape 3 : Compilation de l'image (Build)
Transformation du `Dockerfile` en image.

* **Commande :** `sudo docker build -t my-hello-docker .`

> ![Contenu du Dockerfile](compiler_avec_docker_build.png)

---

### Étape 4 : Lancement et test local
Déploiement du conteneur sur le port 8888.

* **Commande :** `sudo docker run -d -p 8888:80 --name mon-premier-conteneur my-hello-docker`
* **Vérification :** `sudo docker ps`

> **Le résultat de la commande `docker ps` montrant le conteneur actif sur le port 8888.** 
> ![Conteneur en cours d'exécution](résultat_compilation1.png)

---

### Étape 5 : Publication sur Docker Hub (Push)
Partage de l'image sur le registre public.

1. **Connexion :** `sudo docker login -u vallys13`
2. **Tagage :** `sudo docker tag my-hello-docker:latest vallys13/my-hello-docker-val:latest`
3. **Envoi :** `sudo docker push vallys13/my-hello-docker-val:latest`

> **Le terminal montrant les barres de progression du "push" réussi.** 
>![Push vers Docker Hub](push.png)

---

### Étape 6 : Validation finale
Confirmation de la disponibilité sur le cloud.

* **Commande :** `sudo docker manifest inspect vallys13/my-hello-docker-val:latest`

> **La page de ton dépôt Docker Hub montrant le tag "latest" ou le résultat du manifest inspect.** 
> ![Validation Docker Hub](image_bien_remonte_dans_docker_hub1.png)
> ![Validation Docker Hub](image_bien_remonte_dans_docker_hub.png)

---

**Conclusion :** L'exercice est terminé avec succès. L'application est dockerisée et disponible sur le compte Docker Hub `vallys13`.