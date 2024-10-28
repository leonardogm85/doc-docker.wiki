### deploy

**Deploy a new stack or update an existing stack**
~~~
docker stack deploy -c docker-compose.yml my-nginx
~~~

### ls

**List stacks**
~~~
docker stack ls
~~~

### ps

**List the tasks in the stack**
~~~
docker stack ps my-nginx
~~~

**Only display task IDs**
~~~
docker stack ps -q my-nginx
~~~

### rm

**Remove one or more stacks**
~~~
docker stack rm my-nginx
~~~

### services

**List the services in the stack**
~~~
docker stack services my-nginx
~~~

**Only display IDs**
~~~
docker stack services -q my-nginx
~~~