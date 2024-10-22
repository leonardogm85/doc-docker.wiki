### run

**Summary**
~~~
docker container run \ # Create and run a new container from an image

  \ # Run container in background
  -d \ # Run container in background and print container ID

  \ # Run container in foreground
  -it \ # Keep STDIN open even if not attached, and Allocate a pseudo-TTY

  \ # Publish a container's port(s) to the host
  -p 5401:5432 \ # Host port : Container port

  \ # Container resources
  -m 128M \ # Memory limit
  --cpus 0.5 \ # Number of CPUs

  \ # Attach a filesystem mount to the container
  --mount type=bind,src=/opt/path-name,dst=/my-data,ro \ # Volume type: bind
  --mount type=volume,src=volume-name,dst=/my-data \ # Volume type: volume

  \ # Mount volumes from the specified container(s)
  --volumes-from container-name \

  \ # Bind mount a volume
  -v /source-directory-name:/destination-directory-name \ # Host path : Container path
  -v /destination-directory-name \ # Only container path

  \ # Set environment variables
  -e POSTGRES_USER=username \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DB=db \

  \ # Healthcheck
  --health-cmd='stat /etc/nginx/nginx.conf || exit 1' \ # Command to run to check health
  --health-interval=20s \ # Time between running the check
  --health-retries=2 \ # Consecutive failures needed to report unhealthy
  --health-timeout=3s \ # Maximum time to allow one check to run
  --health-start-interval=5s \ # Time between running the check during the start period
  --health-start-period=10s \ # Start period for the container to initialize before
                            \ # starting health-retries countdown

  \ # Restart policy to apply when a container exits (default "no")
  \ # - no -> Don't automatically restart the container. (Default)
  \ # - on-failure[:max-retries] -> Restart the container if it exits due to an error,
  \ #     which manifests as a non-zero exit code. Optionally, limit the number of times
  \ #     the Docker daemon attempts to restart the container using the :max-retries
  \ #     option. The on-failure policy only prompts a restart if the container exits
  \ #     with a failure. It doesn't restart the container if the daemon restarts.
  \ # - always -> Always restart the container if it stops. If it's manually stopped,
  \ #     it's restarted only when Docker daemon restarts or the container itself is
  \ #     manually restarted.
  \ # - unless-stopped -> Similar to always, except that when the container is stopped
  \ #     (manually or otherwise), it isn't restarted even after Docker daemon restarts.
  --restart always \

  \ # Container name
  --name my-container \

  \ # Image name
  nginx \

  \ # Command and args
  tar -cvf /backup/bkp-database.tar /data
~~~

**Example: Run container in background and print container ID**
~~~
docker container run -d nginx
~~~

**Example: Run container in foreground (Keep STDIN open even if not attached, and Allocate a pseudo-TTY)**
~~~
docker container run -it nginx
~~~

**Example: Attach a filesystem mount to the container (Type: bind)**
~~~
docker container run -it --mount type=bind,src=/opt/volume-path,dst=/my-data debian
~~~

**Example: Attach a filesystem mount to the container (Type: volume)**
~~~
docker container run -it --mount type=volume,src=my-volume,dst=/my-data debian
~~~

**Example: Attach a filesystem mount to the container (Read only volume)**
~~~
docker container run -it --mount type=bind,src=/opt/volume-path,dst=/my-data,ro debian
~~~

**Example: Sharing a volume between multiple containers (volume type: data only)**
~~~
# 1. Directory where PostgreSQL stores the data (Container) (Volume sharing)
/var/lib/postgresql/data
# 2. Directory that stores the data (Host) (Volume sharing)
mkdir /opt/my-data
# 3. Container that stores the data (Volume sharing)
docker container create \
  --mount type=bind,src=/opt/my-data,dst=/var/lib/postgresql/data \
  --name db-data \
  debian
# 4. Container that runs the database 1 (Volume sharing)
docker container run \
  -d \
  -p 5401:5432 \
  -e POSTGRES_USER=docker \
  -e POSTGRES_PASSWORD=docker \
  -e POSTGRES_DB=docker \
  --volumes-from db-data \
  --name data-only-1 \
  postgres
# 5. Container that runs the database 2 (Volume sharing)
docker container run \
  -d \
  -p 5402:5432 \
  -e POSTGRES_USER=docker \
  -e POSTGRES_PASSWORD=docker \
  -e POSTGRES_DB=docker \
  --volumes-from db-data \
  --name data-only-2 \
  postgres
~~~

**Example: Sharing a volume between multiple containers (volume type: volume)**
~~~
# 1. Volume that stores the data (Volume sharing)
docker volume create my-data
# 2. Container that runs the database 1 (Volume sharing)
docker container run \
  -d \
  -p 5401:5432 \
  -e POSTGRES_USER=docker \
  -e POSTGRES_PASSWORD=docker \
  -e POSTGRES_DB=docker \
  --mount type=volume,src=my-data,dst=/var/lib/postgresql/data \
  --name volume-data-1 \
  postgres
# 3. Container that runs the database 2 (Volume sharing)
docker container run \
  -d \
  -p 5402:5432 \
  -e POSTGRES_USER=docker \
  -e POSTGRES_PASSWORD=docker \
  -e POSTGRES_DB=docker \
  --mount type=volume,src=my-data,dst=/var/lib/postgresql/data \
  --name volume-data-2 \
  postgres
~~~

**Example: Create a backup using a container**
~~~
docker container run \
  -it \ # Run container in foreground
  --mount type=volume,src=db-data,dst=/data \ # Data source
  --mount type=bind,src=/opt/backup,dst=/backup \ # Backup destination
  debian \ # Image name
  tar -cvf /backup/bkp-database.tar /data # Command to make backup
~~~
**Example: Healthcheck**
~~~
# 1. Run a container with healthcheck
docker container run \
  -d \
  -p 8080:80 \
  --name=healthcheck-test \
  --health-cmd='stat /etc/nginx/nginx.conf || exit 1' \
  --health-interval=20s \
  --health-retries=2 \
  --health-timeout=3s \
  nginx
# 2. Verify the container (Starting up to 20 segunds) and (Healthy after 20 seconds)
sleep 20s && docker inspect --format='{{.State.Health.Status}}' healthcheck-test
# 3. Remover nginx config
docker container exec healthcheck-test rm /etc/nginx/nginx.conf
# 2. Verify the container (Unhealthy in up to 40 seconds)
sleep 40s && docker inspect --format='{{.State.Health.Status}}' healthcheck-test
# 4. Add nginx config
docker container exec healthcheck-test touch /etc/nginx/nginx.conf
# 5. Verify the container (Healthy in up to 20 seconds)
sleep 20s && docker inspect --format='{{.State.Health.Status}}' healthcheck-test
~~~

**Example: Registry container**
~~~
# 1. Create and run a container with registry
docker container run -d -p 5000:5000 --restart always --name registry-1 registry:2
# 2. Create and run a container with hello-world
docker container run -it hello-world
# 3. Create a tag image
docker image tag hello-world localhost:5000/hello-world:1.0
# 4. Upload an image to a registry
docker image push localhost:5000/hello-world:1.0
# 5. Remove image
docker image rm -f localhost:5000/hello-world:1.0
# 6. Download an image from a registry
docker image pull localhost:5000/hello-world:1.0
# 7. Create and run a container from registry
docker container run -it --name my-hello-world localhost:5000/hello-world:1.0
# 8. List images from registry
curl localhost:5000/v2/_catalog
# 9. Paginated list images from registry
curl localhost:5000/v2/_catalog?n=1
# 10. List tags of a image from registry
curl localhost:5000/v2/hello-world/tags/list
# 11. Access registry container
docker container exec -it registry-1 sh
# 12. List registry repositories
ls /var/lib/registry/docker/registry/v2/repositories/
~~~

### create

**Create a new container (With source and destination volume)**
~~~
docker container create -v /opt/my-volume:/my-destination --name my-data centos
~~~

**Create a new container (With only destination volume)**
~~~
docker container create -v /my-destination --name my-data centos
~~~

### update

**Update configuration of one or more containers (Number of CPUs)**
~~~
docker container update --cpus 0.2 8968617c0c9a
~~~

**Update configuration of one or more containers (Memory limit)**
~~~
docker container update --memory 64M 8968617c0c9a
~~~

### commit

**Create a new image from a container's changes**
~~~
docker container commit -m "Ubuntu with Vim and Curl" feff7eabe0cc
~~~

### ls

**Show only running containers**
~~~
docker container ls
~~~

**Show all containers**
~~~
docker container ls -a
~~~

**Show all containers and only display container IDs**
~~~
docker container ls -aq
~~~

**Show running containers and only display container IDs**
~~~
docker container ls -q
~~~

**Filter conteiner list**
~~~
docker container ls -a | grep leonardogm85
~~~

### exec

**Execute a command in a running container**
~~~
docker container exec -it 8968617c0c9a bash
~~~









### attach

**Attach local standard input, output, and error streams to a running container**
~~~
docker container attach 8968617c0c9a
~~~

### stop

**Stop one or more running containers**
~~~
docker container stop 8968617c0c9a
~~~

### start

**Start one or more stopped containers**
~~~
docker container start 8968617c0c9a
~~~

### restart

**Restart one or more containers**
~~~
docker container restart 8968617c0c9a
~~~

### pause

**Pause all processes within one or more containers**
~~~
docker container pause 8968617c0c9a
~~~

### unpause

**Unpause all processes within one or more containers**
~~~
docker container unpause 8968617c0c9a
~~~

### inspect

**Display detailed information on one or more containers**
~~~
docker container inspect 8968617c0c9a
~~~

**Format output using a custom template**
~~~
docker container inspect --format='{{json .State.Health.Status}}' 8968617c0c9a
~~~

### logs

**Fetch the logs of a container**
~~~
docker container logs 8968617c0c9a
~~~

**Follow log output**
~~~
docker container logs -f 8968617c0c9a
~~~

### stats

**Display a live stream of container(s) resource usage statistics**
~~~
docker container stats 8968617c0c9a
~~~

### top

**Display the running processes of a container**
~~~
docker container top 8968617c0c9a
~~~

### rm

**Remove one or more containers**
~~~
docker container rm 8968617c0c9a
~~~

**Force the removal of a running container (uses SIGKILL)**
~~~
docker container rm -f 8968617c0c9a
~~~

**Remove all containers**
~~~
docker container rm -f $(docker container ls -aq)
~~~

**Remove all running containers**
~~~
docker container rm -f $(docker container ls -q)
~~~

### prune

**Remove all stopped containers**
~~~
docker container prune
~~~

**Do not prompt for confirmation**
~~~
docker container prune -f
~~~