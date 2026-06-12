# Jour 1 - Job 01 Symfony

Le fichier `docker-compose.yml` permet de définir et de démarrer plusieurs containers Docker en même temps. Chaque **service** correspond à un container.

### `services:`
Déclare la liste de tous les containers (services) que Docker Compose va créer et gérer.
### Service `app` — PHP 8.3 FPM
```yaml
image: php:8.3-fpm
```
Utilise l'image officielle PHP version 8.3 en mode FPM (FastCGI Process Manager), qui permet à Nginx de communiquer avec PHP pour traiter les requêtes.

```yaml
container_name: symfony_app
```
Donne un nom fixe au container (`symfony_app`) pour pouvoir le retrouver facilement avec `docker exec` ou d'autres commandes.

```yaml
working_dir: /var/www/html
```
Définit le répertoire de travail par défaut à l'intérieur du container. Toutes les commandes exécutées dans le container partent de ce dossier.

```yaml
- ./app:/var/www/html
```
Monte le dossier local `./app` (code source Symfony) dans le container à `/var/www/html`. Toute modification en local est immédiatement visible dans le container.

```yaml
- app_logs:/var/log/php
```
Monte un volume Docker nommé `app_logs` pour stocker les logs de PHP-FPM de façon persistante (les logs ne disparaissent pas si le container redémarre).

```yaml
- app_cache:/var/www/html/var
```
Monte un volume nommé `app_cache` pour le dossier `var/` de Symfony qui contient le cache et les sessions. Cela évite de regénérer le cache à chaque redémarrage.

```yaml
networks:
  - symfony_network
```
Connecte ce container au réseau interne `symfony_network` pour qu'il puisse communiquer avec les autres containers (Nginx, MySQL...).

---

### Service `webserver` — Nginx

```yaml
image: nginx:stable
```
Utilise l'image officielle Nginx en version stable. Nginx est le serveur web qui reçoit les requêtes HTTP et les transmet à PHP-FPM.

```yaml
container_name: symfony_webserver
```
Nomme le container `symfony_webserver` pour l'identifier facilement.

```yaml
ports:
  - "8080:80"
```
Redirige le port `8080` de ta machine vers le port `80` du container. L'application Symfony est donc accessible sur `http://localhost:8080`.

```yaml
- ./app:/var/www/html
```
Monte le code source Symfony pour que Nginx puisse servir les fichiers statiques (CSS, JS, images) depuis le dossier `public/`.

```yaml
- ./nginx:/etc/nginx/conf.d
```
Monte le dossier local `./nginx/` (qui contient `default.conf`) dans le container pour que Nginx utilise ta configuration personnalisée.

```yaml
- nginx_logs:/var/log/nginx
```
Volume persistant pour stocker les logs d'accès et d'erreurs de Nginx.

```yaml
depends_on:
  - app
```
Indique que le container Nginx doit démarrer **après** le container `app` (PHP). Cela garantit que PHP est prêt avant que Nginx ne lui transmette des requêtes.

```yaml
networks:
  - symfony_network
```
Connecte Nginx au même réseau que PHP pour qu'ils puissent communiquer.

---

### Service `database` — MySQL 8.0

```yaml
image: mysql:8.0
```
Utilise l'image officielle MySQL version 8.0 comme moteur de base de données relationnelle.

```yaml
container_name: symfony_db
```
Nomme le container `symfony_db`. Ce nom est utilisé comme **hostname** dans l'URL de connexion Symfony (`@symfony_db:3306`).

```yaml
PMA_HOST: symfony_db
```
Variable d'environnement indiquant l'hôte MySQL à phpMyAdmin (utile pour la configuration interne).

```yaml
MYSQL_ROOT_PASSWORD: root
```
Définit le mot de passe du compte `root` de MySQL.

```yaml
MYSQL_DATABASE: symfony
```
Crée automatiquement une base de données nommée `symfony` au premier démarrage du container.

```yaml
MYSQL_USER: symfony
MYSQL_PASSWORD: symfony
```
Crée un utilisateur `symfony` avec le mot de passe `symfony`, ayant accès à la base de données `symfony`.

```yaml
ports:
  - "3306:3306"
```
Expose le port MySQL `3306` sur ta machine locale pour pouvoir te connecter avec un client SQL externe si besoin.

```yaml
- db_data:/var/lib/mysql
```
Volume persistant pour stocker les données MySQL. Sans ce volume, toutes les données seraient perdues à chaque redémarrage du container.

```yaml
networks:
  - symfony_network
```
Connecte MySQL au réseau partagé pour que PHP et phpMyAdmin puissent y accéder.

---

### Service `adminer`

```yaml
image: adminer
```
Utilise l'image officielle Adminer, un outil léger de gestion de bases de données accessible via le navigateur.

```yaml
container_name: symfony_adminer
```
Nomme le container `symfony_adminer`.

```yaml
restart: always
```
Redémarre automatiquement le container s'il s'arrête de façon inattendue (crash, redémarrage machine...).

```yaml
ports:
  - "8081:8080"
```
Redirige le port `8081` local vers le port `8080` du container Adminer. Accessible sur `http://localhost:8081`.

```yaml
depends_on:
  - database
```
Démarre Adminer seulement après que le container MySQL soit lancé.

```yaml
networks:
  - symfony_network
```
Connecte Adminer au réseau pour qu'il puisse accéder à MySQL.

---

### Service `phpmyadmin`

```yaml
image: phpmyadmin/phpmyadmin
```
Utilise l'image officielle phpMyAdmin, interface web complète pour administrer MySQL.

```yaml
container_name: symfony_phpmyadmin
```
Nomme le container `symfony_phpmyadmin`.

```yaml
restart: always
```
Redémarre automatiquement le container en cas d'arrêt inattendu.

```yaml
ports:
  - "8082:80"
```
Redirige le port `8082` local vers le port `80` du container phpMyAdmin. Accessible sur `http://localhost:8082`.

```yaml
PMA_HOST: symfony_db
```
Indique à phpMyAdmin l'adresse du serveur MySQL à utiliser (`symfony_db` = nom du container MySQL sur le réseau Docker).

```yaml
MYSQL_ROOT_PASSWORD: root
```
Mot de passe root MySQL transmis à phpMyAdmin pour l'authentification.

```yaml
PMA_PMADB: phpmyadmin
```
Nom de la base de données interne utilisée par phpMyAdmin pour stocker sa propre configuration.

```yaml
PMA_CONTROLUSER: symfony
PMA_CONTROLPASS: symfony
```
Compte utilisé par phpMyAdmin pour gérer ses tables internes de configuration.

```yaml
depends_on:
  - database
```
S'assure que MySQL est démarré avant phpMyAdmin.

```yaml
networks:
  - symfony_network
```
Connecte phpMyAdmin au réseau partagé.

```yaml
- phpmyadmin_data:/var/lib/phpmyadmin
```
Volume persistant pour sauvegarder les données internes de phpMyAdmin (configuration, bookmarks...).

---

### `networks:`

```yaml
networks:
  symfony_network:
    driver: bridge
```
Crée un réseau Docker privé de type `bridge`. Ce réseau permet aux containers de communiquer entre eux par leur nom (`symfony_db`, `symfony_app`...) sans exposer ces communications à l'extérieur.

---

### `volumes:`

```yaml
volumes:
  db_data:          # Pour MySQL
  phpmyadmin_data:  # Pour phpMyAdmin
  app_logs:         # Logs PHP-FPM
  app_cache:        # Cache et sessions Symfony
  nginx_logs:       # Logs Nginx persistants
```
Déclare tous les volumes nommés utilisés dans ce fichier. Docker les crée et les gère automatiquement. Ils persistent les données même si les containers sont supprimés et recréés.

---

## URL

| Service    | URL                   |
|------------|-----------------------|
| Symfony    | http://localhost:8080 |
| Adminer    | http://localhost:8081 |
| phpMyAdmin | http://localhost:8082 |
| MySQL      | localhost:3306        |

---

## Explication du fichier `nginx/default.conf`

Ce fichier configure Nginx pour qu'il serve l'application Symfony et transmette les requêtes PHP au container PHP-FPM.

```nginx
server {
```
Ouvre un bloc de configuration pour un serveur virtuel Nginx. Tout ce qui est à l'intérieur définit le comportement de ce serveur.

```nginx
listen 80;
```
Nginx écoute les connexions entrantes sur le port `80` (port HTTP standard). C'est ce port qui est mappé vers `8080` sur ta machine via le `docker-compose.yml`.

```nginx
server_name localhost;
```
Définit le nom de domaine de ce serveur virtuel. Ici `localhost`, ce qui signifie que ce bloc répond aux requêtes adressées à `localhost`.

```nginx
root /var/www/html/public;
```
Définit le dossier racine depuis lequel Nginx sert les fichiers. Pour Symfony, c'est le dossier `public/` qui contient le fichier `index.php` (point d'entrée unique de l'application).

```nginx
index index.php index.html;
```
Définit les fichiers à servir automatiquement quand une URL pointe vers un dossier. Nginx cherchera d'abord `index.php`, puis `index.html`.

```nginx
location / {
    try_files $uri /index.php$is_args$args;
}
```
Pour toutes les requêtes, Nginx essaie d'abord de trouver un fichier correspondant à l'URL (`$uri`). Si aucun fichier n'existe, il redirige vers `index.php` en transmettant les paramètres (`$is_args$args`). C'est le mécanisme du **front controller** de Symfony : toutes les routes passent par `index.php`.

```nginx
location ~ \.php$ {
```
Bloc qui s'applique à toutes les URLs se terminant par `.php`. Le `~` indique une correspondance par expression régulière.

```nginx
    include fastcgi_params;
```
Inclut le fichier de paramètres FastCGI standard de Nginx (variables d'environnement transmises à PHP).

```nginx
    fastcgi_pass app:9000;
```
Transmet la requête PHP au container `app` (PHP-FPM) sur le port `9000`. `app` correspond au nom du service dans le `docker-compose.yml`, résolu automatiquement via le réseau Docker.

```nginx
    fastcgi_index index.php;
```
Définit le fichier d'index par défaut pour les requêtes FastCGI.

```nginx
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
```
Transmet à PHP-FPM le chemin complet du fichier à exécuter, en combinant le dossier racine (`$document_root`) et le nom du script (`$fastcgi_script_name`).

```nginx
location ~ /\.ht {
    deny all;
}
```
Bloque l'accès à tous les fichiers commençant par `.ht` (comme `.htaccess` ou `.htpasswd`). C'est une mesure de sécurité pour empêcher l'exposition de fichiers de configuration sensibles.

---

## Explication du fichier `Dockerfile`

Le `Dockerfile` sert à construire une image Docker personnalisée pour le container PHP. On l'utilise ici pour partir de l'image PHP officielle et y ajouter Composer, qui est indispensable pour installer les dépendances Symfony.

```dockerfile
FROM php:8.3-fpm
```
Définit l'image de base à utiliser. Ici `php:8.3-fpm` : PHP version 8.3 en mode FPM (FastCGI Process Manager). Tout ce qui suit s'exécute par-dessus cette image.

```dockerfile
RUN apt-get update && apt-get install -y curl unzip git
```
Met à jour la liste des paquets Linux disponibles dans le container (`apt-get update`), puis installe trois outils nécessaires :
- `curl` : pour télécharger l'installateur de Composer
- `unzip` : pour décompresser les archives (utilisé par Composer)
- `git` : pour que Composer puisse récupérer des dépendances depuis des dépôts Git

```dockerfile
RUN curl -sS https://getcomposer.org/installer | php \
```
Télécharge l'installateur officiel de Composer depuis `getcomposer.org` et l'exécute avec PHP. Cela génère un fichier `composer.phar` dans le répertoire courant.

```dockerfile
&& mv composer.phar /usr/local/bin/composer
```
Déplace le fichier `composer.phar` vers `/usr/local/bin/composer`, ce qui le rend accessible comme commande globale dans tout le container (on peut taper `composer` depuis n'importe quel dossier).

---

<p align="center">
  <img src="images/1.png" width="800"/>
</p>

<p align="center">
  <img src="images/2.png" width="800"/>
</p>

<p align="center">
  <img src="images/3.png" width="800"/>
</p>

<p align="center">
  <img src="images/4.png" width="800"/>
</p>

<p align="center">
  <img src="images/5.png" width="800"/>
</p>

<p align="center">
  <img src="images/6.png" width="800"/>
</p>

<p align="center">
  <img src="images/7.png" width="800"/>
</p>

<p align="center">
  <img src="images/8.png" width="800"/>
</p>

<p align="center">
  <img src="images/9.png" width="800"/>
</p>

<p align="center">
  <img src="images/10.png" width="800"/>
</p>

<p align="center">
  <img src="images/11.png" width="800"/>
</p>

<p align="center">
  <img src="images/12.png" width="800"/>
</p>

<p align="center">
  <img src="images/13.png" width="800"/>
</p>

<p align="center">
  <img src="images/14.png" width="800"/>
</p>

<p align="center">
  <img src="images/15.png" width="800"/>
</p>

<p align="center">
  <img src="images/16.png" width="800"/>
</p>

<p align="center">
  <img src="images/17.png" width="800"/>
</p>

<p align="center">
  <img src="images/18.png" width="800"/>
</p>

<p align="center">
  <img src="images/19.png" width="800"/>
</p>

<p align="center">
  <img src="images/20.png" width="800"/>
</p>

<p align="center">
  <img src="images/21.png" width="800"/>
</p>

## User + Admin de connexion 

Admin : admin@gmail.com mdp : 123456
User : user@gmail.com mdp : 123456