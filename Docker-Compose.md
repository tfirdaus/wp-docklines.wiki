Building a local development environment with [Docker Compose](https://docs.docker.com/compose/) is as easy as building a Lego model. This following example shows how to put together our Docker image with [MySQL Docker image](https://hub.docker.com/_/mysql/) and connecting our WordPress install to the database created in the MySQL image.

```yaml
version: '3'
services:
  wordpress:
    image: tfirdaus/wp-docklines:php5.6-apache
    depends_on:
      - mysql
    restart: always
    ports:
      - 8001:80
    volumes:
      - ./wp-content:/var/www/wp-content
    environment:
      WORDPRESS_DB_HOST: mysql:3306
      WORDPRESS_DB_NAME: wordpress
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
  mysql:
    image: mysql:5.5
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
volumes:
  db_data:
```

Then, run `docker-compose up` from the project directory where the `docker-compose.yml` resides. This command pulls the images from Docker hub and starts the WordPress and database containers. Our WordPress site will be available in port `8001` and can be opened in `http://localhost:8001` in a web browser. The site is running on PHP 5.6 with Apache.

To bring down the site and the containers, run `docker-compose down` or `docker-compose --volumes` to remove the containers, default network, and the WordPress database altogether.

### The `wp-content` Directory
Our `docker-compose.yml` configuration above will also mount the `wp-content` directory on our computer to the WordPress container. Files and directories inside the `wp-content` will also be available in the `/var/www/wp-content`. Put the plugins and themes, you want it to load in your WordPress site.

## Attaching phpMyAdmin
It's also possible and so easy to attach [phpMyAdmin](https://www.phpmyadmin.net/) image. It is one of the popular web applications to manage the database. We can, for example, perform import and export, run MySQL query, and change the table entries. 

Below we extend our configuration with the official[phpMyAdmin Docker image](https://hub.docker.com/r/phpmyadmin/phpmyadmin/) and connect it to the MySQL image.

```yaml
version: '3'
services:
  wordpress:
    image: tfirdaus/wp-docklines:php5.6-apache
    depends_on:
      - mysql
    restart: always
    ports:
      - 8001:80
      - 4431:443
    volumes:
      - ./wp-content:/var/www/wp-content
    environment:
      WORDPRESS_DB_HOST: mysql:3306
      WORDPRESS_DB_NAME: wordpress
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
  mysql:
    image: mysql:5.5
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
  phpmyadmin:
    depends_on:
      - mysql
    image: phpmyadmin/phpmyadmin
    restart: always
    ports:
      - 5001:80
    environment:
      PMA_HOST: mysql
      MYSQL_ROOT_PASSWORD: root
volumes:
  db_data:
```

Now, run the `docker-compose up` again. Given the configuration, the phpMyAdmin will be available in port 5001 and can be opened in `http://localhost:8001` in a browser. Use `root` for the username and password.