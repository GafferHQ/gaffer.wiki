### Assumptions

This is my example setup to build or develop code specifically for the Gaffer project on CentOS Linux 7. It doesn't cover modifying other dependent projects like Cortex. I will assume that you already have a GitHub account. It's pretty painless to sign up for GitHub. I also use eclipse (mars-1) for development.

### Update Git and Scons Versions

* Download the latest versions of Git and Scons.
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
  * In your browser navigate to your gaffer fork, _GitHub_username_/gaffer, and copy the clone URL. It will look something like this: ''https://github.com/_GitHub_username_/gaffer.git''
  * In your shell navigate to a directory where you'd like to clone the repo.
  * Type: git clone https://github.com/_GitHub_username_/gaffer.git

* At this point we have all the source code needed to build gaffer. However for eclipse C++ parsing, I also like to download the Cortex source code. The steps are similar to gaffer described above. You can fork the ImageEngine/cortex repo, and then clone that locally. However because I don't modify cortex, I just clone the ImageEngine/cortex repo directly, without forking it.

### Compiling Gaffer

* This will be filled in soon.