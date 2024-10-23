### Example: Stress Application
~~~
# 1. Create a Dockerfile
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

# 2. Create a image
docker image build -t my-debian:1.0.0 .

# 3. Create and run a container
docker container run -d --name my-debian-1 --cpus 0.5 -m 128M my-debian:1.0.0

# 4. Show logs
docker container logs -f my-debian-1

# 5. Show stats
docker container stats my-debian-1
~~~

### Example: Apache Web Server (Exec Form)
~~~
# 1. Create a Deckerfile
# Create a new build stage from a base image.
FROM debian
# Execute build commands.
RUN apt-get update && apt-get install -y apache2 && apt-get clean
# Set environment variables.
ENV APACHE_LOCK_DIR="/var/lock"
ENV APACHE_PID_FILE="/var/run/apache2.pid"
ENV APACHE_RUN_USER="www-data"
ENV APACHE_RUN_GROUP="www-data"
ENV APACHE_LOG_DIR="/var/log/apache2"
# Add metadata to an image.
LABEL description="Webserver"
LABEL version="1.0.0"
# Create volume mounts.
VOLUME /var/www/html/
# Describe which ports your application is listening on.
EXPOSE 80
# Exec Form
# Specify default executable.
ENTRYPOINT ["/usr/sbin/apachectl"]
# Specify default commands.
CMD ["-D", "FOREGROUND"]

# 2. Create a image
docker image build -t my-apache:1.0.0 .

# 3. Create and run a container
docker container run -d --name my-apache-1 -p 8001:80 my-apache:1.0.0

# 4. Test container
curl localhost:8001
~~~

### Example: Apache Web Server (Shell Form)
~~~
# 1. Create a Deckerfile
# Create a new build stage from a base image.
FROM debian
# Execute build commands.
RUN apt-get update && apt-get install -y apache2 && apt-get clean
# Set environment variables.
ENV APACHE_LOCK_DIR="/var/lock"
ENV APACHE_PID_FILE="/var/run/apache2.pid"
ENV APACHE_RUN_USER="www-data"
ENV APACHE_RUN_GROUP="www-data"
ENV APACHE_LOG_DIR="/var/log/apache2"
# Add metadata to an image.
LABEL description="Webserver"
LABEL version="1.0.0"
# Create volume mounts.
VOLUME /var/www/html/
# Describe which ports your application is listening on.
EXPOSE 80
# Shell Form
# Specify default commands.
CMD /usr/sbin/apachectl -D FOREGROUND

# 2. Create a image
docker image build -t my-apache:2.0.0 .

# 3. Create and run a container
docker container run -d --name my-apache-2 -p 8002:80 my-apache:2.0.0

# 4. Test container
curl localhost:8002
~~~

### Example: Apache Web Server (Copy index page)
~~~
# 1. Create a Dockerfile
# Create a new build stage from a base image.
FROM debian
# Execute build commands.
RUN apt-get update && apt-get install -y apache2 && apt-get clean
# Set environment variables.
ENV APACHE_LOCK_DIR="/var/lock"
ENV APACHE_PID_FILE="/var/run/apache2.pid"
ENV APACHE_RUN_USER="www-data"
ENV APACHE_RUN_GROUP="www-data"
ENV APACHE_LOG_DIR="/var/log/apache2"
# Copy files and directories.
COPY index.html /var/www/html/
# Add metadata to an image.
LABEL description="Webserver"
LABEL version="1.0.0"
# Create volume mounts.
VOLUME /var/www/html/
# Describe which ports your application is listening on.
EXPOSE 80
# Specify default executable.
ENTRYPOINT ["/usr/sbin/apachectl"]
# Specify default commands.
CMD ["-D", "FOREGROUND"]

# 2. Create a Html file
echo "My Html file v1" > index.html

# 3. Create a image
docker image build -t my-apache:3.0.0 .

# 4. Create and run a container
docker container run -d --name my-apache-3 -p 8003:80 my-apache:3.0.0

# 5. Test container
curl localhost:8003
~~~

### Example: Apache Web Server (Add index page)
~~~
# 1. Create a Dockerfile
# Create a new build stage from a base image.
FROM debian
# Execute build commands.
RUN apt-get update && apt-get install -y apache2 && apt-get clean
RUN chown www-data:www-data /var/lock/ \
  && chown www-data:www-data /var/run/ \
  && chown www-data:www-data /var/log/
# Set environment variables.
ENV APACHE_LOCK_DIR="/var/lock"
ENV APACHE_PID_FILE="/var/run/apache2.pid"
ENV APACHE_RUN_USER="www-data"
ENV APACHE_RUN_GROUP="www-data"
ENV APACHE_LOG_DIR="/var/log/apache2"
# Add local or remote files and directories.
ADD index.html /var/www/html/
# Add metadata to an image.
LABEL description="Webserver"
LABEL version="1.0.0"
# Set user and group ID.
USER root
# Change working directory.
WORKDIR /var/www/html/
# Create volume mounts.
VOLUME /var/www/html/
# Describe which ports your application is listening on.
EXPOSE 80
# Specify default executable.
ENTRYPOINT ["/usr/sbin/apachectl"]
# Specify default commands.
CMD ["-D", "FOREGROUND"]

# 2. Create a Html file
echo "My Html file v2" > index.html

# 3. Create a image
docker image build -t my-apache:4.0.0 .

# 4. Create and run a container
docker container run -d --name my-apache-4 -p 8004:80 my-apache:4.0.0

# 5. Test container
curl localhost:8004
~~~

### Example: Go Application (Without Multi-Stage)
~~~
# 1. Create a Dockerfile
# Create a new build stage from a base image.
FROM golang
# Change working directory.
WORKDIR /app
# Add local or remote files and directories.
ADD . /app
# Execute build commands.
RUN go mod init mymod && go build -o mygo
# Specify default executable.
ENTRYPOINT ./mygo

# 2. Create a Go application
package main
import "fmt"
func main() {
  fmt.Println("My Go application v1")
}

# 3. Create a image
docker image build -t my-go:1.0.0 .

# 4. Create and run a container
docker container run -it --name my-go-1 my-go:1.0.0
~~~

### Example: Go App (With Multi-Stage)
~~~
# 1. Create a Dockerfile
# Multi-Stage
# Stage 1
FROM golang AS building
WORKDIR /app
ADD . /app
RUN go mod init mymod && go build -o mygo
# Stage 2
FROM alpine
WORKDIR /my-app
COPY --from=building /app/mygo /my-app
ENTRYPOINT ./mygo

# 2. Create a Go application
package main
import "fmt"
func main() {
  fmt.Println("My Go application v2")
}

# 3. Create a image
docker image build -t my-go:2.0.0 .

# 4. Create and run a container
docker container run -it --name my-go-2 my-go:2.0.0
~~~

### Example: Healthcheck (Apache Web Server)
~~~
# 1. Create a Dockerfile
# Healthcheck
# Create a new build stage from a base image.
FROM debian
# Execute build commands.
RUN apt-get update \
  && apt-get install -y apache2 curl \
  && apt-get clean
RUN chown www-data:www-data /var/lock/ \
  && chown www-data:www-data /var/run/ \
  && chown www-data:www-data /var/log/
# Set environment variables.
ENV APACHE_LOCK_DIR="/var/lock"
ENV APACHE_PID_FILE="/var/run/apache2.pid"
ENV APACHE_RUN_USER="www-data"
ENV APACHE_RUN_GROUP="www-data"
ENV APACHE_LOG_DIR="/var/log/apache2"
# Add local or remote files and directories.
ADD index.html /var/www/html/
# Check a container's health on startup.
HEALTHCHECK --interval=1m --timeout=3s --retries=3 --start-period=2m CMD \
  curl \
    -f \
    --connect-timeout 5 \
    --max-time 10 \
    http://localhost/ || exit 1
# Add metadata to an image.
LABEL description="Webserver"
LABEL version="1.0.0"
# Set user and group ID.
USER root
# Change working directory.
WORKDIR /var/www/html/
# Create volume mounts.
VOLUME /var/www/html/
# Describe which ports your application is listening on.
EXPOSE 80
# Specify default executable.
ENTRYPOINT ["/usr/sbin/apachectl"]
# Specify default commands.
CMD ["-D", "FOREGROUND"]

# 2. Create a Html file
echo "My Html file v3" > index.html

# 3. Create a image
docker image build -t my-apache:5.0.0 .

# 4. Create and run a container
docker container run -d --name my-apache-5 -p 8005:80 my-apache:5.0.0

# 5. Test container
curl localhost:8005

# 6. Show health status
docker inspect --format='{{.State.Health.Status}}' test-healthcheck
~~~

### Example: Healthcheck (Nginx Web Server)
~~~
# 1. Create a Dockerfile
FROM nginx
COPY index.html /usr/share/nginx/html
HEALTHCHECK --interval=20s --timeout=3s --retries=2 --start-period=10s CMD \
  stat /etc/nginx/nginx.conf || exit 1

# 2. Create a Html file
echo "My Html file v4" > index.html

# 3. Create a image
docker image build -t my-nginx:1.0.0 .

# 4. Create a container
docker container run -d -p 8080:80 --name test-healthcheck  my-nginx:1.0.0

# 5. Verify the container (Starting up to 20 segunds) and (Healthy after 20 seconds)
sleep 20s && docker inspect --format='{{.State.Health.Status}}' test-healthcheck

# 6. Remover nginx config
docker container exec test-healthcheck rm /etc/nginx/nginx.conf

# 7. Verify the container (Unhealthy in up to 40 seconds)
sleep 40s && docker inspect --format='{{.State.Health.Status}}' test-healthcheck

# 8. Add nginx config
docker container exec test-healthcheck touch /etc/nginx/nginx.conf

# 9. Verify the container (Healthy in up to 20 seconds)
sleep 20s && docker inspect --format='{{.State.Health.Status}}' test-healthcheck
~~~

### Example: Set build-time variables
~~~
# 1. Create a Dockerfile
FROM ubuntu
ARG MY_ARG="Default arg"
RUN echo "Arg content: $MY_ARG" > arg-content
CMD cat arg-content

# 2. Create a image
docker image build -t my-arg:1.0.0 --build-arg MY_ARG="New arg" .

# 3. Create and run a container
docker container run -it --name my-arg-1 my-arg:1.0.0
~~~

### Example: Alpine
~~~
# 1. Create a Dockerfile
FROM alpine
ENTRYPOINT [ "echo" ]
CMD [ "--help" ]

# 2. Create a image
docker image build -t my-alpine:1.0.0 .

# 3. Create and run a container
docker container run -it --name my-alpine-1 my-alpine:1.0.0
~~~

### Example: Asp .Net Core Web Application
~~~
# 1. Create a Asp .Net Core Web Application
dotnet new webapp -f net8.0 -o ExampleApplication

# 2. Create a Dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS publish
ARG BUILD_CONFIGURATION=Release
WORKDIR /src/
COPY ./ ./
RUN dotnet restore "./ExampleApplication.csproj"
RUN dotnet build "./ExampleApplication.csproj" \
  -c $BUILD_CONFIGURATION \
  -o /app/build
RUN dotnet publish "./ExampleApplication.csproj" \
  -c $BUILD_CONFIGURATION \
  -o /app/publish \
  /p:UseAppHost=false
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
ENV ASPNETCORE_ENVIRONMENT=Development
ENV ASPNETCORE_HTTP_PORTS=8080
WORKDIR /app/
COPY --from=publish /app/publish ./
USER app
EXPOSE 8080
ENTRYPOINT ["dotnet", "./ExampleApplication.dll"]

# 3. Create a image
docker image build -t example-application:1.0.0 .

# 4. Create a container
docker container run \
  -d \
  -p 5000:8080 \
  --name example-application-1 \
  example-application:1.0.0

# 5. Show log
docker container logs -f example-application-1

# 6. Test application
curl localhost:5000
~~~

### Example: .Net Core Console Application
~~~
# 1. Create a .Net Core Console Application
dotnet new console -f net8.0 -o ExampleService

# 2. Create a Dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS publish
ARG BUILD_CONFIGURATION=Release
WORKDIR /src/
COPY ./ ./
RUN dotnet restore "./ExampleService.csproj"
RUN dotnet build "./ExampleService.csproj" \
  -c $BUILD_CONFIGURATION \
  -o /app/build
RUN dotnet publish "./ExampleService.csproj" \
  -c $BUILD_CONFIGURATION \
  -o /app/publish \
  /p:UseAppHost=false
FROM mcr.microsoft.com/dotnet/runtime:8.0 AS base
ENV DOTNET_ENVIRONMENT=Development
WORKDIR /app/
COPY --from=publish /app/publish ./
USER app
ENTRYPOINT ["dotnet", "./ExampleService.dll"]

# 3. Create a image
docker image build -t example-service:1.0.0 .

# 4. Create a container
docker container run \
  -d \
  --name example-service-1 \
  example-service:1.0.0

# 5. Show log
docker container logs -f example-service-1
~~~

### Example: Angular Application
~~~
# 1. Create a Angular Application
ng new web-application --style=scss --ssr=false

# 2. Create a Dockerfile
FROM node:latest as build
WORKDIR /app/
COPY ./ ./
RUN npm install && npm run build
FROM nginx:latest
COPY --from=build /app/dist/web-application/browser/ /usr/share/nginx/html/

# 3. Create a image
docker image build -t web-application:1.0.0 .

# 4. Create a container
docker container run \
  -d \
  -p 4000:80 \
  --name web-application-1 \
  web-application:1.0.0

# 5. Show log
docker container logs -f web-application-1

# 6. Test application
curl localhost:4000
~~~

### Example: Asp .Net Core Web Application (Solution with multiple Class Libraries)
~~~
# 1. Create a Dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS publish
ARG BUILD_CONFIGURATION=Release
WORKDIR /src/
COPY ../ ./
RUN dotnet restore "./CoursePlatform.Api/CoursePlatform.Api.csproj"
RUN dotnet build "./CoursePlatform.Api/CoursePlatform.Api.csproj" \
  -c $BUILD_CONFIGURATION \
  -o /app/build
RUN dotnet publish "./CoursePlatform.Api/CoursePlatform.Api.csproj" \
  -c $BUILD_CONFIGURATION \
  -o /app/publish \
  /p:UseAppHost=false
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app/
COPY --from=publish /app/publish ./
USER app
EXPOSE 8080
ENTRYPOINT ["dotnet", "./CoursePlatform.Api.dll"]

# 2. Create a image
docker image build \
  -t course-platform:1.0.0 \
  -f src/CoursePlatform.Api/Dockerfile \
  .

# 3. Create a container
docker container run \
  -d \
  -p 8080:8080 \
  -e ASPNETCORE_ENVIRONMENT=Development \
  -e ASPNETCORE_HTTP_PORTS=8080 \
  --name course-platform \
  course-platform:1.0.0

# 4. Show log
docker container logs -f course-platform

# 5. Test application
curl localhost:8080
~~~