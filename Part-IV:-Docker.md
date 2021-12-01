# Docker
First make sure docker is installed by running `docker --version`. If it's not the case, install it`. On Ubuntu you can use:
```bash
sudo apt-get install docker.io
```
You should now be able to run `docker run -t hello-world`. Pay attention to the log it displays, notably the explanation on the steps docker followed for you to see the hello world message.

# Get inside a container
You can run a terminal from within Ubuntu's container with following command: `docker run -it ubuntu`. You'll see that as before, docker downloaded the image you asked, and started a container, but now you are no more in your usual command line. The `-i` option indeed asks docker to run the container in interactive mode, meaning you now are *inside* the container. You can check `pwd` and `whoami` to see that you indeed are not in your usual environment. And if you try to run `python` or `python3`, you'll see this new one severly lacks useful tools. You can however install what you need, for isntance with:
```bash
apt update
apt-get install python3
```
Now `python3`should open an interactive python session. But if you quit it and exit the container (`ctrl`+`D` twice), which destroys it, and create a new container **from the same image** (same command as before), you'll notice python is once more absent. Your new container is back to the **initial state** described by the Ubuntu image, itself unaffected by what you are doing inside the container.

# Create your own image