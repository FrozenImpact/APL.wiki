###CSS

[CSS kehtivuse kontroll](http://jigsaw.w3.org/css-validator/validator?uri=http%3A%2F%2Futstudentforum.azurewebsites.net%2Findex.php&profile=css3&usermedium=all&warning=1&vextwarning=&lang=en)

###HTML

[HTML kehtivuse kontrol](http://validator.w3.org/check?uri=http%3A%2F%2Futstudentforum.azurewebsites.net%2F&charset=%28detect+automatically%29&doctype=Inline&group=0)

### Google pagespeed

[Google pagespeed test](https://developers.google.com/speed/pagespeed/insights/?url=http%3A%2F%2Futstudentforum.azurewebsites.net%2Findex.php&tab=desktop)

### Lahusus

- CSS on kõik eraldy failis styles.css
- Valdav osa javaskriptist on eraldi .js failides. Väljaarvatud kohad, kus on vaja kasutada php koodi javaskripti sees ja kohad, kus trükitaske javaskript php echo'ga, vastavalt php if-else harule. Funktsioon "perioodiliselt_tehtav()" saab erineva sisu, vastavlt sellele, milline php fail on avatud, kuid selle väljakutsumine toimub extended_features.js failis.
- HTML skelett on failis index.php, sisu sõltub $_GET päringutest, ning luuakse erinevate php ja javascript skriptidega vastavalt kasutaja tegevusele.


