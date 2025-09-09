
Time Synchronization(Vremenska Sihronizacija) ima za cilj da uskladi nezavisne časovnike u mreži. Razlog tome, iako su u početku tajmeri tačno podešeni i usklađeni oni s vremenom odklizuju jedan od drugog. U **inet** paketu su data dva eksperimenta koja prikazuju vremensku sihronizaciju, a to su: Clock Drift i Using gPTP. U inet projektu ovi ekperimenti se mogu pronaći na sledećoj putanji: ``` inet/showcases/tsn/timesynchronization/ ```.

# Clock Drift(Odstupanje časovnika)
U ovom eksperimentu cilj prikazati problem odstupanja časovnika, te mehanizme koji periodično podešavaju časovnike u mreži kako bi ostali dovoljno uskljđeni međusobno.
Na sledećoj slici dat je primjer TSN mreže na koju će se primjenjivati različite konfiguracije i rezultati tih eksperimenata će biti prikazani u nastavku. Na sledećoj slici dat je prikaz TSN mreže na kojoj se primjenjuju konfiguracije za vremensko odstupanje.

<img width="672" height="424" alt="Image" src="https://github.com/user-attachments/assets/0ec1a956-3bc2-4e65-86a4-56a2fe73d056" />

##  NoClockDrift
 Mrežni čvorovi nemaju časovnike, već su sinhronizovani vremenom simulacije. Pošto mreža nema časovnike, konfiguracija je prazna.

## ConstantClockDrift
 Mrežni čvorovi imaju časovnike sa konstantnim odstupanjem, pa se njihovo vrijeme vremenom razilazi(časovnici odklizuju jedan od drugog). Na narednoj slici prikazan je grafik razlike u vremenu tri časovnika koji imaju različite stope odstupanja. Vidimo sa datog grafa da nam source2 kasni, a source1 prednjači u odnosu na switch1.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/b4e00d9b-5095-46ae-bef7-21e098e39dd1" />

## ConstantClockDriftOutOfBandSync
Časovnici imaju konstantno odstupanje, kao u prethodnoj konfiguraciji, ali su sinhronizovani out-of-band mehanizmom. Specificirana je mala nasumična greška vremena za sihronizaciju tako da časovnici neće biti savršeno usklađeni. Na narednoj slici prikazane su razlike u vremenu(zumirano), sa slike vidimo da switch1 ima konstantnu stopu odstupanja u odnosu na vrijeme simulacije, na početku simulacije časovnici imaju različitu stopu odstupanja, nakon prvog događaja sihronizacije, svi časovnici će imati istu stopu odstupanja kao časovnik switch1.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/f3173ce2-70aa-4a6b-b26f-339a407ff9d5" />

## RandomClockDrift
 Časovnici imaju periodično promjenljivo nasumično odstupanje,koje periodično mijenja odstupanje pomoću procesa nasumičnog hoda. Interval promjene stope odstupanja je postavljen da bude konstantan. Na sledećoj slici je prikazano razilaženje časovnika tokom vremena.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/1c286adf-7808-4f53-8de9-d8997fc38357" />

## RandomClockDriftOutOfBandSync
Časovnici imaju periodično promjenljivo nasumično odstupanje, a sinhronizovani su metodom out-of-band sinhronizacije. Kao u slučaju konstantnog odstupanja specificirana je mala nasumična greška u sihronizaciji vremena časovnika, ali bez greške u sihronizaciji stope odstupanja. Na slici ispod vidimo da je odstupanje časovnika savršeno sihronizovano, s tim da se linije razilaze izmedju događaja sihronizacije.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/01391ffe-ee7e-42b7-a275-23fa66d95e58" />

## RandomClockDriftGptpSync
Časovnici imaju periodično promjenjivo nasumično odstupanje(imaju iste stope odstupanja kao u prethodna dva slučaja), a sinhronizovani su sa master časovnikom uz pomoć gPTP-a(Generalized Precision Time Protocol). To je protokol koji mjeri kašnjenje pojedinačnih veza i šalje vrijeme master časovnika kroz mrežu pomoću spanning tree strukture. Na narednoj slici vidimo da časovnik switch1 ima periodično promjenjivu nasumičnu stopu odstupanja, dok se ostali časovnici sihronizuji sa njim.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/f7130558-0e2d-4298-82cd-a79c8ceabbef" />

## Accuracy of Synchronization
Ovim eksperimentom cilj je da pokažemo kako se preciznost vremenske sihronizacije može virtualizovati približavanjem gore prikazanih grafova vremena časovnika. Kada su časovnici sihronizovani, razlike u stopi odstupanja se također kompenzuju podešavanjem kompenzacije osciltora u časovnika, jer oscilatori direktno utiču na vrijeme i rad časovnika. Sihronizacija utiče na to da se stope odstupanja bliže jedna drugoj, ali je i dalje primjetno promjena stope odstupanja izmedju događaja sihronizacije, zbog procesa nasumičnog hoda. Ovo se može vidjeti sa slici ispod.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/45a5ba40-2505-4dce-9a52-c0907031f607" />

## Effects of Clock Drift on End-to-end Delay

Ovo poglavlje ima za cilj da pokaže koliko odstupanje časovnika može imati značajan uticaj na rad mreže.U slučajeve out-of-band sihronizacije, kada nema odstupanja časovnika, generisanje paketa je savršeno usklađeno u vremenu sa rasporedom portova, tako da paketi uvijek nalaze portove otvorene. Kašnjenje od kraja do kraja(end-to-end) je konstantno, jer proizlazi samo iz vremena prenosa (bez kašnjenja u redovima zbog zatvorenih portova). Kod gPTP se paketi moraju slati kroz mrežu radi sihronizacije vremena,ove poruke mogu izazvati kašnjenja za pakete iz source1, zbog čega oni čekaju u redu.Na sledećoj slici dat je uporedni prikaz out-of-band i gPTP sihronizacije.

<img width="714" height="255" alt="Image" src="https://github.com/user-attachments/assets/dee7ae37-b370-4676-becd-9a85722bbf30" />

U slučajevima kada sihronizacija ne postoji, konstantno odstupanje časovnika značajno utiče na kašnjenje paketa u mreži. Kada se časovnici ne sihronizuju, mreža ne može garantovati ograničeno end-to-end kašnjenje. Paketni tok iz sporijeg čvora postaje rjeđi, pa paketi ponekad ne čekaju u redu, dok paketni tok iz bržeg čvora postaje gušći i dolazi do akumulacije paketa u redu, što uzrokuje rast kašnjenja. Relativno pomjeranje generisanja paketa i otvaranja portova dovodi do fluktuacija kašnjenja, sa opadajućim, horizontalnim i rastućim dijelovima krive. Ovaj primjer jasno pokazuje da je sinhronizacija časovnika kritična za TSN mreže, jer čak i predvidivo konstantno odstupanje može značajno uticati na performanse, a kod nasumičnog odstupanja dodatno povećava nepredvidivost kašnjenja. Ovo je prikazano na sledećoj slici.

<img width="714" height="255" alt="Image" src="https://github.com/user-attachments/assets/ce45bd39-df15-4d92-bccf-b98b2ff2c806" />

# Using gPTP

Cilj ovoga eksperimenta je da se pokaže kako se sihronizuju časovnici u mreži korištenjem gPTP protokla.U okviru gPTP protokola, vrijeme koje mjere časovnici na više uređaja se sinhronizuje sa master časovnoikom unutar jednog gPTP vremenskog domena. Mreža može imati više gPTP vremenskih domena, tj. čvorovi mogu sinhronizovati više časovnika sa više master časovnika radi redundanse (npr. ako jedan master Časovnik otkaže ili postane nedostupan zbog prekida veze, čvorovi i dalje mogu imati sinhronizovano vrijeme). Svaki vremenski domen sadrži jedan master časovnik i proizvoljan broj slave časovnika. Protokol sinhronizuje slave časovnike sa časovnikom master uredjaja slanjem sync poruka od master čvorova ka slave čvorovima.

## One Master Clock

U ovoj konfiguraciji topologija mreže je stablo koje se sastoji iz master čvora koje je preko tsnSwitch-a povezano sa dvije krajnje stanice prikazano na slici ispod.

<img width="294" height="392" alt="Image" src="https://github.com/user-attachments/assets/c3c053a1-f411-47e7-988f-f7cef9e2ceb0" />

Na narednoj slici prikazano je odstupanje svih časovnika, tako što je prikazana razlika u vremenu časovnika u odnosu na simulacijono vrijeme,te vidimo da razlika raste za glavni časovnik, dok svi ostali pomoćni časovnici periodično sihronizuju sa glavnim.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/3989612a-2033-4408-a7b7-0aad0968f5f3" />  

## Primary and Hot-Standby Master Clocks

U ovom eksperimentu topologija stabla mreže je dotatno proširena i prikazana na narednoj slici.Mreža sadrži jedan primarni glavni časovnik i jedan rezervni (hot-standby) glavni časovnik. Oba glavna Časovnika imaju sopstvene domene za sinhronizaciju vremena. Svi switch-evi i uređaji posjeduju po dva časovnika, pri čemu se svaki od njih sinhronizuje posebno sa jednim od glavnih časovnika. Jedina veza između ova dva vremenska domena nalazi se u rezervnom(sekundarnom) glavnom časovniku, koji je takođe sinhronizovan sa primarnim glavnim časovnikom. Ova veza u suštini dovodi do potpune sinhronizacije oba vremenska domena i omogućava neprimjetno preuzimanje u slučaju otkaza primarnog glavnog časovnika. 

<img width="679" height="369" alt="Image" src="https://github.com/user-attachments/assets/e90440b2-8aae-4c65-a392-ad08ccd4b885" />

U nastavku ćemo prikazati grfikon odstupanja dva glavna časovnika i vremena simulacije, 

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/f9c20357-bde8-41d1-91c4-4f7bed6e8813" />

te odstupanje časovnika u vremenskom domenu 0(primarni glavni časovnik).
<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/aa04d375-3f97-4bc8-80a2-96b706899aa6" />

Odstupanje časovnika za domen 1 nećemo prikazivati ali očekivano imamo da rezervni glavni časovnik odstupa od primarnog glavnog časovnika.

## Two Master Clocks Exploiting Network Redundancy

U ovom primjeru topologija mreže je prsten i prikazana je na slici ispod. Primarni glavni časovnik i rezervni glavni časovnik imaju po dva odvojena vremenska domena. Jedan vremenski domen koristi smjer kazaljke na satu, a drugi suprotni smjer u prstenastoj topologiji kako bi se vrijeme časovnika distribuiralo kroz mrežu. Ovaj pristup obezbjeđuje zaštitu od kvara primarnog glavnog čvora i od kvara jedne veze u prstenu, jer se svi switch-evi mogu dostići u oba smjera putem jednog od vremenskih domena oba glavna časovnika.

<img width="887" height="544" alt="Image" src="https://github.com/user-attachments/assets/3e27aeed-1009-4286-91b5-9b7e2a81705b" />

Redundancija sinhronizacije vremena u prstenastoj topologiji se postiže korištenjem primarnog i rezervnog glavnog časovnika, pri čemu svaki časovnik ima po dva vremenska domena koji distribuiraju vrijeme u oba smjera prstena. Switch-evi i uređaji imaju po četiri domena i sinhronizuju svoje časovnike sa oba glavna časovnika. Ovaj pristup omogućava neprekidnu sinhronizaciju čak i u slučaju otkaza primarnog čvora ili prekida veze u prstenu. Na sledećoj slici prikazan je graf odstupanja glavnih časvnika u mreži gdje vidimo da se časovnici rezervnog glavnog čvora periodično sihronizuju sa vremenom primarnog glavnog čvora.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/92e45d25-eb27-4411-9498-8bd781a04ab5" />

Na sledećoj slici prikazan je graf odstupanja časovnika u domenu 0, kao što možemo vidjeti svi časovnici se sihronizuju sa primarnim glavnim časovnikom. Offset-i vrijednosti vremena su između domena, pa se sihronizuju u isto vrijeme.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/cbf3036f-3ca0-4719-92a0-ba4d2fc3f781" />

Za ostale domene dobijaju se slični rezultati kao na sajtu, pa ih nećemo prikazivati.














 






