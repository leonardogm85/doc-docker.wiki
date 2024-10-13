### create

**Create a network**
~~~
docker network create my-network
~~~

**Set driver to manage the Network (default "bridge")**

**Bridge: The default network driver. If you don't specify a driver, this is the type of network you are creating. Bridge networks are commonly used when your application runs in a container that needs to communicate with other containers on the same host.**
~~~
docker network create -d bridge my-network-bridge
~~~

**Overlay: Overlay networks connect multiple Docker daemons together and enable Swarm services and containers to communicate across nodes. This strategy removes the need to do OS-level routing.**
~~~
docker network create -d overlay my-network-overlay
~~~

### inspect

**Display detailed information on one or more networks**
~~~
docker network inspect my-network
~~~

### ls

**List networks**
~~~
docker network ls
~~~

**Only display network IDs**
~~~
docker network ls -q
~~~

### rm

**Remove one or more networks**
~~~
docker network rm my-network
~~~

**Do not error if the network does not exist**
~~~
docker network rm -f my-network
~~~

**Remove all networks**
~~~
docker network rm -f $(docker network ls -q)
~~~

### prune

**Remove all unused networks**
~~~
docker network prune
~~~

**Do not prompt for confirmation**
~~~
docker network prune -f
~~~