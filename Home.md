### Install Windows Subsystem Linux

**Step 1: Enables the optional WSL and Virtual Machine Platform components; Downloads and installs the latest Linux kernel; Sets WSL 2 as the default; And downloads and installs the Ubuntu Linux distribution (reboot may be required).**
~~~
wsl --install
~~~

**Step 2: Once the process of installing your Linux distribution with WSL is complete, open the distribution (Ubuntu by default) using the Start menu. You will be asked to create a User Name and Password for your Linux distribution.**

**Step 3: It is recommended that you regularly update and upgrade your packages using the preferred package manager for the distribution.**
~~~
sudo apt update && sudo apt upgrade
~~~

### Install Docker Engine

**Install using the apt repository: Before you install Docker Engine for the first time on a new host machine, you need to set up the Docker repository. Afterward, you can install and update Docker from the repository.**

**Step 1: Add official GPG key.**
~~~
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
~~~

**Step 2: Add the repository to apt sources.**
~~~
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
~~~

**Step 3: Install the packages.**
~~~
sudo apt-get install \
  docker-ce \
  docker-ce-cli \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin
~~~

### Shortcuts

**Quit and stop a container running in the background.**
~~~
Ctrl + d
~~~

**Quit and stop a container running in the foreground.**
~~~
Ctrl + c
~~~

**Quit a container without stopping it.**
~~~
Ctrl + pq
~~~