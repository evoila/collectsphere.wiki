The first step is to deploy a system that is going to run Collectd and the Collectsphere plugin. The required resources depend highly on the size of your infrastructure. Collectsphere spawns one thread for every ESXi host and VM to fetch the data via the vSphere API. They spawn all at once utilizing a good amount of CPU power and even more memory. This is necessary in order to have a low execution time for the plugin. 

The installation process will be demonstrated on Ubuntu 14.04 LTS:

1. Install Git and clone the collectsphere repository

`apt-get install git-core`

`git clone https://github.com/evoila/collectsphere.git`

2. Install dependencies for collectsphere

`apt-get install -y python-pip`

`pip install pysphere`

3. Perform a manual run

`cd collectsphere`
`cp run.py run-test.py`
`vim run-test.py`

Edit the lines that configure collectsphere to look like this:

`children.append(Conf('Name', ('test',)))`

`children.append(Conf('Host', ('r1.vxpertise.net',)))`

`children.append(Conf('Port', ('4430',)))`

`children.append(Conf('Username', ('root',)))`

`children.append(Conf('Password', ('*********',)))`



`sudo apt-get install collectd`

