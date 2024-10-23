### create

**Create a secret from a STDIN**
~~~
echo -n "My secret" \
  | \
  docker secret create my-secret -
~~~

**Create a secret from a file**
~~~
echo -n "My secret" > my-file.txt \
  & \
  docker secret create my-file-secret my-file.txt
~~~

### inspect

**Display detailed information on one or more secrets**
~~~
docker secret inspect my-secret
~~~

### ls

**List secrets**
~~~
docker secret ls
~~~

**Only display secret IDs**
~~~
docker secret ls -q
~~~

### rm

**Remove one or more secrets**
~~~
docker secret rm my-secret
~~~

**Remove all secrets**
~~~
docker secret rm $(docker secret ls -q)
~~~