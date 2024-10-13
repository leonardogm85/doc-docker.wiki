### create

**Create a volume**
~~~
docker volume create my-volume
~~~

### inspect

**Display detailed information on one or more volumes**
~~~
docker volume inspect my-volume
~~~

### ls

**List volumes**
~~~
docker volume ls
~~~

**Only display volume names**
~~~
docker volume ls -q
~~~

### rm

**Remove one or more volumes**
~~~
docker volume rm my-volume
~~~

**Force the removal of one or more volumes**
~~~
docker volume rm -f my-volume
~~~

**Remove all volumes**
~~~
docker volume rm -f $(docker volume ls q)
~~~

### prune

**Remove unused local volumes**
~~~
docker volume prune
~~~

**Remove all unused volumes, not just anonymous ones**
~~~
docker volume prune -a
~~~

**Do not prompt for confirmation**
~~~
docker volume prune -f
~~~

**Remove all unused volumes, not just anonymous ones, and Do not prompt for confirmation**
~~~
dokcer volume prune -af
~~~