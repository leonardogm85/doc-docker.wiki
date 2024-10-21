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











