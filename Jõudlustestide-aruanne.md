Meie jõudlustest simuleerib kahtekümment samaaegset virutaalset kasutajat (Virtual user - VU). Järgnev graafik kujutab lehekülje laadimiskiiruse muutust, vastavalt samaaegsete aktiivsete kasutajate arvule.

![](http://i.imgur.com/KyJl9En.png)

Nagu näha, laadimiskiirus on stabiilne, ning kasutajate arvu suurenemine sellises mahus oluliselt seda ei mõjuta.

Järgnevas tabelis on meie veebilehe ressursid ja nende laadimikatsed koos aegadega. 

![](http://i.imgur.com/raocoC3.png)

Kõik katsed õnnestusid, kusjuures aeglaseim oli ~500ms, ning kiireim ~300ms.

Kokkuvõttes oleme esialgsete jõudlustestide tulemustega rahul. Optimiseerimist me ei teinud. Küll aga on meil plaanis lisada veel omadusi, mida oleme esialgu kõrvale jätnud, kuna märkasime kiiruse langust. Näiteks sõne, mis näitab, mitu kommentaari postitusel on. Jõudlusteste jooksutame ilmselt uuesti pärast selliste omaduste lisamist.

***

[testi tulemused testi teenusepakkuja veebilehel](https://app.loadimpact.com/load-test/ee7d37b5-6fb6-47b8-8818-a2f83d991484
)

 