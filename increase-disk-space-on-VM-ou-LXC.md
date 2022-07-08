# For a VM:  

Increasing disk space on a VM can differe quite a lot depending on your linux distribution, ubuntu version, and even the way you configured your vm during the first installation.


So here are 2 tutos about increasing space disk. 
One for ubuntu 20.04 with ext4 partition, the other for ubuntu 16.04 with an lvm partition

***

**Ubuntu 20.04 (koa-qualif) - ext4 type partition** _(which is a standard configuration)_

Follow the steps of this [link](https://weuplearningcom.sharepoint.com/:b:/s/IT/ERx3TWvThaxApmgTAjamsHEBZY4bB831LYEXN62LJp3YXQ?e=Xv13yn)


***


**Ubuntu 16.04 - lvm type partition**

Go on this [link](https://memo-linux.com/proxmox-etendre-lespace-disque-avec-lvm/) and follow all the step  

replace `dmesg | grep vda` by `dmesg | grep sda`  

and replace all the occurence of `vda` by `sda`

***

# For a container:  

Go on this [link](https://memo-linux.com/proxmox-etendre-lespace-disque-avec-lvm/) and follow only the part 1 "Agrandir l’espace disque sur l’hyperviseur"  

