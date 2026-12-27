# Docker Compose Multi-Service Stack

A three-service stack defined with Docker Compose: a MySQL database, phpMyAdmin connected to it, and an nginx web server. Built as a Docker practice exercise covering image management, the container lifecycle and Compose.

## Services

| Service | Image | Container | Host port |
|---|---|---|---|
| `mysql` | `mysql:latest` | `db_container` | 3306 |
| `phpmyadmin` | `phpmyadmin:latest` | `phpadmin_container` | 8080 |
| `nginx` | `nginx:latest` | `web_container` | 8081 |

phpMyAdmin reaches the database through `PMA_HOST: mysql` and starts after it (`depends_on`).

## Running it

```bash
cp .env.example .env        # then set your own MYSQL_ROOT_PASSWORD
docker compose up -d
docker compose ps
```

- phpMyAdmin: http://localhost:8080 (user `root`, the password from `.env`)
- nginx: http://localhost:8081

```bash
docker compose logs mysql   # logs of one service
docker compose up -d --build
docker compose down         # stop and remove the stack
```

The database password is read from `.env`, which git ignores. Compose refuses to start if it is not set.

## The same stack without Compose

The exercise first built the stack by hand, which shows what Compose automates:

```bash
docker pull mysql
docker pull phpmyadmin
docker pull nginx

docker network create quiz-net
docker run -d --name db_container --network quiz-net -e MYSQL_ROOT_PASSWORD=<password> -p 3306:3306 mysql
docker run -d --name phpadmin_container --network quiz-net -e PMA_HOST=db_container -p 8080:80 phpmyadmin
docker run -d --name web_container -p 8081:80 nginx
```

Container management commands practised:

```bash
docker ps                       # running containers
docker ps -a                    # all containers
docker images                   # downloaded images
docker logs db_container
docker stop db_container
docker restart web_container
docker rm -f phpadmin_container
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' db_container
docker exec -it db_container mysql -u root -p
docker port web_container
```

## Concepts covered

- **`docker stop` vs `docker kill`**: `stop` sends SIGTERM and gives the container time to shut down cleanly; `kill` sends SIGKILL and ends it immediately.
- **Environment variables**: supply configuration such as passwords, ports and hostnames, so one image can run with different settings.
- **`depends_on`**: controls start order, so phpMyAdmin starts after MySQL. It does not wait for the database to be ready to accept connections.
- **Removing all stopped containers**: `docker container prune`.
- **Pulling an image that already exists locally**: Docker checks the registry and downloads only if the tag points to a newer image.
