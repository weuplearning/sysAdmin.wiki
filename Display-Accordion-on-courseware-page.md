Il est possible d'afficher un menu déroulant similaire à celui présent sur les plateformes Ficus sur Koa.  

Pour cela il faut ajouter la clé suivante dans la **site configuration** via l'admin Django :  

```
	"DISPLAY_ACCORDEON_ON_COURSEWARE": ["course-v1:bmd+FR+2022-03_04-02", "course-v1:bmd+FR+2021-2"],
```

L'affichage se fait donc en fonction du course_id et non pour tous les cours d'un même microsite.


