### init

**Initialize a swarm**
~~~
docker swarm init
~~~

**Initialize a swarm with advertised address (format: "<ip|interface>[:port]")**
~~~
docker swarm init --advertise-addr 10.20.20.101
~~~

### join-token

**Manage join tokens (Worker)**
~~~
docker swarm join-token worker
~~~

**Manage join tokens (Manager)**
~~~
docker swarm join-token manager
~~~

**Rotate join token (Worker)**
~~~
docker swarm join-token --rotate worker
~~~

**Rotate join token (Manager)**
~~~
docker swarm join-token --rotate manager
~~~

### join

**Join a swarm as a node and/or manager**
~~~
docker swarm join --token \
  SWMTKN-1-48t27uotkrdkk0pt3h63y5te9spvkz4euk1ibpms5ehc1y4qob-4hsyyfp3cipaosqr6375lnmeg \
  10.20.20.101:2377
~~~

### leave

**Leave the swarm**
~~~
docker swarm leave
~~~

**Force this node to leave the swarm, ignoring warnings**
~~~
docker swarm leave -f
~~~