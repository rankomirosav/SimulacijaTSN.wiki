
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
 





 