### info

**Display system-wide information**
~~~
docker system info
~~~

### df

**Show docker disk usage**
~~~
docker system df
~~~

### events

**Get real time events from the server**
~~~
docker system events
~~~

### prune

**Remove unused data**
~~~
docker system prune
~~~

**Do not prompt for confirmation**
~~~
docker system prune -f
~~~

**Remove all unused images not just dangling ones**
~~~
docker system prune -a
~~~

**Remove all unused images not just dangling ones, and Do not prompt for confirmation**
~~~
docker system prune -af
~~~