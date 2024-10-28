### deploy

**Deploy a new stack or update an existing stack**
~~~
docker stack deploy -c docker-compose.yml my-stack
~~~

### ls

**List stacks**
~~~
docker stack ls
~~~

### ps

**List the tasks in the stack**
~~~
docker stack ps my-stack
~~~

**Only display task IDs**
~~~
docker stack ps -q my-stack
~~~

### rm

**Remove one or more stacks**
~~~
docker stack rm my-stack
~~~

### services

**List the services in the stack**
~~~
docker stack services my-stack
~~~

**Only display IDs**
~~~
docker stack services -q my-stack
~~~