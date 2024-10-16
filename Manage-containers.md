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









