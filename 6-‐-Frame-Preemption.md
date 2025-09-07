
U ovom eksperimentu je cilj obraditi mehanizam prekidanje okvira, koji omogućava okvirima višeg prioriteta da prekinu prekos okvira nižeg prioriteta. Ovo se radi na sloju kontrole pristupa pedijumu u Ethernet mreži. Suština je spriječit da okviri manje kritičnog saobraćaja blokiraju prenosa kritičnog saobraćaja, to se postiže uvođenjem zaštitnih intervala koji moraju biti dugački onoliko koliko može da bude dugačak jedan fragment blokirajućeg okvira. U TSN aplikacijama, prekidanje okvira može značajno samanjiti latenciju, tako što okvir visokog prioriteta kada postane dostupan za prenos tokom prenosa okvira niskog prioriteta, Ethernet MAC može da prekine prenosa okvira nižeg prioriteta i odmah započne slanje okvira visokog prioriteta. Kada se prenos okvira visokog prioriteta završi, MAC može nastaviti prenos okvira niskog prioriteta od mjesta gdje je prekinut, tako da se okvir niskog prioriteta na kraju pošalje u dva (ili više) fragmenata. U **inet** projektu putanja do ovoj eksperimenta je sledeća: ``` inet/showcases/tsn/framepreemption  ```. 

Na narednoj slici prikazana je mrežna topologija, koja se sastoju iz dva standardna hosta koji su povezani sa 100 Mbps Ethernet vezom, gdje host 1 periodično generiše pakete za host 2.

<img width="610" height="459" alt="Image" src="https://github.com/user-attachments/assets/f82e51f4-6bce-425b-aafe-3d4be65f0736" />

Cilj eksperimenta je da uporedimo end-to-end kašnjenje, pa ćemo pokrenuti simulaciju sa istom dužinom paketa za saobraćaj visokog i niskog prioriteta za tri konfiguracije: FifoQueueing(ne koristi prioritetni red niti preempciju), PriorityQueueing(koristi prioritetni red u Ethernet MAC sloju da bi se smanjilo kašnjenje okvira visokog prioriteta) i  FramePreemption(koristi preempciju za okvire visokog prioriteta radi veoma malog kašnjenja uz zagarantovanu gornju granicu). Dodatno ćemo još demonstrirati upotrebu prioritetnog reda i preempcije sa realističnim saobraćajem, sa dužim i češćim okvirima niskog prioritete i kraćim,rijeđim okvirima visokog prioriteta.

U host1 se nalaze dvije UdpApp aplikacije: jedna generiše pozadinski saobraćaj (niskog prioriteta), a druga saobraćaj visokog prioriteta. UDP aplikacije dodaju VLAN oznake paketima, a Ethernet MAC koristi VLAN ID sadržan u oznakama da klasifikuje saobraćaj na visoki i niski prioritet.

Kada se pokrene simulacija jasno se može vidjeti da u početku host 1 započinje salanje okvira background, tokom tog prenosa u MAC dolazi okvir višeg prioriteta ts. Prekida se slanje background, koje se nastavlja kada se prenese okvir visokog prioriteta.

Na narednoj slici dat je prikaz dijagrama end-to-end kašnjenja za UDP pakete za sva 3 slučaja. Iz priloženog vidimo da u slučaju podrazumjevane konfigiuracije kašnjenje za dvije kategorije saobraćaja je približno isto. Kod prioritetnog reda imao zančajno smanjenje kašnjenja okvira visokog prioriteta, ali imao povećanje kašnjenja pozadinskog saobraćaja u poređenju sa podrazumjevanom konfiguracijom. Preempcija  dodatno samnjuje kašnjenje okvira visokog prioriteta, ali uz blago povećanje kašnjenja za pozadinske okvira. 

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/bd2f2618-1135-4c28-8560-4fb1d609e781" /> 

Razlog za ovakve rezultate je sledeći:

U FifoQueueing konfiguraciji, MAC čuva i pozadinske i okvire visokog prioriteta u istom FIFO redu. Zbog toga je kašnjenje za obje kategorije približno isto.

U PriorityQueueing konfiguraciji, okviri visokog prioriteta imaju vlastiti pod-red u PriorityQueue modulu MAC-a. Kada okvir visokog prioriteta stigne, MAC završi trenutni prenos okvira niskog prioriteta prije početka prenosa okvira visokog prioriteta. Zbog toga visokoprioritetni okviri mogu biti odgođeni, ali ukupno kašnjenje za visokoprioritetne okvire se smanjuje u poređenju sa jednom zajedničkom FIFO queue. Kašnjenje pozadinskih okvira blago raste.

U FramePreemption konfiguraciji, okviri visokog prioriteta imaju svoj red u MAC-u. Kada okvir visokog prioriteta postane dostupan, trenutni prenos pozadinskog okvira se gotovo odmah prekida.


Na narednom dijagramu dat je prikaz end-to-end kašnjenja u slučaju realističnog saobraćaja.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/4fad2c10-8ec9-4026-bf6c-5e6a60c3ff98" />

Zbog bolje vidljivosti na narednom grafiku je dat primjer uvećanog end-to-end kašnjenja.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/4aa1a820-21a4-4a14-b3de-3a701d9346ab" />

Sa datih grafika vidimo da u slučaju realističnog saobraćaja, kašnjenje pozadinskih okvira nije značajno primjenjeno, za slučaj prioritetnog reda ili slučaju preempcije, u odnosu na prethodni slučaj. Kašnjenje okvira visokog prioriteta je značajno smanjeno jer ja saobraćaj različit.

Na narednoj slici je dat prikaz djagrama prosječnog vremena redova čekanja, vidimo da su vremena čekanja približno slična, jedino što se izdvaja jeste vrijeme čekanja za visoko prioritetne okvire konfiguracije visokog pririteta koje je jako malo, zbog toga što okviri visokog prioriteta imaju vlastiti pod-red u modulu MAC-a.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/6df45aa1-b629-411b-ac74-9bcfa2967f0c" />

