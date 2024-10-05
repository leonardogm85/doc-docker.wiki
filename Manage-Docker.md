### Display system-wide information
~~~
docker system info
~~~

### Show docker disk usage
~~~
docker system df
~~~

### Remove unused data

**Prompt for confirmation**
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

### Get real time events from the server
~~~
docker system events
~~~