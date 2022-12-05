## Suivre la méthode suivante pour supprimer un cours 

1. Depuis tic, se connecter au serveur visé: 
```
ssh tic
ssh NOM-DU-SERVEUR
```

2. Supprimer les enrollment puis le cours 
Il faudra renseigner la variable **COURSE_ID**.  

Pour **Ficus**:

```
sudo -H -u edxapp bash
source /edx/app/edxapp/edxapp_env && cd ~/edx-platform
./manage.py lms dump_course_ids --settings aws
./manage.py cms --settings=aws delete_orphans <COURSE_ID> --commit
./manage.py cms --settings=aws delete_course <COURSE_ID>
```

Pour **Koa**:

```
sudo -H -u edxapp bash
source /edx/app/edxapp/edxapp_env && cd ~/edx-platform
./manage.py lms dump_course_ids --settings production
./manage.py cms --settings=production delete_orphans <COURSE_ID> --commit
./manage.py cms --settings=production delete_course <COURSE_ID>
```