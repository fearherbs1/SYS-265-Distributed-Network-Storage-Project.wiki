# xtreemFS Setup

## Set up the first node as an osd, with directory service and metadata service enabled.

### First Node Setup:

Add The Repo:  
`cd /etc/yum.repos.d/`  
`wget "http://download.opensuse.org/repositories/home:/xtreemfs/CentOS_7/home:xtreemfs.repo"`
  
Install the Client and the server:  
`yum install xtreemfs-server`  
`yum install xtreemfs-client`  

Start the Directory, Metadata, and OSD Services:  
`/etc/init.d/xtreemfs-dir start`

`/etc/init.d/xtreemfs-mrc start`

`/etc/init.d/xtreemfs-osd start`

Load the FUSE kernel module:  
`modprobe fuse`  

Setup Our firewall Rules:  

`firewall-cmd --add-port=30638/tcp --permanent`  
`firewall-cmd --add-port=30638/udp --permanent`  

`firewall-cmd --add-port=32638/udp --permanent`  
`firewall-cmd --add-port=32638/tcp --permanent`  

`firewall-cmd --add-port=32640/tcp --permanent`  
`firewall-cmd --add-port=32640/udp --permanent`  

`firewall-cmd --reload`   

### You should now see the interface at `{first_node_ip}:30638` in a web browser:  

![Figure 1](https://cdn.discordapp.com/attachments/824661154017050664/829115809477034014/unknown.png)
![](https://cdn.discordapp.com/attachments/824661154017050664/829115896425349171/unknown.png)
![](https://cdn.discordapp.com/attachments/824661154017050664/829115935716540446/unknown.png)
## Setup the second & third nodes (osd 2 and 3):

### Commands for Nodes 2 and 3:

Add The Repo:  
`cd /etc/yum.repos.d/`  
`wget "http://download.opensuse.org/repositories/home:/xtreemfs/CentOS_7/home:xtreemfs.repo"`

Install the Server:  
`yum install xtreemfs-server`
 
We then need to edit the OSD config to point this node at our first node.  
To do this we first open the properties file:  
`sudo vim /etc/xos/xtreemfs/osdconfig.properties`  

Then `change dir_service.host` to node 1's ip and save and exit.  
Example:  
`dir_service.host = 192.168.1.100`

Setup Our firewall Rules:  

`firewall-cmd --add-port=30638/tcp --permanent`  
`firewall-cmd --add-port=30638/udp --permanent`  

`firewall-cmd --add-port=32638/udp --permanent`  
`firewall-cmd --add-port=32638/tcp --permanent`  

`firewall-cmd --add-port=32640/tcp --permanent`  
`firewall-cmd --add-port=32640/udp --permanent`  

`firewall-cmd --reload` 

Start just the osd service using the following command:  

`/etc/init.d/xtreemfs-osd start`  

You should now see 3 "SERVICE_TYPE_OSD" entries on the webui. This is the minimum amount we need for a fault tolerant setup for our files.  

## Setup File Replication:

Go onto the first node where the client is installed and make and mount a volume. This is done with the following commands:

Go to our home directory:  
`cd ~`  

Create a mount path:  
`mkdir dfsstorage`  

Create a volume, If you are not mounting the volume on node 1, be sure to replace `localhost` with node 1's ip address.  
`mkfs.xtreemfs localhost/dfsstorage`  

Mount the volume to the folder we created:  
`mount.xtreemfs localhost/dfsstorage dfsstorage/`    

Now we should be able to put something in the volume and set it to replicate across our nodes.   
We can do this with the following commands:  

Enter our dir:  
`cd dfsstorage`

Make a random text file with some data:  
`echo "hi here is some data" > data.txt`  

Run the xtf command. Notice how the file is not replicated yet.  
`xtfsutil dfsstorage/data.txt`  

Check and see that the osd's show up and are available for replication with the following command: 
You should see your 3 OSD nodes in the output:  
`xtfsutil -l dfsstorage/data.txt`


Now set the replication mode to read/write replication with majority voting to the file with the command:  

`xtfsutil -r WqRq dfsstorage/data.txt`    

Then add our replicas using the command:  

`xtfsutil -a auto dfsstorage/data.txt`

If that works then we can set our default policy to replicate all new files to the volume.
This is very useful as we do not need to replicate a file every time it is added.  
**This only changes the policy for new files and not old ones.**  
Use the following command to do so:  

`xtfsutil --set-drp --replication-policy WqRq --replication-factor 3 dfsstorage/`  

Finally, create a new file and check its policies with following set of commands:

`echo "new data" > policytest.txt`  

`xtfsutil -l dfsstorage/policytest.txt`  

If everything is setup correctly, you should now see that the data is replicated across all 3 of the nodes!
![Figure 2](https://media.discordapp.net/attachments/824661154017050664/829116039932411944/unknown.png)