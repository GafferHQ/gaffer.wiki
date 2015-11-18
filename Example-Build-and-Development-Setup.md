### Assumptions

This is my example setup to build or develop code specifically for the Gaffer project on CentOS Linux 7. It doesn't cover modifying other dependent projects like Cortex. I will assume that you already have a GitHub account. It's pretty painless to sign up for GitHub.

* I will assume that your Linux username is **linux_username**, and your GitHub username is **github_username**.
* Create the following directories.
  * **/home/\_linux_username\_/dev** 
    * We will refer to this as **DEV_ROOT**.
  * **/home/\_linux_username\_/gaffer-dev** 
    * We will refer to this as **GAFFER_DEV_ROOT**.
  * **/home/\_linux_username\_/apps** 
    * We will refer to this as **APPS_ROOT**.
* We'll be unpacking and building tools like git in **DEV_ROOT**.
* We'll be unpacking and building code related to Gaffer in **GAFFER_DEV_ROOT**. 
* We'll be installing pre-built applications in **APPS_ROOT**.
* Create a text file in **GAFFER_DEV_ROOT** called **dev_setup.sh**.
  * Add the following to it.
```bash

# Setup 3Delight environment.
unset DELIGHT
source /home/${USER}/apps/3delight-12.0.19/.3delight_bash

# Setup Arnold environment.
PATH=":/home/${USER}/apps/arnold-4.2.11.0/bin:${PATH}"
PYTHONPATH=":/home/${USER}/apps/arnold-4.2.11.0/python:${PYTHONPATH}"
LD_LIBRARY_PATH=":/home/${USER}/apps/arnold-4.2.11.0/bin:${LD_LIBRARY_PATH}"
LDFLAGS=" -L/home/${USER}/apps/arnold-4.2.11.0/bin ${LDFLAGS}"

# Setup Git environment.
PATH=":/home/${USER}/dev/local/git-2.5.0/libexec/git-core:/home/${USER}/dev/local/git-2.5.0/bin:${PATH}"
LD_LIBRARY_PATH=":/home/${USER}/dev/local/git-2.5.0/lib64:${LD_LIBRARY_PATH}"

# Setup Gaffer environment.
PATH=":/home/${USER}/gaffer-dev/gafferDependencies-0.15.0.0-linux/bin:${PATH}"
LD_LIBRARY_PATH=":/home/${USER}/gaffer-dev/gafferDependencies-0.15.0.0-linux/lib:${LD_LIBRARY_PATH}"
LDFLAGS=" -L/home/${USER}/gaffer-dev/gafferDependencies-0.15.0.0-linux/lib ${LDFLAGS}"

```

### Install Eclipse

* I use the latest C++ version of eclipse for Linux (64 bit), which is (mars-1) eclipse-cpp-mars-1-linux-gtk-x86_64.tar.gz. Other versions will also work.
* This can be downloaded from [www.eclipse.org](http://www.eclipse.org).
* Installing it is just a matter of unpacking it into **APPS_ROOT**.



### Update Git and Scons Versions

* I use Git version 2.5.0 and Scons version 2.4.1. But other versions close to these will also likely work.
* Build and install Git.
* Scons will be built later down below.
* Details on how to build Git and how to adjust your shell environment script will be described here at a later time.

### Getting 3rd Party Renderers

* Download the latest version of 3Delight Studio Pro from [www.3delight.com](http://www.3delight.com).
  * 3Delight offers one free license per customer.
* Download the latest version of Arnold SDK from [www.solidangle.com](http://www.solidangle.com).
  * Solid Angle offers one trial license per customer. It doesn't expire but it places a watermark on rendered images after 15 days.
* Details on how to install these and adjust your shell environment script will be described here at a later time.

### Getting Source Code

* Download the latest prebuilt dependencies from the [gafferDependencies](https://github.com/johnhaddon/gafferDependencies/releases) project. 
  * Currently the latest version is gafferDependencies-0.15.0.0-linux.tar.gz.

* Fork the ImageEngine/gaffer repository with your GitHub account. 
  * Simply log into your GitHub account and then navigate to the ImageEngine/gaffer reposity. 
  * In the top right area of the page you should see a button labelled "Fork". Click it. 
  * Now when you navigate to your GitHub profile page, you will see the gaffer project listed under your "Popular Repositories".

* Locally clone your fork of gaffer to your machine.
  * In your browser navigate to your gaffer fork, \_GitHub_username\_/gaffer, and copy the clone URL. It will look something like this: https://github.com/_GitHub_username_/gaffer.git
  * In your shell navigate to a directory where you'd like to clone the repo.
  * Type: git clone https://github.com/_GitHub_username_/gaffer.git

* At this point we have all the source code needed to build gaffer. However for eclipse C++ parsing, I also like to download the Cortex source code. The steps are similar to gaffer described above. You can fork the ImageEngine/cortex repo, and then clone that locally. However because I don't modify cortex, I just clone the ImageEngine/cortex repo directly, without forking it.

### Compiling Gaffer

* This will be filled in soon.