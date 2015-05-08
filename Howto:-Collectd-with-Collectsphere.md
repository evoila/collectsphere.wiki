The first step is to deploy a system that is going to run Collectd and the Collectsphere plugin. The required resources depend highly on the size of your infrastructure. Collectsphere spawns one thread for every ESXi host and VM to fetch the data via the vSphere API. They spawn all at once utilizing a good amount of CPU power and even more memory. This is necessary in order to have a low execution time for the plugin. 

The installation process will be demonstrated on Ubuntu 14.04 LTS:

First, install collectd:

`sudo apt-get install collectd`

