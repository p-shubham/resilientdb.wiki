# Welcome to the ResilientDB wiki!
This page will guide you through ResilientDB. This document is the one-stop location to know about the modules and implementations of ResilientDB without even going through the codebase. Enjoy!

For more information visit us at <a href='https://resilientdb.com/'>resilientdb.com</a>

### Contents
* Set up your environment
* Getting Started
* Modules
* Roadmap and Current Status
* We need your contribution!
* Future Work
* About us

***
### Set up your Environment
***
For first time users, we recommend trying ResilientDB with Docker containers. To run ResilientDB with Docker, the following dependencies must be installed:
* docker
* docker-compose
In a real environment, ResilientDB can be compiled and executed by: <br>
1. In the `~/path-to-resilientDB` (directoty where ResilientDB is cloned), execute following bash command to untar the dependencies: <br> <br>
`cd deps && \ls | xargs -i tar -xvf {} && cd ..`
<br>
2. In the `~/path-to-resilientDB` run `make` on the terminal to compile. Post compilation, <b>rundb</b> and <b>runcl</b> executables are available. 
3. Here, <b>rundb</b> is used to initialize the backup replicas and the <b>runcl</b> executable is used to initialize the clients.