
Cilj eksperimenta sa raspoređivanjem i uobličavanjem saobraćaja je postizanje ograničene niske latencije i nultog gubitka zbog zagušenja. Odlike o raspoređivanju i uoblučavanju sobraćaja koriste različite metode, te ćemo za ovu temu proći kroz par narednih ekperimenata vezanih za ovu oblast koji se nalaze u inet prijektu na putanji: ```inet/showcases/tsn/trafficshaping/```.

# Time-Aware Shaping

Uobličivač sobraćaja zasnovan na vremenu ima za cilji da poboljša preformanse vremenskih kritičnih aplikacija u Ethernet mreži, te da obezbijedi ograničenu latencijeu za vremenski kritične okvire. Uobličavač zasnovan na vremenu (TAS), koriste šemu Time-division multiple access (TDMA) za slanje tokova saobraćaja različitih prioriteta u njima dodijeljenim vremenskim prozorima za prenos. Na ovaj način kašnjenje postaje ograničeno, jer okviri nižeg prioriteta ne mogu zadržavati one višeg prioriteta.

Mrežna topologija je sastavljana iz tri čvora(prikazano na slici ispod), klijenta i servera,te switch-a koji ih povezuje i iznad kojeg se može vidjeti vizuelno stanje raspoređivanje video i best effort saobraćaja.

<img width="769" height="225" alt="Image" src="https://github.com/user-attachments/assets/e76031ef-03c8-4c53-9d84-82966a760998" />

Klijent je konfigurisan da šalje saobraćaj ka serveru i pritom uobličavamo sobraćaj zasnovano na vremenu u switch-u. Prvo se best effort i video paketi šalju do switch-a, a zatim od switch-a dalje prema serveru u zavisnosti od toga kako je koja kapija otvorena za slanje.Na slećoj slici prikazan je dijagram brzine prenosa video i best effort tokova, mjerenu na aplikaciji klijenta i kao dolazni saobraćaj u uoblikovaču saobraćaja.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/a4b01de1-56c8-43a6-a564-6ded60c47e3d" /> 

Brzina prenosa obe kalse saobraćaja varira nasumično, ali je veoma sličana na dva mjeran mjesta. Razlikuje se zbog toga što se dvije kalse saobrćaja šalju prema switch-u izmješane, pa utiču jedna na drugi i zbog toga što što je brzina prenosa istog toka je veća u uobličivaču. Pa čemo iz toga razloga na sledećoj slici prikazati dijagram dolaznog i odlaznog sobrćaja u uobličivaču.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/657da2e7-77de-47fd-a5b8-d082b94a8a52" />

Paketi se šalju od strane klijenta u nasumičnim intervalima. Međutim, switch ih prosleđuje u skladu sa konfigurisanim rasporedom kapija (u prvom ciklusu, 0–4 ms: best effort, 4–6 ms: video, 6–10 ms: zatvoreno). Sledići dijagram prikazuje redove čekanja klasa saobrraćaja u odalznom mrežnom interfejsu switch-a. Vidimo da dužine redova će da rastu jer paketi nisu odbačeni, što je posljedica protokolarnog overhead-a.


<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/7db18ff5-52b1-40bb-84ee-40c646e18ae9" />

Na sledećoj slici je prikaz dijagrama koji prikazuje stanja prenosa i stanja kapija TAS-a.Otvoreni periodi dvije kapije su jedan za drugim, a predajnik je aktivan 60% vremena, za ukupni saobraćaj od 60 Mbps.

<img width="792" height="265" alt="Image" src="https://github.com/user-attachments/assets/68d34527-e1d3-4df9-8c2f-c5e825c55481" />

Na sledećoj slici je  dijagram koji prikazuje veze (za obe klase saobraćaja) između stanja kapija za prenos, stanja prenosa odlaznog mrežnog interfejsa i dužina redova čekanja. Ovaj prikaz je zumiran na početak simulacije, i vidljiva je brza fluktuacija stanja predajnika. Stanje prenosa fluktuira rjeđe na početku jer redovi još nisu puni. Takođe, predajnik nije aktivan tokom cijelog vremena kada su kapije otvorene, jer redovi ostaju bez paketa.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/16b9edc3-10de-45af-a111-355d4267f302" />

Na sledećoj slici je  dijagram koji prikazuje već uobličen saobraćaj, mjeren kao odlazna brzina prenosa iz uobličivača i dolazna brzina prenosa aplikacija na serveru, za obe klase saobraćaja. Vidimo da brzina prenosa je stabilnija nakon oblikovanja, jer uobličivač ograničava brzinu i izravnava saobraćaj tako što višak šalje kasnije. Brzina prenosa opada kada je neuobličeni saobraćaj manji. Takođe, brzina prenosa je veoma slična na oba mjerna mjesta.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/31592cb0-c51f-4f77-9325-d3573deef46b" />
 

# Credit-Based Shaping

Uobličavač zasnovan na kreditu tokova(CBS), je uobličavač kod kojeg se svakom od tokova dodjeljuje kredit koji se inkrementuje ili dekramentuje u zavisnosti od toga koliko se opslužuje saobraćaj koji pripada pojedinom toku. CBS predstavlja elegantno riješenje kojim se spriječava potiskivanje saobraćaja nižeg prioriteta, jer zaustavlja burst prenos okvira tokova sa višim prioritetom. Na narednoj slici je dat prikaz topologije mreže na kojoj će se raditi eksperiment na ovu temu.

<img width="503" height="120" alt="Image" src="https://github.com/user-attachments/assets/d2195b0a-e0e8-4b13-bfb1-b102c39fa0f6" />

Na sledećem dijagramu dat je prikaz brzine prenosa odalznog saobraćaja na aplikativnom nivou kod klijenta. Vidimo da brzina prenosa varira nasumično tokom vremena za obe klase saobraćaja, dok su prosječne vrijednosti ostale iste.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/70cd5135-1c96-489c-b540-b8f33706432c" />

Sledići dijagram prikazuje brzinu prenosa dolaznog saobraćaja u uobličivače saobraćaja. Ova brzina prenosa je mjerena unutar odlaznog mrežnog interfejsa switch-a, vidimo da se dijagaram donekle razlikujeod prethodnog jer je saobraćaj već unurar switch-a i mjeren je na drugačijem sloju protokola.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/dd737ee7-ce14-4561-b260-9431b57e321a" />

Naredni dijagram prkikazuje przinu prenosa već uobličenog sobraćaja. Ova brzina prenosa je još uvijek mjerena unutar odlaznog mrežnog interfejsa switch-a, ali na drugoj lokaciji. Kao što je očigledno, nasumično varirajuća brzina dolaznog saobraćaja ovdje je već transformisana u prilično stabilnu brzinu prenosa.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/e9d7721e-e3ee-40f7-ad00-3db246c91843" />

Na sledećem dijagramu dat je prikaz dužine redova čekanja klasa saobraćaja u odalznom mrežnom interfejsu switch-a. Vidimo da dužine redova rastu tokom vremena jer je brzina dolaznog saobraćaja u uobličivačima veća od brzine odlaznog saobraćaja, a paketi nisu odbačeni.

<img width="726" height="265" alt="Image" src="https://github.com/user-attachments/assets/58ce6907-c634-444e-9ef8-c2adce35d3b2" />

Na sledećoj slici je prikaz dijagrama koji prikazuje stanja prenosa i stanja kapija CBS-a, vidimo da se dosta razlikuje u odnosu na TAS.

<img width="726" height="265" alt="Image" src="https://github.com/user-attachments/assets/f9bdf65b-f02a-4628-a407-806a51a5c10b" />

Sljedeći dijagram prikazuje veze između broja kredita, stanja kapija algoritma za odabir prenosa zasnovanog na kreditima i stanja prenosa odlaznog mrežnog interfejsa za obje klase saobraćaja.

<img width="726" height="265" alt="Image" src="https://github.com/user-attachments/assets/e33d2ef9-0182-4e4b-93cd-d7680514041a" />

Na sledećem dijagramu prikazana je brzina prenosa dolaznog saobraćaja na aplikativni nivo kod servera. Zbog toga što su mjerena vršena na različitim clojevima protokola, imamo da se brzina prenosa razlikuje oda brzine prenosa odlaznog saobraćaja odgovarajućeg uobličivača saobrćaja.

<img width="726" height="265" alt="Image" src="https://github.com/user-attachments/assets/e06a9641-6659-4132-90a0-be60fae9d4e9" />








 