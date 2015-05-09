The first step is to deploy a system that is going to run Collectd and the Collectsphere plugin. The required resources depend highly on the size of your infrastructure. Collectsphere spawns one thread for every ESXi host and VM to fetch the data via the vSphere API. They spawn all at once utilizing a good amount of CPU power and even more memory. This is necessary in order to have a low execution time for the plugin. 

The installation process will be demonstrated on Ubuntu 14.04 LTS:

# Download Collectsphere and prepare the environment

## Install Git, clone the collectsphere repository and install dependencies

    apt-get install git-core
    git clone https://github.com/evoila/collectsphere.git
    apt-get install -y python-pip
    pip install pysphere

## Perform a manual run
    cd collectsphere
    cp run.py run-test.py
    vim run-test.py

Edit the lines that configure collectsphere to look like this. Later, collectd will contain the configuration. This only for the manual run.

    children.append(Conf('Name', ('test',)))
    children.append(Conf('Host', ('r1.vxpertise.net',)))
    children.append(Conf('Port', ('4430',)))
    children.append(Conf('Username', ('root',)))
    children.append(Conf('Password', ('*********',)))

Now execute run-test.py:

    python run-test.py

The output should look something like this:

    collectd [INFO]: configure_callback: Loaded config: name=test, host=r1.vxpertise.net, port=4430, verbose=True, username=root, password=******, host_metrics=5, vm_metrics=4, inventory_refresh_interval=600
    collectd [INFO]: create_environment: URL: r1.vxpertise.net:4430
    Conf/Init Time: 5.29135704041
    collectd [INFO]: InventoryWatchDog: Running inventory refresh ...
    collectd [INFO]: InventoryWatchDog: Discovered cluster lab cluster
    collectd [INFO]: InventoryWatchDog: Cluster lab cluster never seen before
    collectd [INFO]: InventoryWatchDog: Found 1 hosts in cluster lab cluster
    collectd [INFO]: InventoryWatchDog: Found 76 registered VMs in cluster lab cluster
    collectd [INFO]: InventoryWatchDog: Removed 0 VMs from my inventory cache
    collectd [INFO]: InventoryWatchDog: Adding 76 VMs to cache. Spawning threads...
    collectd [INFO]: InventoryWatchDog: Spawned 50 threads (0 - 49) to fetch VM objects in cluster lab cluster
    collectd [INFO]: read_callback: entering environment: test
    collectd [INFO]: read_callback: Inventory is empty. Skipping to next environment
    collectd [INFO]: read_callback: Spawned a total of 0 threads to fetch Host and VM metrics.
    collectd [INFO]: read_callback: Dispatched a total of 0 values to collectd.
    Read Time: 0.00205302238464
    collectd [INFO]: InventoryWatchDog: Spawned 26 threads (50 - 75) to fetch VM objects in cluster lab     cluster
    collectd [INFO]: InventoryWatchDog: All threads returned. Publishing inventory...
    collectd [INFO]: InventoryWatchDog: Discovered 1 hosts and 76 VMs in 1 clusters in 56 seconds. Next     refresh in 600 seonds.
    collectd [INFO]: read_callback: entering environment: test
    collectd [INFO]: read_callback: found 1 hosts and 76 VMs in the inventory cache
    collectd [INFO]: read_callback: Cluster lab cluster: Spawning 1 threads to fetch host metrics.
    collectd [INFO]: read_callback: Cluster lab cluster: Spawning 76 threads to fetch VM metrics.
    collectd [INFO]: read_callback: Spawned a total of 77 threads to fetch Host and VM metrics.
    host=None, plugin=collectsphere, plugin_instance=None, time=None, type=gauge, type_instance=lab cluster.host.node00.mem.all.usage.perc, values=[5040.0], meta=None
    host=None, plugin=collectsphere, plugin_instance=None, time=None, type=gauge, type_instance=lab cluster.host.node00.cpu.all.usage.perc, values=[3134.0], meta=None
    host=None, plugin=collectsphere, plugin_instance=None, time=None, type=gauge, type_instance=lab cluster.host.node00.disk.all.usage.KBps, values=[276.0], meta=None

# Install and configure Collectd

## Installation and general configuration

    sudo apt-get install collectd


