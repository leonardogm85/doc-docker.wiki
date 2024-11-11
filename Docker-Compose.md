### Example: Traefik
~~~
# 1. Create a network
docker network create -d overlay traefik-public

# 2. Create a file to deploy Traefik (HTTP)
vim traefik_deploy_http.yaml

# 3. File content to deploy Traefik (HTTP)
version: '3'
services:
  reverse-proxy:
    image: traefik:v2.0.2
    command:
      - "--providers.docker.endpoint=unix:///var/run/docker.sock"
      - "--providers.docker.swarmmode=true"
      - "--providers.docker.exposedbydefault=false"
      - "--providers.docker.network=traefik-public"
      - "--entrypoints.web.address=:80"
    ports:
      - 80:80
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks:
      - traefik-public
    deploy:
      placement:
        constraints:
          - node.role == manager
networks:
  traefik-public:
    external: true

# 4. Create a service for Traefik
docker stack deploy traefik -c traefik_deploy_http.yaml

# 5. List services
docker service ls

# 6. Fetch the logs of Trafik service
docker service logs -f traefik_reverse-proxy

# 7. Create a file to deploy App (Store)
vim app_example_1.yaml

# 8. File content to deploy App (Store)
version: '3'
services:
  store:
    image: linuxtips/nginx-prometheus-exporter:1.0.0
    networks:
      - traefik-public
    deploy:
      labels:
        - "traefik.enable=true"
        - "traefik.http.routers.store.rule=Host(`store.nerd.com.br`)"
        - "traefik.http.routers.store.entrypoints=web"
        - "traefik.http.services.store.loadbalancer.server.port=80"
networks:
  traefik-public:
    external: true

# 9. Create a service for App (Store)
docker stack deploy store -c app_example_1.yaml

# 10. List services
docker service ls

# 11. Add a new line in "C:\Windows\System32\drivers\etc\hosts"
10.20.20.101 store.nerd.com.br

# 12. Access address in browser
http://store.nerd.com.br

# 13. Create a file to deploy App (Shop)
vim app_example_2.yaml

# 14. File content to deploy App (Shop)
version: '3'
services:
  shop:
    image: linuxtips/nginx-prometheus-exporter:2.0.0
    networks:
      - traefik-public
    deploy:
      labels:
        - "traefik.enable=true"
        - "traefik.http.routers.shop.rule=Host(`shop.nerd.com.br`)"
        - "traefik.http.routers.shop.entrypoints=web"
        - "traefik.http.services.shop.loadbalancer.server.port=80"
networks:
  traefik-public:
    external: true

# 15. Create a service for App (Shop)
docker stack deploy shop -c app_example_2.yaml

# 16. List services
docker service ls

# 17. Add a new line in "C:\Windows\System32\drivers\etc\hosts"
10.20.20.101 shop.nerd.com.br

# 18. Access address in browser
http://shop.nerd.com.br

# 19. Create a file to deploy Traefik (HTTPS)
vim traefik_deploy_https.yaml

# 20. File content to deploy Traefik (HTTPS)
version: '3'
services:
  reverse-proxy:
    image: traefik:v2.0.2
    command:
      - "--providers.docker.endpoint=unix:///var/run/docker.sock"
      - "--providers.docker.swarmmode=true"
      - "--providers.docker.exposedbydefault=false"
      - "--providers.docker.network=traefik-public"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.websecure.address=:443"
      - "--certificatesresolvers.letsencryptresolver.acme.httpchallenge=true"
      - "--certificatesresolvers.letsencryptresolver.acme.httpchallenge.entrypoint=web"
      - "--certificatesresolvers.letsencryptresolver.acme.email=leonardogm85@gmail.com"
      - "--certificatesresolvers.letsencryptresolver.acme.storage=/letsencrypt/acme.json"
    ports:
      - 80:80
      - 443:443
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - traefik-certificates:/letsencrypt
    networks:
      - traefik-public
    deploy:
      placement:
        constraints:
          - node.role == manager
volumes:
  traefik-certificates:
networks:
  traefik-public:
    external: true

# 21. Update Traefik service
docker stack deploy traefik -c traefik_deploy_https.yaml

# 22. List services
docker service ls

# 23. Fetch the logs of Trafik service
docker service logs -f traefik_reverse-proxy

# 24. Remove App (Store) service
docker service rm store_store

# 25. Create a file to deploy App (Shop) (HTTPS)
vim app_example_3.yaml

# 26. File content to deploy App (Store) (HTTPS)
version: '3'
services:
  store:
    image: linuxtips/nginx-prometheus-exporter:1.0.0
    networks:
      - traefik-public
    deploy:
      labels:
        - "traefik.enable=true"
        - "traefik.http.routers.store.rule=Host(`store.nerd.com.br`)"
        - "traefik.http.routers.store.entrypoints=websecure"
        - "traefik.http.routers.store.tls.certresolver=letsencryptresolver"
        - "traefik.http.services.store.loadbalancer.server.port=80"
networks:
  traefik-public:
    external: true

# 27. Create a service for App (Store) (HTTPS)
docker stack deploy store -c app_example_3.yaml

# 28. List services
docker service ls

# 29. Access address in browser
https://store.nerd.com.br

# 30. Create a file to deploy Traefik (Dashboard)
vim traefik_deploy_dashboard.yaml

# 31. File content to deploy Traefik (Dashboard)
version: '3'
services:
  reverse-proxy:
    image: traefik:v2.0.2
    command:
      - "--providers.docker.endpoint=unix:///var/run/docker.sock"
      - "--providers.docker.swarmmode=true"
      - "--providers.docker.exposedbydefault=false"
      - "--providers.docker.network=traefik-public"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.websecure.address=:443"
      - "--certificatesresolvers.letsencryptresolver.acme.httpchallenge=true"
      - "--certificatesresolvers.letsencryptresolver.acme.httpchallenge.entrypoint=web"
      - "--certificatesresolvers.letsencryptresolver.acme.email=leonardogm85@gmail.com"
      - "--certificatesresolvers.letsencryptresolver.acme.storage=/letsencrypt/acme.json"
      - "--api.insecure=true"
      - "--api.dashboard=true"
    ports:
      - 80:80
      - 443:443
      - 8080:8080
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - traefik-certificates:/letsencrypt
    networks:
      - traefik-public
    deploy:
      placement:
        constraints:
          - node.role == manager
volumes:
  traefik-certificates:
networks:
  traefik-public:
    external: true

# 32. Update Traefik service
docker stack deploy traefik -c traefik_deploy_dashboard.yaml

# 33. List services
docker service ls

# 34. Fetch the logs of Trafik service
docker service logs -f traefik_reverse-proxy

# 35. Access address in browser
http://10.20.20.101:8080
~~~

### Example: Nginx
~~~
# 1. Create a file to deploy Nginx
vim docker-compose.yml

# 2. File content to deploy Nginx
version: '3'
services:
  web:
    image: nginx:latest
    deploy:
      replicas: 5
      resources:
        limits:
          cpus: "0.1"
          memory: 50M
      restart_policy:
        condition: on-failure
    ports:
      - "8080:80"
    networks:
      - webserver
networks:
  webserver:

# 3. Deploy a new stack
docker stack deploy -c docker-compose.yml my-nginx

# 4. List networks (my-nginx_webserver)
docker network ls

# 5. List services (my-nginx_web)
docker service ls

# 6. List stacks (my-nginx)
docker stack ls

# 7. List the tasks in the stack
docker stack ps my-nginx

# 8. List the services in the stack
docker stack services my-nginx

# 9. Remove stack (my-nginx)
docker stack rm my-nginx

# 10. List networks (my-nginx_webserver)
docker network ls

# 11. List services (my-nginx_web)
docker service ls

# 12. List stacks (my-nginx)
docker stack ls
~~~

### Example: WordPress and MySQL
~~~
# 1. Create a file to deploy WordPress and MySQL
vim docker-compose.yml

# 2. File content to deploy WordPress and MySQL
version: '3'
services:
  db:
    image: mysql:latest
    volumes:
      - db_data:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: somewordpress
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    ports:
      - "8000:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
volumes:
  db_data:

# 3. Deploy a new stack
docker stack deploy -c docker-compose.yml my-wp

# 4. List networks (my-wp_default)
docker network ls

# 5. List volume (my-wp_db_data)
docker volume ls

# 6. List services (my-wp_db and my-wp_wordpress)
docker service ls

# 7. List stacks (my-wp)
docker stack ls

# 8. List the tasks in the stack
docker stack ps my-wp

# 9. List the services in the stack
docker stack services my-wp

# 10. Fetch the logs of MySQL service
docker service logs -f my-wp_db

# 11. Fetch the logs of WordPress service
docker service logs -f my-wp_wordpress

# 12. Access address in browser
http://10.20.20.101:8000
~~~

### Example: Nginx and Visualizer
~~~
# 1. Create a file to deploy Nginx and Visualizer
vim docker-compose.yml

# 2. File content to deploy Nginx and Visualizer
version: '3'
services:
  web:
    image: nginx:latest
    deploy:
      placement:
        constraints:
          - node.labels.DC == UK
      replicas: 5
      resources:
        limits:
          cpus: "0.1"
          memory: 50M
      restart_policy:
        condition: on-failure
    ports:
      - "8080:80"
    networks:
      - webserver
  visualizer:
    image: dockersamples/visualizer:stable
    ports:
      - "8888:8080"
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock"
    deploy:
      placement:
        constraints: [node.role == manager]
    networks:
      - webserver
networks:
  webserver:

# 3. List nodes in the swarm
docker node ls

# 4. Add or update a node label (DC=UK) (VM01)
docker node update --label-add DC=UK vm01.swarm

# 5. Deploy a new stack
docker stack deploy -c docker-compose.yml my-nv

# 6. List stacks (my-nv)
docker stack ls

# 7. List the tasks in the stack
docker stack ps my-nv

# 8. Access address in browser
http://10.20.20.101:8888

# 9. List nodes in the swarm
docker node ls

# 10. Add or update a node label (DC=UK) (VM03)
docker node update --label-add DC=UK vm03.swarm

# 11. List services (my-nv_web and my-nv_visualizer)
docker service ls

# 12. Scale Visualizer services (my-nv_web)
docker service scale my-visualizer_web=10

# 13. List the tasks in the stack
docker stack ps my-nv

# 14. Access address in browser
http://10.20.20.101:8888
~~~

### Example: Voting App
~~~
# VoutingApp (Python), WorkerApp (.NET), ResultApp (NodeJs), Redis, PostgreSQL and Visualizer

# 1. Create a file to deploy Voting App
vim docker-compose.yml

# 2. File content to deploy Voting App
version: '3'
services:
  redis:
    image: redis:alpine
    ports:
      - 6379
    networks:
      - frontend
    deploy:
      replicas: 2
      update_config:
        parallelism: 1
        delay: 10s
        order: start-first
      rollback_config:
        parallelism: 1
        delay: 10s
        failure_action: continue
        monitor: 60s
        order: stop-first
      restart_policy:
        condition: on-failure
  db:
    image: postgres:9.4
    volumes:
      - db-data:/var/lib/postgresql/data
    networks:
      - backend
    deploy:
      placement:
        constraints: [node.role == manager]
    environment:
      POSTGRES_HOST_AUTH_METHOD: trust
  vote:
    image: dockersamples/examplevotingapp_vote:before
    ports:
      - 5000:80
    networks:
      - frontend
    depends_on:
      - redis
    deploy:
      replicas: 2
      update_config:
        parallelism: 2
      restart_policy:
        condition: on-failure
  result:
    image: dockersamples/examplevotingapp_result:before
    ports:
      - 5001:80
    networks:
      - backend
    depends_on:
      - db
    deploy:
      replicas: 1
      update_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure
  worker:
    image: dockersamples/examplevotingapp_worker
    networks:
      - frontend
      - backend
    deploy:
      mode: replicated
      replicas: 1
      labels: [APP=VOTING]
      restart_policy:
        condition: on-failure
        delay: 10s
        max_attempts: 3
        window: 120s
      placement:
        constraints: [node.role == manager]
  visualizer:
    image: dockersamples/visualizer:stable
    ports:
      - 8080:8080
    stop_grace_period: 1m30s
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    deploy:
      placement:
        constraints: [node.role == manager]
networks:
  frontend:
  backend:
volumes:
  db-data:

# 3. Deploy a new stack
docker stack deploy -c docker-compose.yml vote

# 4. List networks (vote_frontend, vote_backend and vote_default)
docker network ls

# 5. List volumes (vote_db-data)
docker volume ls

# 6. List services (vote_redis, vote_db, vote_vote, vote_result, vote_worker e vote_visualizer)
docker service ls

# 7. Access address in browser (vote_vote)
http://10.20.20.101:5000

# 8. Access address in browser (vote_result)
http://10.20.20.101:5001
~~~
