### build

**Summary**
~~~
docker image build \
  -t my-image:1.0.0 \ # Name and optionally a tag (format: "name:tag")
  -f path-name/Dockerfile \ # Name of the Dockerfile (default: "PATH/Dockerfile")
  --no-cache \ # Do not use cache when building the image
  --build-arg ARG_KEY=ArgValue \ # Set build-time variables
  . # Root path
~~~

**Build an image from a Dockerfile**
~~~
docker image build -t my-image:1.0.0 .
~~~

**Do not use cache when building the image**
~~~
docker image build -t my-image:2.0.0 --no-cache .
~~~

**Set build-time variables**
~~~
docker image build -t my-image:3.0.0 --build-arg ARG_KEY=ArgValue .
~~~

**Set name of the Dockerfile (default: "PATH/Dockerfile")**
~~~
docker image build -t my-image:4.0.0 -f path-name/Dockerfile .
~~~

### tag

**Create a tag TARGET_IMAGE that refers to SOURCE_IMAGE**

**Using image ID**
~~~
docker image tag 002de8c7a181 leonardogm85/my-image:1.0.0
~~~

**Using image name**
~~~
docker image tag leonardogm85/my-image:1.0.0 localhost:5000/my-image:1.0.0
~~~

### inspect

**Display detailed information on one or more images**
~~~
docker image inspect leonardogm85/my-image:1.0.0
~~~

### history

**Show the history of an image**
~~~
docker image history leonardogm85/my-image:1.0.0
~~~

### ls

**List images**
~~~
docker image ls
~~~

**Only show image IDs**
~~~
docker image ls -q
~~~

**Filter image list**
~~~
docker image ls | grep leonardogm85
~~~

### pull

**Download an image from a registry**
~~~
docker image pull leonardogm85/my-image:1.0.0
~~~

### push

**Upload an image to a registry**
~~~
docker image push leonardogm85/my-image:1.0.0
~~~

### rm

**Remove one or more images**
~~~
docker image rm 002de8c7a181
~~~

**Force removal of the image**
~~~
docker image rm -f 002de8c7a181
~~~

**Remove all images**
~~~
docker image rm -f $(docker image ls -q)
~~~

### prune

**Remove unused images**
~~~
docker image prune
~~~

**Remove all unused images, not just dangling ones**
~~~
docker image prune -a
~~~

**Do not prompt for confirmation**
~~~
docker image prune -f
~~~

**Remove all unused images, not just dangling ones, and Do not prompt for confirmation**
~~~
dokcer image prune -af
~~~