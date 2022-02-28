Installation et configuration de GlusterFS
1. Installer GlusterFS

apt install glusterfs-server glusterfs-client
systemctl start glusterd.service
systemctl enable glusterd.service
2. Configurer la réplication entre 2 serveurs :

Sur serveur 1 :

La commande gluster peer probe <IP_de_serveur2> sert a connecter les serveurs entre eux.

gluster peer probe <IP_de_serveur2>

La commande gluster volume create <Nom_du_volume> replica 2 ... créer le volume de réplication.

gluster volume create <Nom_du_volume> replica 2 <IP_de_serveur1>:/<Chemin_du_dossier_de_réplication_serveur> <IP_de_serveur2>:/<Chemin_du_dossier_de_réplication_serveur> force
gluster volume start <Nom_du_volume>

La commande mount -t glusterfs ... est là pour monter le volume. Le <chemin_du_dossier_a_répliquer> est le chemin vers le dossier qui sera répliqué.

ATTENTION : le dossier répliqué perdras toute ses données une fois la commande mount effectué !!!

mount -t glusterfs <IP_de_koa-pprod-1>:/<nom_du_volume> <chemin_du_dossier_a_répliquer>

Sur serveur 2 :

mount -t glusterfs <IP_de_ serveur2>:/<nom_du_volume> <chemin_du_dossier_a_répliquer>
Exemple :

IP de Serveur 1 : 172.16.4.129
IP de Serveur 2 : 172.16.4.130

Sur serveur 1:

gluster peer probe 172.16.4.130
gluster volume create edx-themes replica 2 172.16.4.129:/glustered-data 172.16.4.130:/glustered-data force
gluster volume start edx-themes

Si le volume a bien été créer la commande gluster volume status devrait afficher :

root@koa-pprod-1:~# gluster volume status
Status of volume: edx-themes
Gluster process                                          TCP Port     RDMA Port        Online       Pid
-----------------------------------------------------------------------------------------------------------------------
Brick 172.16.4.129:/glustered-data            49152                     0                 Y           1131
Brick 172.16.4.130:/glustered-data            49152                     0                 Y           966
Self-heal Daemon on localhost                    N/A                     N/A               Y           1183
Self-heal Daemon on 172.16.4.130             N/A                     N/A               Y           1002
Task Status of Volume edx-themes
-----------------------------------------------------------------------------------------------------------------------
There are no active volume tasks

mount -t glusterfs 172.16.4.129:/edx-themes /edx/app/edxapp/edx-themes
3. Configurer la réplication entre 3 serveurs :

Sur serveur 1 :

gluster peer probe <IP_de_serveur2>
gluster peer probe <IP_de_serveur3>
gluster volume create <Nom_du_volume> replica 3 <IP_de_serveur1>:/<Chemin_du_dossier_de_réplication_serveur> <IP_de_serveur2>:/<Chemin_du_dossier_de_réplication_serveur> <IP_de_serveur3>:/<Chemin_du_dossier_de_réplication_serveur> force
gluster volume start <Nom_du_volume>
mount -t glusterfs <IP_de_koa-pprod-1>:/<nom_du_volume> <chemin_du_dossier_a_répliquer>

Sur serveur 2 :

mount -t glusterfs <IP_de_ serveur2>:/<nom_du_volume> <chemin_du_dossier_a_répliquer>

Sur serveur 3 :

mount -t glusterfs <IP_de_ serveur3>:/<nom_du_volume> <chemin_du_dossier_a_répliquer>
Exemple :

IP de Serveur 1 : 172.16.4.129
IP de Serveur 2 : 172.16.4.130
IP de Serveur 3 : 172.16.4.131

Sur serveur 1:

gluster peer probe 172.16.4.130
gluster peer probe 172.16.4.131
gluster volume create media replica 3 172.16.4.129:/glustered-data2 172.16.4.130:/glustered-data2 172.16.4.131:/glustered-data2 force
gluster volume start media

Si le volume a bien été créer la commande gluster volume status devrait afficher :

root@koa-pprod-1:~# gluster volume status
Status of volume: edx-themes
Gluster process                                          TCP Port     RDMA Port        Online       Pid
-----------------------------------------------------------------------------------------------------------------------
Brick 172.16.4.129:/glustered-data            49152                     0                 Y           1131
Brick 172.16.4.130:/glustered-data            49152                     0                 Y           966
Brick 172.16.4.131:/glustered-data            49153                     0                 Y           20475
Self-heal Daemon on localhost                    N/A                     N/A               Y           1183
Self-heal Daemon on 172.16.4.130             N/A                     N/A               Y           1002
Self-heal Daemon on 172.16.4.131             N/A                     N/A               Y           20496

Task Status of Volume edx-themes
-----------------------------------------------------------------------------------------------------------------------
There are no active volume tasks

ATTENTION : le dossier répliqué perdras toute ses données une fois la commande mount effectué !!!

mount -t glusterfs 172.16.4.129:/media /edx/var/edxapp/media

Sur serveur 2 :

mount -t glusterfs 172.16.4.130:/media /edx/var/edxapp/media

Sur serveur 3 :

mount -t glusterfs 172.16.4.131:/media /edx/var/edxapp/media

Choses a savoirs :

ATTENTION : ne pas delete le volume avant de umount sur tout les serveurs ayant ce volume monter, sinon le dossier qui n'a pas été umount auras des bugs !

Après un reboot il faut retaper la commande mount -t ... Exemple :

mount -t glusterfs 172.16.4.129:/media /edx/var/edxapp/media

Exemple d'un umount avec le volume media

umount -l glusterfs 172.16.4.129:/media

ATTENTION : le dossier répliqué perdras toute ses données une fois la commande mount effectué !!!

Pour effacer GlusterFS :

sudo apt purge gluster*
sudo apt autoremove