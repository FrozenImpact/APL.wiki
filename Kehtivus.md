###CSS

[CSS kehtivuse kontroll](http://jigsaw.w3.org/css-validator/validator?uri=http%3A%2F%2Futstudentforum.azurewebsites.net%2Findex.php&profile=css3&usermedium=all&warning=1&vextwarning=&lang=en)

###HTML

[HTML kehtivuse kontrol](http://validator.w3.org/check?uri=http%3A%2F%2Futstudentforum.azurewebsites.net%2F&charset=%28detect+automatically%29&doctype=Inline&group=0)

Valepositiivsed: 

- Kõik vead, mis on seotud sellega, et linkides on kirjutatud tühik "%20" asemel. See ei ole siiamaani probleeme tekitanud, ning selleks vajalik parandus oleks lihtsalt elementaarse stringi otsi-asenda meetodi kopeerimine igale poole, ning see teeks koodi tarbetult keeruliseks.
- Nõutakse ka $_GET päringute escape-imist "& amp ;" sümboliga (no spaces), kuid ka selle parandus oleks puhtmehhaaniline, ning ebavajalik selles projekti arengujärgus.

Mõnes rakenduse vaates leiab ka muid vigu.

### Google pagespeed

[Google pagespeed test](https://developers.google.com/speed/pagespeed/insights/?url=http%3A%2F%2Futstudentforum.azurewebsites.net%2Findex.php&tab=desktop)

### Lahusus

#####Valdav osa javaskriptist ja JQerist paikneb eraldi failides:

- extended_features.js - perioodiliselt käivad funktsioonid nagu näiteks data push ja veebiühenduse kontroll ning offline andmete salvestamine küpsistesse
- script_for_all_pages.js - ainete filter paremal, vajalik mistahes lehel v.a. meldimise leht
- facebook.js - facebookiga ühendumine, vajalik igal lehel

vaid üksikuid javaskripti juppe võib leida ka onClick="" atribuudina html elementide küljes

#####CSS on kõik eraldy failis styles.css, html atribuudina leidub mõnes kohas vaid teksti valgeks värvimine

#####Kõik skriptid on serveripoolsed, väljaarvatud küpsistesse mustandi salvestamine, mida me ei ole eraldi faili pannud, sest nii on mugavam asju hallata. 

Veebilehe üldine skelett html kujul põhiliselt on failis index.php, kogu veebilehe navigatsioon toimub GET päringutega sellele samale lehele. Ülejäänud php failid on serveripoolsed skriptid, koos mõne html jupikesega. Väljaarvatud logon.php, mis sisaldab ainult sisselogimisdialoogi.


