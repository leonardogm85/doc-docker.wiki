### ls

**List nodes in the swarm**
~~~
docker node ls
~~~

**Show only display IDs**
~~~
docker node ls -q
~~~

### ps

**List tasks running on one or more nodes, defaults to current node**

**Show for current node**
~~~
docker node ps
~~~

**Show for current node, and Only display task IDs**
~~~
docker node ps -q
~~~

**Show for a specific node**
~~~
docker node ps host-name
~~~

**Show for a specific node, and Only display task IDs**
~~~
docker node ps -q host-name
~~~

### inspect

**Display detailed information on one or more nodes**
~~~
docker node inspect host-name
~~~

### promote

**Promote one or more nodes to manager in the swarm**
~~~
docker node promote host-name
~~~

### demote

**Demote one or more nodes from manager in the swarm**
~~~
docker node demote host-name
~~~

### update

**Update a node (Availability of the node) (Pause)**
~~~
docker node update --availability pause host-name
~~~

**Update a node (Availability of the node) (Active)**
~~~
docker node update --availability active host-name
~~~

**Update a node (Availability of the node) (Drain)**
~~~
docker node update --availability drain host-name
~~~

**Update a node (Add or update a node label) (key=value)**
~~~
docker node update --label-add culture=pt host-name
~~~

**Update a node (Remove a node label if exists)**
~~~
docker node update --label-rm culture host-name
~~~

### rm

**Remove one or more nodes from the swarm**
~~~
docker node rm host-name
~~~

**Force remove a node from the swarm**
~~~
docker node rm -f host-name
~~~