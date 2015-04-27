###CSS

[CSS kehtivuse kontroll](http://jigsaw.w3.org/css-validator/validator?uri=http%3A%2F%2Futstudentforum.azurewebsites.net%2Findex.php&profile=css3&usermedium=all&warning=1&vextwarning=&lang=en)

###HTML

[HTML kehtivuse kontrol](http://validator.w3.org/check?uri=http%3A%2F%2Futstudentforum.azurewebsites.net%2F&charset=%28detect+automatically%29&doctype=Inline&group=0)

Valepositiivsed: 

- Kõik vead, mis on seotud sellega, et linkides on kirjutatud tühik "%20" asemel. See ei ole siiamaani probleeme tekitanud, ning selleks vajalik parandus oleks lihtsalt elementaarse stringi otsi-asenda meetodi kopeerimine igale poole, ning see teeks koodi tarbetult keeruliseks.
- Nõutakse ka $_GET päringute escape-imist &amp; sümboliga, kuid ka selle parandus oleks puhtmehhaaniline, ning ebavajalik selles projekti arengujärgus.

Mõnes rakenduse vaates leiab ka muid vigu.

### Google pagespeed

[Google pagespeed test](https://developers.google.com/speed/pagespeed/insights/?url=http%3A%2F%2Futstudentforum.azurewebsites.net%2Findex.php&tab=desktop)