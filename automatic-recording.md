
= Recordings =

Recordings can be automated based on the EPG info and a rules file.

Prepare a reasonably large harddisk (1TB) and mount it automatically on boot by (adapt):
* labeling it
<pre>
lsblk -o name,fstype,size,label,mountpoint
sudo umount /dev/sda1
e2label /dev/sda1 Storage 
</pre>
* preparing the mount point
<pre>
sudo mkdir /media/storage
</pre>
* editing <code>/ets/fstab</code>:
<pre>
LABEL=Storage		/media/storage	ext4	defaults		1 1
</pre>

