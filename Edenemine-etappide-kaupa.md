Sellel leheküljel on kirjeldus iga etapi kohta, mis me antud etapiks reaalselt valmis saime ja tag lingid vastava etapi hindamise ajal valmis olnud koodile.

#Etapp 1
Saime valmis prototüübi, mille wikilehe kogemata kustutasime. Seal oli kolm pildifaili kujul kujutist, üks meie avalehest, üks postituse lehest ja viimane projektilehest. 

Samuti seadsime üles koodirepositooriumi siiasamma githubi versioonihaldussüsteemi. 

Tag link: esimeses etapis polnud veel koodi, seega pole tagi

#Etapp 2
Selles etapis jaotasime tööülesanded ja saime valmis [projekti ajagraafiku](https://github.com/FrozenImpact/APL/milestones?with_issues=no) ja täpsustasime [meie projektis kasutatavad keeled](https://github.com/FrozenImpact/APL/wiki/Project-plan). 

Samuti oli edenemisi koodis, disainisime lehte css faili muutmisega, üldine lehtede index ja post layout ja mõned disainielemendid, näiteks postituse hiirega üle libistamise korral värvi muutmine. 

Realiseerisime php keeles sisselogimise, kommenteerimise, postitused, ning andmebaasi ajutiselt asendavad tekstfailid. 

Lisaks laadisime oma projekti ka [testkeskkonda](http://utstudentforum.azurewebsites.net/).

Tag link: [link](https://github.com/FrozenImpact/APL/releases/tag/phase2)

#Etapp 3

Kolmandaks etapiks pidid [projektiplaani kohaselt](https://github.com/FrozenImpact/APL/wiki/Project-plan) olema implementeeritud järgnevad nähtused:

✓Autentimine (Facebook)

Seda võib näha, vajutades sisselogimisedialoogil nuppu "Facebook", seejärel päritakse facebookist isiku nimi, kui ta annab juurdepääsu ja tehakse php session variable, sarnaselt sellele, kui püüda sisse logida meie lehe kontoga. Niiviisi pakume kasutajakonto tegemisele alternatiivi. TÄHELEPANU: Selleks, et see töötaks, peab url olema midagi sellist: http://localhost/.., 127.0.0.1 või siis meie [azure testkeskkond](http://utstudentforum.azurewebsites.net/). rohkem urle pole ma facebookis whitelistinud.

✓ Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele

Õppeainete nimekirja filtreerimine paremal all toimub iga kord, kui kasutaja laseb nupu üles (onKeyUp), samamoodi ka üle saidi otsingu teostamine, kasutajale pakutakse kolme kõige täpsemat tulemust, ilma lehte uuesti laadimata. Hetkel asendab andmebaasi tekstifail, seetõttu pole andmed järjestatud eriti nutikalt, kuid SQL lausega on seda teha kerge, ning pole vajadust nii keeruliselt tekstifaile töödelda, sest see ei jääks nagunii lõplikusse versiooni sisse.

✓ AJAX kasutamine

Peaaegu kõik javascript on AJAX, seda võib koodis näha index.php faili päises. Seal on kommenteeritud, mida mingi funktsioon teeb. 

✓ Võrguühenduseta kasutatav vähemalt osa funktsionaalsust

Kommentaari kirjutamisel onKeyUp() korral salvestub kõik küpsisesse. See jätkub ka siis, kui võrguühendus kaob. Samuti hea mustandi mugavaks jäädvustamiseks. Võrguühenduse kadumisel kuvatakse kasutajale ka sellekohane teade. Vt. index.php päis.

✓ AJAX viited (bookmarks)

Enamasti seisab urli ees index.php, ning GET-iga pika if elseif konstruktsiooniga (index.php alumises otsas) kuvatakse veebilehe põhisisu. Enamus lehtedel seega bookmarkimine ja back nupud töötavad ootuspäraselt. Alles ei jää näiteks paremal all oleva nimekirja filter ja muud sisestatud tekstid. Aga näiteks kommentaare saab kirjutada ka ilma võrguühenduseta, ning pooleliolev mustand jääb alles ka siis, kui lehelt lahkuda ja hiljem bookmarkiga tagasi tulla.

✓Meldimise (i.k. log in) järel näidatakse lehte, millele kasutaja soovis minna (st. millele viidati)

Kui vajutada "sätted" nuppu olles välja logitud, kuvatakse kasutajale sisselogimisdialoog, lehel logon.php, kus võib logida sisse meie veebisaidi kontoga, või facebookiga, ning tehes ühte neist, tullakse edasi sätete lehele. Samamoodi juhtub ka kui kirjutada kommentaari ilma sisselogimiseta. Logon.php saab GET päringuga asukoha, ning  pärast sisselogimist tullakse tagasi endisele lehele: index.php + GET info, kus pooleliolev kommentaar on alles, ning tuleb uuesti vajutada nuppu "esita".

✓ Autoriseerimine (st. ainult meldinutele kättesaadav funktsionaalsus ja sisu)

Sätete lehekülg, kommenteerimine ja hetkel ka meie näidis-profiilipilt pole nähtav külalistele. Vt. ülemine punkt. Kasutajate andmed võetakse kas facebookist, või siis tekstifailist. Ka kontode loomine töötab, vajutage paremal keskel "Konto loomine". Aga paroolide räsimist pole veel, vaid plain text, seega testimisel soovitame sellega arvestada.

Mida jätkuvalt pole, on SQL andmebaas. Sellest tulenevalt on puudu paljudes kohtades funktsionaalsusest, näiteks saab teha mitu ühe nimega kasutajat, kommentaarid on samad igal foorumi postitusel, postitused on samad igas alamfoorumis, upvote ega downvote ei tee midagi, otsingutulemuste järjekord ei ole ei tähestiku ega kuupäeva alusel jne. Paljud nendest laheneksid praktiliselt iseenesest, kui SQL andmebaas õigesti disainida.

Lisaks otsustasime, et meie veebileht hakkab olema tumedates värvitoonides, mis teeb selle lugemise silmadele mugavamaks, eriti hämaras toas.

Peagi lisame uuendatud prokjekti ka [testkeskkonda](http://utstudentforum.azurewebsites.net/).

~~Tag link: [link](https://github.com/FrozenImpact/APL/releases/tag/Etapp_3)~~

EDIT: Kaitsmisel saime tagasisidet, et meie AJAX viidetest ei piisa, seega tegime paranduse. Nüüd, kui sisestada paremale alla otsingusõna, siis kirjutatakse see ka brauseri aadressiribale vastavaks GET päringuks ja leht on bookmarkitav. Uus tag link: [link](https://github.com/FrozenImpact/APL/releases/tag/Etapp_3_fix
)

#Etapp 4

Neljandaks etapiks pidid [projektiplaani kohaselt](https://github.com/FrozenImpact/APL/wiki/Project-plan) olema implementeeritud järgnevad nähtused:

✓ Andmete salvestamine andmebaasi

on olemas, selle jaoks on db kaustas sql_functions failis olemas funktsioonid addUser(...), addPost(...) ja addComment(), mis on ka projekti failides implementeeritud 

✓ Andmebaasi andmete esitamine (sh. JOIN lause)

on olemas, JOIN lause esineb näiteks funktsioonis getAllPosts(...)

✓ Agregeeritud andmete esitamine

on olemas, funktsioon getCategoriesInPopularityOrder() tagastab agregeeritud andmed, mida kasutatakse lehel kategooriate esitamiseks populaarsuse (postituste arvu) järjekorras.

✗ Andmete surumine (data push)

~~Pole veel tehtud.~~ Vt. paar lõiku edasi.

✓ Päringute arvu ja mahu piiramine (st. veebirakenduse optimeerimine, sh. cache päiste kasutamine, Google PageSpeed?)

Kuna Google PageSpeed näitas, et meie lehe desktopi versioon sai 87 punkti 100-st, siis ei hakanud selle järgi muudatusi tegema, sest telefoni versiooni arendamisega me praegu ei tegele.

Selle etapiga juhtus nii, et asjad jäid viimasele minutile, mistõttu ei õnnestunud kõiki püstitatud eesmärke täita. Näiteks data push selle lisame pärast ametlikku tähtaega, kuid enne etapi kaitsmist. Siis teeme ka uue tagi, ega muuda siia juba kirjutatut, vaid lisame lõppu juurde.

Peagi lisame uuendatud prokjekti ka [testkeskkonda](http://utstudentforum.azurewebsites.net/).

~~Tag link: [link](https://github.com/FrozenImpact/APL/releases/tag/Etapp_4)~~

EDIT: 

✓ Andmete surumine (data push)

Javaskript värskendab postituste/kommentaaride loetelu perioodiliselt, mis tähendab, et kasutaja ei pea kogu lehte ise käsitsi uuesti laadima. Kõik muudatused, mis muud kasutajad tegid meie lehele, alates kasutaja esmasest lehe laadimisest, ilmuvad koheselt tema ekraanile.

Uus tag link: [link](https://github.com/FrozenImpact/APL/releases/tag/Etapp_4_fix)

#Etapp 5

[Projektiplaani kohaselt](https://github.com/FrozenImpact/APL/wiki/Project-plan) ei olnudki meil selleks etapiks eriti midagi plaanitud. Sestap otsustasime kasutada aega, et parandada [css/html kehtivust](https://courses.cs.ut.ee/2015/vl/spring/Main/Kehtivus). Selle kirjapanekuks ja valepositiivsete kirjelduseks tegime ka selle [wikilehe] (https://github.com/FrozenImpact/APL/wiki/Kehtivus). Lisaks veel:

- faceooki sisselogimise täiustused, nüüd esinevad vead märgatavalt vähem sagedasti
- tekstikastidele ülejäänud lehega kokkusobiv disain, seal, kus seda veel ei olnud
- profiilileht, kasutaja tegevuse ajalooga
- facebookiga sisseloginutel on nime kõrval nüüd facebooki ikoon
- loobusime otsingu eelvaatest
- päringu teostamise ajal kuvatakse kasutajale sõna "Loading...", mitmetes kohtades, kus on aeganõudvad päringud
- kasutaja saab ühe korra anda poolt või vastuhääle postitusele või kommentaarile
- postitused on grupeeritud 10 kaupa lehekülgedele nii foorumi avalehtedel, otsingutulemuste lehel ja profiililehel
- kasutaja kogu postituste/kommentaaride arv on kirjas paremal üleval ja profiililehel

~~Tag link: [link](https://github.com/FrozenImpact/APL/releases/tag/Etapp_5)~~

Post-deadline-fix tag link: [link](https://github.com/FrozenImpact/APL/releases/tag/Etapp_5_fix)

Uusimad kehtivuse uuendused pole selles tagis.

#Etapp 6

Kuuendaks etapiks on [Projektiplaani kohaselt](https://github.com/FrozenImpact/APL/wiki/Project-plan#etapp-6) plaanis läbi viia automaattestid ja jõuslustestid. Seda me ka tegime, ning vastavalt [aine kodulehel](https://courses.cs.ut.ee/2015/vl/spring/Main/Testid) toodud juhistele, kirjutasime ka aruanded.

Automaattestide aruanne: https://github.com/FrozenImpact/APL/wiki/Automaattestide-aruanne

Jõudlustesti aruanne: https://github.com/FrozenImpact/APL/wiki/J%C3%B5udlustestide-aruanne

Kuna koodi me muudatusi ei teinud, siis pole ka uut tagi. Koodi allatõmbamiseks kasutage eelmise etapi viimast tagi.

#Etapp 7

[Projektiplaani kohaselt](https://github.com/FrozenImpact/APL/wiki/Project-plan#etapp-7) on selleks etapiks kavas täita nõuded, mida kontrollitakse projekti lõpus. Palju asju juba töötasid ilma midagi tegemata, näiteks Veebilehitseja edasi-tagasi nuppude tugi, ja enamus brausereid/ekraanisuuruseid. Peamine lisafunktsionaalsus mis me lisasime on parempoolse paneeli peitmine, kui ekraani laius on väiksem kui 800. Kasutaja saab sellisel juhul tuua käsitsi nupuga esile parempoolse paneeli, kui tal on vaja vajutada seal midagi. 

Samuti töötab nüüd põhifunktsionaalsus ilma javascriptita, see on siis postituste/kommentaaride lugemine/tegemine. Ja kasutajakonto loomine/sisselogimine.

Lõpetasime ka ühe omaduse, mis oli juba meie kõige esialgsemal projekti šketsil, nimelt loendur, mis näitab mitu vastust mingil postitusel on.

#####✗ Veebilehitsejate tugi

- ✓ Chrome (PC)
- ✗ Internet Explorer (PC)
- ✓ Safari (PC)
- ✓ Firefox (PC)
- ✓ Chrome (Telefon)
- ? Internet Explorer (Telefon)
- ? Safari (Telefon)
- ✓ Android browser (Telefon)

? tähendab, et meil pole seadet, millega testida.

#####✓ Aknasuuruste tugi

- ✓ Kujundus on dünaamiliselt kohanduv
- ✓ 1366x768 
- ✓ 1024x768 
- ✓ 1280x800 
- ✓ 768x1024  (1st gen iPad)
- ✓ 1280x1024 
- ✓ 1920x1080 
- ✓ 1440x900 
- ✓ 320x480*   (1st gen smartphones)

*Mõnes kohas on horisontaalne scrollimine, et kasutajade postituste vorming oleks järjepidev.

#####✓ Veebilehitseja edasi-tagasi nuppude tugi (ka Javascriptiga uuendatud lehtede korral)

#####✓ [POST, GET, PUT, HEAD jt. käskude korrektne kasutamine](https://courses.cs.ut.ee/2015/vl/spring/Main/API)

#####✓ [URI-de korrektne kasutamine](https://courses.cs.ut.ee/2015/vl/spring/Main/API)

#####✓ Põhifunktsionaalsus (st. kõik, mis ei ole mugavusfunktsionaalsus) töötab ka Javascriptita

Tag link: [link](https://github.com/FrozenImpact/APL/releases/tag/Etapp_7)
