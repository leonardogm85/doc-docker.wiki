### create

**Summary**
~~~
docker service create \ # Create a new service
  --name my-service \ # Service name
  --replicas 3 \ # Number of tasks
  -p 8080:80 \ # Publish a port as a node port
  --mount type=volume,src=my-volume,dst=/usr/share/nginx/html \ # Attach a filesystem mount to the service
  --hostname my-hostname \ # Container hostname
  --limit-cpu 0.2 \ # Limit CPUs
  --limit-memory 64M \ # Limit Memory
  -e DOTNET_ENVIRONMENT=Development \ # Set environment variables
  --dns 8.8.8.8 \ # Set custom DNS servers
  nginx # Image name
~~~

**Example: Create a new service with 3 replicas**
~~~
docker service create --name my-service --replicas 3 -p 8080:80 nginx
~~~

### update

**Update a service (Add a network)**
~~~
docker service update --network-add my-network my-service
~~~

**Update a service (Remove a network)**
~~~
docker service update --network-rm my-network my-service
~~~

**Update a service (Add a secret)**
~~~
docker service update --secret-add my-secret my-service
~~~

**Update a service (Remove a secret)**
~~~
docker service update --secret-rm my-secret my-service
~~~

### scale

**Scale one or multiple replicated services**
~~~
docker service scale my-service=10
~~~

### ls

**List services**
~~~
docker service ls
~~~

**Only display IDs**
~~~
docker service ls -q
~~~

### ps

**List the tasks of one or more services**
~~~
docker service ps my-service
~~~

**Only display task IDs**
~~~
docker service ps -q my-service
~~~

### logs

**Fetch the logs of a service or task**
~~~
docker service logs my-service
~~~

**Follow log output**
~~~
docker service logs -f my-service
~~~

### inspect

**Display detailed information on one or more services**
~~~
docker service inspect my-service
~~~

**Print the information in a human friendly format**
~~~
docker service inspect my-service --pretty
~~~

### rm

**Remove one or more services**
~~~
docker service rm my-service
~~~

**Remove all services**
~~~
docker service rm $(docker service ls -q)
~~~