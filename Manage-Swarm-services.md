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

**Example: Create services with shared volume**
~~~
# 1. Create the volume /webserver/
docker volume create webserver
# 2. Create the directory /webserver/ in /opt/ (VM01)
mkdir -p /opt/webserver/_data/
# 3. Create the HTML file in directory /opt/ (VM01)
echo "My web server!" > /opt/webserver/_data/index.html
# 4. Remove data volume /webserver/ (VM01)
rm -r /var/lib/docker/volumes/webserver/_data/
# 5. Create a symbolic links from /opt/ to /volumes/ (VM01)
ln -s /opt/webserver/_data/ /var/lib/docker/volumes/webserver/
# 6. List file in volume /webserver/ (VM01)
ls -lha /var/lib/docker/volumes/webserver/_data
# 7. View the HTML file contents in volume /webserver/ (VM01)
cat /var/lib/docker/volumes/webserver/_data/index.html
# 8. Create the service /webserver/
docker service create \
  --name webserver \
  --replicas 3 \
  -p 8080:80 \
  --mount type=volume,src=webserver,dst=/usr/share/nginx/html \
  nginx
# 9. Test the service at least 3 times
curl localhost:8080
# 10. View the HTML file contents in volume /webserver/ (VM02 and VM03)
cat /var/lib/docker/volumes/webserver/_data/index.html
# 11. Remove the service /webserver/
docker service rm /webserver/
# 12. Install NfsServer (VM01)
apt-get install -y nfs-server
# 13. Open /etc/exports file in Vim (VM01)
vim /etc/exports
# 14. Add the command to the last line of the file (VM01)
/opt/webserver/ *(rw,sync,subtree_check)
# 15. Export directory /opt/webserver/ (VM01)
exportfs -ar
# 16. Install NfsCommon (VM02 and VM03)
apt-get install -y nfs-common
# 17. Show mount information for an NfsSserver (VM02 and VM03)
showmount -e 10.20.20.101
# 18. Mount the directory VM01:/opt/webserver (VM02 and VM03)
mount -t nfs 10.20.20.101:/opt/webserver /var/lib/docker/volumes/webserver
# 19. Recreate the service /webserver/
docker service create \
  --name webserver \
  --replicas 3 \
  -p 8080:80 \
  --mount type=volume,src=webserver,dst=/usr/share/nginx/html \
  nginx
# 20. Test the service at least 3 times
curl localhost:8080
# 21. View the HTML file contents in volume /webserver/ (VM02 and VM03)
cat /var/lib/docker/volumes/webserver/_data/index.html
~~~

**Example: Create services with shared network**
~~~
# 1. Create a network with driver overlay /my-nginx-network-1/
docker network create -d overlay my-nginx-network-1
# 2. Create the first service
docker service create --name my-nginx-1 -p 8081:80 --network my-nginx-network-1 nginx
# 3. Create the second service
docker service create --name my-nginx-2 -p 8082:80 --network my-nginx-network-1 nginx
# 4. Inspect the first service and check the networks
docker service inspect my-nginx-1 --pretty
# 5. Inspect the second service and check the networks
docker service inspect my-nginx-2 --pretty
# 6. Access the first service container (my-nginx-1)
docker container exec -it 7f6cbfe4a594 bash
# 7. Test the first service container (my-nginx-1)
curl my-nginx-1
# 8. Test the second service container (my-nginx-1)
curl my-nginx-2
# 9. Update the HTML file in directory /usr/share/nginx/html/ (my-nginx-1)
echo "The first service container!" > /usr/share/nginx/html/index.html
# 10. Test the first service container (my-nginx-1)
curl my-nginx-1
# 11. Test the second service container (my-nginx-1)
curl my-nginx-2
# 12. Create a network with driver overlay /my-nginx-network-2/
docker network create -d overlay my-nginx-network-2
# 13. Create the third
docker service create --name my-nginx-3 -p 8083:80 --network my-nginx-network-2 nginx
# 14. Test the first service container (my-nginx-1)
curl my-nginx-1
# 15. Test the second service container (my-nginx-1)
curl my-nginx-2
# 16. Test the third service container (my-nginx-1)
curl my-nginx-3
# 17. Add the /my-nginx-network-2/ network in /my-nginx-1/ service
docker service update --network-add my-nginx-network-2 my-nginx-1
# 18. Inspect the first service and check the networks
docker service inspect my-nginx-1 --pretty
# 19. Inspect the second service and check the networks
docker service inspect my-nginx-2 --pretty
# 20. Inspect the third service and check the networks
docker service inspect my-nginx-3 --pretty
# 21. Access the first service container (my-nginx-1)
docker container exec -it 1d9d7cbe80e3 bash
# 22. Test the first service container (my-nginx-1)
curl my-nginx-1
# 23. Test the second service container (my-nginx-1)
curl my-nginx-2
# 24. Test the third service container (my-nginx-1)
curl my-nginx-3
~~~

**Example: Create a service with secret v1**
~~~
# 1. Create a secret from a STDIN as content /my-secret/
echo -n "My secret" \
  | \
  docker secret create my-secret -
# 2. Inspect the secret /my-secret/
docker secret inspect my-secret
# 3. Create a service /my-nginx/
docker service create --name my-nginx -p 8080:80 --secret my-secret nginx
# 4. Inspect the service /my-nginx/
docker service inspect my-nginx
# 5. Access the service container (my-nginx)
docker container exec -it a1ac084f2ebd bash
# 6. List secrets in service container (my-nginx)
ls -lha /run/secrets
# 7. View the secret /my-secret/ in service container (my-nginx)
cat /run/secrets/my-secret
# 8. Create a secret from a file as content /my-file-secret/
echo -n "My secret" > my-file.txt \
  & \
  docker secret create my-file-secret my-file.txt
# 9. Inspect the secret /my-file-secret/
docker secret inspect my-file-secret
# 10. Update the service /my-nginx/
docker service update --secret-add my-file-secret my-nginx
# 11. Inspect the service /my-nginx/
docker service inspect my-nginx
# 12. Access the service container (my-nginx)
docker container exec -it 19d75da79ff7 bash
# 13. List secrets in service container (my-nginx)
ls -lha /run/secrets
# 14. View the secret /my-file-secret/ in service container (my-nginx)
cat /run/secrets/my-file-secret
# 15. View the secret /my-secret/ in service container (my-nginx)
cat /run/secrets/my-secret
~~~

**Example: Create a service with secret v2**
~~~
# 1. Create a secret from a STDIN as content /my-secret/
echo -n "My secret" \
  | \
  docker secret create my-secret -
# 2. Inspect the secret /my-secret/
docker secret inspect my-secret
# 3. Create a service /my-nginx/ (with /my-secret/ permissions)
docker service create \
  --name my-nginx \
  -p 8080:80 \
  --secret src=my-secret,target=my-target,uid=200,gid=200,mode=0400 \
  nginx
# 4. Inspect the service /my-nginx/
docker service inspect my-nginx
# 5. Access the service container (my-nginx)
docker container exec -it a697e71a84fc bash
# 6. List secrets in service container (/my-target/ permissions) (my-nginx)
ls -lha /run/secrets
# 7. View the secret /my-target/ in service container (my-nginx)
cat /run/secrets/my-target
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

### inspect

**Display detailed information on one or more services**
~~~
docker service inspect my-service
~~~

**Print the information in a human friendly format**
~~~
docker service inspect my-service --pretty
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

### rm

**Remove one or more services**
~~~
docker service rm my-service
~~~

**Remove all services**
~~~
docker service rm $(docker service ls -q)
~~~