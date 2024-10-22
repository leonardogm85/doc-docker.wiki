### Example: Container with Stress App
~~~
# 1. Create Dockerfile
# Create a new build stage from a base image.
FROM debian
# Add metadata to an image.
LABEL app="My App"
# Set environment variables.
ENV DOTNET_ENVIRONMENT=Development
# Execute build commands.
RUN apt-get update && apt-get install -y stress && apt-get clean
# Specify default commands.
CMD stress --cpu 1 --vm 1 --vm-bytes 64M

# 2. Create image
docker image build -t my-debian:1.0.0 .

# 3. Create and run container
docker container run -d --name my-debian-1 --cpus 0.5 -m 128M my-debian:1.0.0

# 4. Show logs
docker container logs -f my-debian-1

# 5. Show stats
docker container stats my-debian-1
~~~

### Example: Container with Web Server Apache (Exec Form)

### Example: Container with Web Server Apache (Shell Form)

### Example: Container with Web Server Apache (Copy index page)

### Example: Container with Web Server Apache (Add index page)

### Example: Container with Go App (One-Stage)

### Example: Container with Go App (Multi-Stage)

### Example: Container with Healthcheck (Web Server Apache)

### Example: Container with Healthcheck (Web Server Nginx)









