#**Tehnoloogiad ja kodeerimiskeeled**

Veebilehe osas oleme otsustanud PHP/CSS kasuks, andmebaasi teeme arvatatavasti SQL keeles, kuid sellega alustame hiljem. Esialgu asendavad seda tekstifailid.

#**Meeskonna ja rolli kirjeldus**

Siiamaani on Laimis ja Anni tegelenud rohkem väljanägemisega ja Priit loogikaga, ning arvatatavasti jätkame sarnase korraldusega, kui just töö ei nõua teistsugust lähenemist. Igaüks on iseenda juht. Ülesandeid jaotame vastastikuse kokkuleppe alusel. Aega panustab igaüks täpselt niipalju nagu on vaja. Arendustöö teeme igaüks oma kodus, või siis koos ülikooli hoones vahetundides/peale tunde.

#**Tööülesannete jaotus**

https://github.com/FrozenImpact/APL/milestones?with_issues=no

#**Plaan**

###Etapp 1

- Rakenduse koodirepositooriumi üles seadmine
- Prototüüp

###Etapp 2

- Rakenduse ülesseadmine testkeskkonda
- Projektiplaan

###Etapp 3

- Autentimine (Facebook)
- Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele
- AJAX kasutamine
- Võrguühenduseta kasutatav vähemalt osa funktsionaalsust
- AJAX viited (bookmarks)
- Meldimise (i.k. log in) järel näidatakse lehte, millele kasutaja soovis minna (st. millele viidati)
- Autoriseerimine (st. ainult meldinutele kättesaadav funktsionaalsus ja sisu)

###Etapp 4

- Andmete salvestamine andmebaasi
- Andmebaasi andmete esitamine (sh. JOIN lause)
- Agregeeritud andmete esitamine
- Andmete surumine (data push)
- Päringute arvu ja mahu piiramine (st. veebirakenduse optimeerimine, sh. cache päiste kasutamine, Google PageSpeed?)

###Etapp 5

- Kõik muu, mis tegemata jäi või ei jõudnud, lõpetame siin.

###Etapp 6

- Automaattestid (tähtajaline, 6. etapp)
- Jõudlustestid (tähtajaline, 6. etapp)

###Etapp 7

- Veebilehitsejate tugi - toetatud veebilehitsejate versioonid peaksid moodustama vähemalt 60% veebilehitsejate levikust töölaual ja mobiilsetes seadmetes (2p)
Pooled punktid saab kui toeatate vähemalt 2 enimlevinumast 10-st töölauaveebilehitsejate versioonist ja 1 enimlevinud 5st mobiillsete veebilehitsejate versioonist.
- Aknasuuruste tugi (2p)
   Täispunktide saamiseks peab olema veebilehe kujundus dünaamiliselt kohanduv (testime ka          http://browsershots.org/) Pooled punktid saab kui on toetatud järgmised ekraanisuurused (8 enimlevinud ekraanisuurust veebi kasutamisek  kasutatavatel seadmetel):
   1366x768
   1024x768
   1280x800
   768x1024
   1280x1024
   1920x1080
   1440x900
   320x480
- Veebilehitseja edasi-tagasi nuppude tugi (ka Javascriptiga uuendatud lehtede korral) (2p)
- POST, GET, PUT, HEAD jt. käskude korrektne kasutamine (1p)
- URI-de korrektne kasutamine (1p)
- Põhifunktsionaalsus (st. kõik, mis ei ole mugavusfunktsionaalsus) töötab ka Javascriptita (käitumine võib erineda javascripti toe korral käitumisest) (1p)