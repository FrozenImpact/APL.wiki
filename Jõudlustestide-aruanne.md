Meie jõudlustest simuleerib kahtekümment samaaegset virutaalset kasutajat (Virtual user - VU). Järgnev graafik kujutab lehekülje laadimiskiiruse muutust, vastavalt samaaegsete aktiivsete kasutajate arvule.

![Fig 1. Virutaalsete kasutajate arv ja laadimiskiirus](http://i.imgur.com/KyJl9En.png)

Nagu näha, laadimiskiirus on stabiilne, ning kasutajate arvu suurenemine sellises mahus oluliselt seda ei mõjuta.

[testi tulemused testi teenusepakkuja veebilehel](Jõudlustesti tulemused: https://app.loadimpact.com/load-test/ee7d37b5-6fb6-47b8-8818-a2f83d991484
)

URL	Load zone	User scenario	Successful	Failed	Last avg
utstudentforum.azurewebsites.net/../facebook.js
Portland, US (Amazon)	Auto generated scenario	144	0	299.27ms
utstudentforum.azurewebsites.net/../script_for_all_pages.js
Portland, US (Amazon)	Auto generated scenario	144	0	297.4ms
utstudentforum.azurewebsites.net
Aggregated (World)	Auto generated scenario	144	0	346.41ms
utstudentforum.azurewebsites.net/../search-iconB.png
Aggregated (World)	Auto generated scenario	143	0	147.91ms
utstudentforum.azurewebsites.net/../search-iconB.png
Portland, US (Amazon)	Auto generated scenario	143	0	147.91ms
utstudentforum.azurewebsites.net/../logo.png
Aggregated (World)	Auto generated scenario	144	0	590.36ms
utstudentforum.azurewebsites.net/../style.css?v=1.1
Portland, US (Amazon)	Auto generated scenario	144	0	591.27ms
utstudentforum.azurewebsites.net/../search-icon.png
Aggregated (World)	Auto generated scenario	143	0	149.56ms
utstudentforum.azurewebsites.net
Portland, US (Amazon)	Auto generated scenario	144	0	346.41ms
utstudentforum.azurewebsites.net/../logo.png
Portland, US (Amazon)	Auto generated scenario	144	0	590.36ms
utstudentforum.azurewebsites.net/../script_for_all_pages.js
Aggregated (World)	Auto generated scenario	144	0	297.4ms
utstudentforum.azurewebsites.net/../facebook.js
Aggregated (World)	Auto generated scenario	144	0	299.27ms
utstudentforum.azurewebsites.net/../search-icon.png
Portland, US (Amazon)	Auto generated scenario	143	0	149.56ms
utstudentforum.azurewebsites.net/../style.css?v=1.1
Aggregated (World)	Auto generated scenario	144	0	591.27ms
Ülalolevalt lingilt, kui vahetada "URLs" tabile, siis näeb, milliseid veebilehe ressursse on test proovinud laadida. 