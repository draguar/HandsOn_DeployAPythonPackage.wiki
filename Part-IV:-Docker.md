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
We will create a customized docker image for your python package execution. This is done by writing the list of instructions for building said image, in the form of a [Dockerfile](https://docs.docker.com/engine/reference/builder/). The simplest Dockerfile you can create is one initializing your image with an existing one such as the ubuntu one we just used.... and that's it:
```bash
echo "FROM ubuntu" > Dockerfile
# Now build the image
docker build -t your-image-name .
```
Just as before, `docker run -it your-image-name` should allow you to get a command line in a container initialized from your image, which corresponds exactly to the ubuntu image.

# Customize your image
It's time to refer to the [Dockerfile documentation](https://docs.docker.com/engine/reference/builder/) to customize your image. You will notably need to install python with ubuntu package manager `apt`, then your package using `pip` as you did at the end of last section. The installation of your package should ensure you also install all distributions it depends on, as you should have declared them in the `setup.py` you used to distribute it. If it is not the case, make sure to correct it. You have the possibility to put instructions in the Dockerfile that will copy your documentation and README for example, or define the directory the user will find itself in when calling `docker run -it your-image-name`.

# Test (and correct) your image
Once you think your Dockerfile is ready, build the image and interactively run a container to test it. Pay attention to potential error and warnings, which will help you notice potential mistakes in your Dockerfile. If everything works fine, try to start python and import your package from inside the container. You could ship this image to anyone, and they would be able to run your package just as easily, no complicated installation, just a `docker run -it`!

# Publish your image
