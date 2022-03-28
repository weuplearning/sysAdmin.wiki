# Activer un certificat sur une plateforme Koa

### 1. Mettre à jour le Json de la 'Site Configuration' sur l'admin :

Ajouter la clé suivante (test sur koa-qualif avec linkingcities)  : 

```

	"CERTIFICATE_LAYOUT": {
		"course-v1:linkingcities+01+2021": {
			"certificate_width": 1100,
			"certificate_height": 783,
			"name_position_x": 520,
			"font_size": 32,
                        "font_color": [30, 139, 195],
			"date": "Certificat d\u00e9livr\u00e9 \u00e0 Paris, le ",
			"date_lang": "en",
			"date_position_x": 183,
			"date_position_y": 352,
                        "font_color_2": [255, 255, 255],
			"font_size_2": 15,
			"font_name": "OpenSans",
			"font_url": "/edx/var/edxapp/media/microsites/linkingcities/Oxygen-Regular.ttf",
			"certificate_url": "/edx/var/edxapp/media/microsites/linkingcities/GEN_Attestation_embarquez_vos_apprenants.png"
		}
	},

```

Sur l'exemple ci-dessus il faut modifier le course_id (on peut en ajouter plusieurs pour une même plateforme).  
Ces paramètres sont récupérés et utilisés dans la views:   
`/edx/app/edxapp/edx-platform/lms/djangoapps/wul_apps/certificates/views.py`  

La clé `font_color` prend en valeur une liste de trois valeur pour RGB.  
Si il est nécessaire d'écrire en gras il suffit d'utiliser une font au format Bold.  
Il est possible d'ajouter une clé `name_position_y`, si celle-ci est manquante le texte sera centré.  
Le même fonctionnement est possible pour `date_position_y`.  
`date` correspond à la phrase à afficher avant la date.   
`font_size_2` et `font_color_2` correspondent à la taille et la couleur de police utilisés pour la date.  
Il est possible d'ajouter une clé `date_lang` avec pour valeur `en`. Le format de la date sera alors modifié (si manquant la valeur par défaut sera `fr`).  
Par défaut, le prénom de l'utilisateur est en capitalize() et le nom en upper(), pour modifier cela il faudra modifier le script _views.py_ .

### 2. Modification sur le Studio  

1. Ajouter la valeur de seuil pour l'obtention de l'attestation dans le cours (Paramètres > Évaluation)
1. Ajouter une unité de certification (format raw html)  
1. Reporter la limite d'obtention du certificat dans le texte  
1. Mettre à jour le course_id (deux occurrences)

le fichier raw.html doit ressembler à ca : 

```
<h2>Obtenir mon Attestation de réussite</h2>
<div id="while-message">Veuillez patienter nous calculons votre note finale...</div>
<div id="attestation_non">
    <p>Pour obtenir votre Attestation de réussite vous devez obtenir une moyenne de 70% minimum aux &eacute;valuations. Pour voir ou vous en &ecirc;tes, <strong>vous pouvez visualiser votre score dans l'onglet Progression</strong>.</p>
</div>
<div id="attestation_ok">
    <p>Bravo ! Votre Attestation de réussite est disponible via le lien ci-dessous.</p>
    <div id="cert-button">
        <a href="#" onclick="window.open('/wul_apps/course-v1:linkingcities+01+2021/certificate/generate_pdf', '');"><button style="background-color: white; border: 1px solid rgba(103,177,52,1); text-transform: uppercase; background-image: none; color: rgba(103,177,52,1);"> 
            Mon Attestation de réussite 
        </button></a>
    </div>
</div>
<div id="name-form">
    <p>Veuillez entrer votre nom tel qu'il appara&icirc;tra sur l'attestation de réussite (Attention, votre nom ne sera plus modifiable par la suite).</p>
    <form action="">
        <label for="first_name">Votre pr&eacute;nom <input type="text" name="first_name" /></label> <label for="last_name">Votre nom <input type="text" name="last_name" /></label> 
        <input type="submit" value="Enregistrer" />
    </form>
</div>
<div id="error-register">Une erreur est survenue pendant l'enregistrement de vos donn&eacute;es, veuillez r&eacute;essayer plus tard.</div>

<script>// <![CDATA[
$("#attestation_ok").hide();
$("#attestation_non").hide();
$('#name-form').hide();
$('#error-register').hide();

// liste de taches pour la mise en place d'un certificat
// 1. Mettre à jour le course_id (2 occurences)
// 2. Mettre à jour la note (dans le paragraphe)
// 3. Mettre à jour les paramètres graphique dans le JSON de la Site Configuration

$.ajax({
 	url: "/wul_apps/course-v1:linkingcities+01+2021/certificate/ensure",
    success: function(result){
        if(result.passed){
            $("#attestation_ok").show();
            $('#name-form').hide();
            $("#while-message").hide();
        }
        else{
            $("#while-message").hide();
            $("#attestation_non").show();
        }
    }
});

// $('#name-form').on('submit', function(e) {
//     e.preventDefault();
//     $.ajax({
//         url: 'wul_apps/api/record_name',
//         method: 'POST',
//         data: {
//             first_name: $('input[name="first_name"]').val(),
//             last_name: $('input[name="last_name"]').val()
//         },
//         success: function(data){
//             if (data.name_recorded) {
//                 $('#name-form').hide();
//                 $('#attestation_ok').show();
//             }
//             else {
//                 $('#error-register').show();
//             }
//         }
//     })
// })

// ]]></script>
```