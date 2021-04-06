xtreemfs setup 

first node osd, dir service and metadata service

cd /etc/yum.repos.d/
wget "http://download.opensuse.org/repositories/home:/xtreemfs/CentOS_7/home:xtreemfs.repo"

yum install xtreemfs-server
yum install xtreemfs-client


/etc/init.d/xtreemfs-dir start

/etc/init.d/xtreemfs-mrc start

/etc/init.d/xtreemfs-osd start

modprobe fuse

firewall-cmd --add-port=30638/tcp --permanent
firewall-cmd --add-port=30638/udp --permanent

firewall-cmd --add-port=32638/udp --permanent
firewall-cmd --add-port=32638/tcp --permanent

firewall-cmd --add-port=32640/tcp --permanent
firewall-cmd --add-port=32640/udp --permanent

firewall-cmd --reload 


should now see interface at ip:30638


second & third node (osd 2 and 3):


cd /etc/yum.repos.d/
wget "http://download.opensuse.org/repositories/home:/xtreemfs/CentOS_7/home:xtreemfs.repo"

yum install xtreemfs-server

(do this as root)
vim /etc/xos/xtreemfs/osdconfig.properties

change dir_service.host to node 1's ip

firewall: 

firewall-cmd --add-port=30638/tcp --permanent
firewall-cmd --add-port=30638/udp --permanent

firewall-cmd --add-port=32638/udp --permanent
firewall-cmd --add-port=32638/tcp --permanent

firewall-cmd --add-port=32640/tcp --permanent
firewall-cmd --add-port=32640/udp --permanent

firewall-cmd --reload 

start our osd service with:

/etc/init.d/xtreemfs-osd start


You should now see 3 "SERVICE_TYPE_OSD" entries on the webui. this is the min we need for replication.

setup file replication:


go onto our first node where the client is installed and make and mount a volume:

cd ~

mkdir dfsstorage

mkfs.xtreemfs localhost/dfsstorage

mount.xtreemfs localhost/dfsstorage ~/dfsstorage/


now we can put somehting in the voulme and replicate it:

cd dfsstorage

echo "hi here is some data" > data.txt

check and see that the file is not replicated currently:

xtfsutil dfsstorage/data.txt

check and see that our osd's show up and are available for replication:
 xtfsutil -l dfsstorage/data.txt

set the replication mode to read/write replication with majority voting to our file:

xtfsutil -r WqRq dfsstorage/data.txt


add our replicas:

xtfsutil -a auto dfsstorage/data.txt

if that works then we can set our defuallt policy  to replicate all new files to the volume
this only chnages the policy for new files and not old ones:

xtfsutil --set-drp --replication-policy WqRq --replication-factor 3 dfsstorage/

then create a new file and check its policy:

echo "new data" > policytest.txt

xtfsutil -l dfsstorage/policytest.txt

you should now see that the data is replicated across all 3 of the nodes!







