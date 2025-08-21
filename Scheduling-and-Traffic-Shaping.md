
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

Na sledećem dijagramu prikazana je brzina prenosa dolaznog saobraćaja na aplikativni nivo kod servera. Zbog toga što su mjerena vršena na različitim slojevima protokola, imamo da se brzina prenosa razlikuje od brzine prenosa odlaznog saobraćaja odgovarajućeg uobličivača saobrćaja.

<img width="726" height="265" alt="Image" src="https://github.com/user-attachments/assets/e06a9641-6659-4132-90a0-be60fae9d4e9" />

# Asynchronous Shaping

U ovom eksperimentu cilj je da demonstriramo rad asihronog uobličivača sobraćaja(ATS). Asihroni uobličavač sobraćaja bi trebao da obezbijedi slične preformanse kritičnuih komunikacijakao, kao i TAS ali bez zavisnosti od sihronog vremena o mreži. Dakle, ovaj upobličavač bi trebao da bude pouzdaniji jer će moći da radi ispravno i u situacijama kada lokalno vrijeme uređaja nije u sihronizaciji sa globalnim, mrežnim vremenom.
Mrežna topolaogija je ista kao u prethodnom primjeru za CBS.

U nastavku ćemo prikazati rezultate eksperimenta za ATS. Na narednoj slici je prikaz dijgrama sa brzinom prenosa izlaznog saobraćaja na aplikacijonom nivou kod klijenta. Vidimo da se brzina prenosa nasumiučno mijenja tokom vremena za obe klase saobraćaja, ali su prosječne vrijednosti ostale iste.

<img width="726" height="265" alt="Image" src="https://github.com/user-attachments/assets/8346f56c-fa0b-4e6e-8b81-0713a42c69eb" />

Sledići dijagram prikazuje brzinu prenosa dolaznog saobraćaja u okviru uobličivača saobraćaja. Brzina se mjeri unutar izlaznog mrežnog interfejsa switch-a. Iz razloga što se mjeri na drugačijem nivou protokola i zbog toga što je sobraćaj već u switch-u dijagram se malo razlikuje od prethodnog.

<img width="726" height="265" alt="Image" src="https://github.com/user-attachments/assets/071d055f-eb8a-44da-853d-2f2eae09500d" />

Na sledećem dijagramu je dat prikaz brzine prenosa već uobličenog izlaznog saobraćaja uobličaivača saobraćaja. Vidimo da je nasumičana promjenjiva brzina prenosa ovde već transformisana u poprilično stabilnu brzinu prenosa.

<img width="726" height="265" alt="Image" src="https://github.com/user-attachments/assets/2cdbabb5-6b3f-4288-8c58-dafb9a17ba7f" />

Na sledećem dijagramu je prikaz dužine redova saobraćajnih kalsa u izlaznom mrežnom interfejsu switch-a. Pošto se paketi ne odbacuju i brzina prenosa dolaznog saobraćaja je veća od brzine prenosa odalaznog sobraćaja uobličivača imamo da dužine redova rastu tokom vremena.

<img width="726" height="265" alt="Image" src="https://github.com/user-attachments/assets/f4c3fca4-aee1-4735-bb26-db6061360f4a" />

Sljedeći dijagram prikazuje odnose (za obe klase saobraćaja) između stanja kapija za prenos i stanja prenosa izlaznog mrežnog interfejsa. Vidimo da se ovaj dijagram dosta razlikuje od od onoga sa slajda.

<img width="726" height="265" alt="Image" src="https://github.com/user-attachments/assets/276be3ee-9b68-446c-9104-0efa5a803559" />

Na sledećem dijagramu je prikazana brzina prenosa dolaznog sobraćaja na aplikacijonom nivou kod servera. Kao i dosad vidimo da je brzina prenosa niža nego što je to bio slučaj kod brzine prenosa izlaznog saobrač+ćaja odgovarajućeg uobličivača.

<img width="726" height="265" alt="Image" src="https://github.com/user-attachments/assets/1cbe5916-14c7-4878-9ca6-3f9f8f1ae75f" />

Na sledećoj slici je prikaz dijagrama koji prikazuje stanja prenosa i stanja kapija ATS-a, vidimo da se dosta razlikuje u odnosu na TAS i CBS.

<img width="726" height="265" alt="Image" src="https://github.com/user-attachments/assets/c37a9cc6-aa2e-4dfd-8361-c88518bcdbbc" />

Na sledeća dva dijagram prikazaćemo još dijagram koji pokazuje koliko dugo paketi još moraju ostati u redu prije nego što budu poslani i dijagram koji pokazuje koliko je u datom trenutku dostupno tokena za slanje saobraćaja. Kada se broj tokena poveća – može se poslati više paketa, odnosno kada padne – saobraćaj se usporava ili zaustavlja.

<img width="726" height="255" alt="Image" src="https://github.com/user-attachments/assets/6a1721ea-142e-41ef-b427-29d7444f5d8b" />

<img width="726" height="255" alt="Image" src="https://github.com/user-attachments/assets/f3253ec7-8ebb-4d12-9f9d-992582d02b8a" />


# Mixing Different Shapers

Cilj eksperimenta miksanje ražličitih uobličavača saobrćaja je da pokaže kako različiti uobličivači se koriste na istoj mreži.

Koristi se ista mrežna topologija kao i dosada. Iako nisu dati dijagrami na sajtu koji bi nam poslužili za usporedbu rezultata, u nastavku ćemo prikazati rezultate koje smo dobili pri reprodukovanoj simulaciji.
Na narednom djagrmau je dat prikaz brzine prenosa izlaznog sobraćaja na aplikacijonom nivou koda klijenta. Iako su prosječne vrijdnosti iste, vidimo dase brzina mijenja nasumično tokom vremena.

<img width="726" height="265" alt="Image" src="https://github.com/user-attachments/assets/7316f88d-1739-4838-bf8a-8f96dede248a" />

na sledećem dijagramu data je brzina prenosa odlaznog sobraćaja uobličivača sobraćaja u izlaznom mrežnom interfejsu switch-a. vidimo da se razlikuje od prethodnog dijagrama, zbog mjesta njerenja(drugi nivo protokola) i zbog toga sto je saobraćaj već nalazi u switch-u.

<img width="726" height="265" alt="Image" src="https://github.com/user-attachments/assets/ce680414-1592-4204-9d33-17bb9e95d594" />

Na sledećem dijagramu dat je prikaz brzine prenosa već uobličenog saobraćaja u izlaznom mrežnom interfejsu switch-a. Nasumično promjeniva brzina prenosa dolaznog saobraćaja transformiše se u prilično stabilnu brzinu prenosa izlaznog saobraćaja.
 
<img width="726" height="265" alt="Image" src="https://github.com/user-attachments/assets/7d1cc19b-d725-4f08-b201-49da5ac5c69a" />

Na sledećoj slici je prikaz dijagrama koji prikazuje stanja prenosa i stanja kapija , vidimo da se dosta razlikuje u odnosu na ostale, stim da je stanje prenosa slično kao kod ATS.

<img width="726" height="265" alt="Image" src="https://github.com/user-attachments/assets/7e4e5b60-31de-4f48-9c9c-d2c5c1061923" />

Na sledećem dijagramu dat je prikaz dužine redova uobličivača saobraćaja u izlaznom mrežnom interfejsu switch-a. vidimo da dužine redova rastu tokom vremena zbog  toga što je brzina dolaznog saobrćaja veća od brzine odalznog saobraćaja u uobličivaču.

<img width="726" height="265" alt="Image" src="https://github.com/user-attachments/assets/83e32054-c0c0-4c00-b30a-7cdc8483ef87" />

Sljedeći dijagram prikazuje odnose između broja kredita, stanja vrata algoritma za izbor prenosa zasnovan na kreditima i stanja prenosa izlaznog mrežnog interfejsa za  obe klase saobraćaja( best effort i video).

<img width="726" height="265" alt="Image" src="https://github.com/user-attachments/assets/83e32054-c0c0-4c00-b30a-7cdc8483ef87" />

U narednom dijagramu dat je prikaz brzine prenosa dolaznog sobraćaja na aplikacijonom novou kod servera. Zbog mjeranja na različitim slojevima protokola, imamo da je brzina prenosa nešto manja nego u slučaju izlaznog sobraćaja odgovarajućeg uobličivača.

<img width="726" height="265" alt="Image" src="https://github.com/user-attachments/assets/f17a3867-7e65-45d5-a8cb-278e94dab9f6" />

# Peeking Under the Hood

Cilj ovog eksperimenta je da demonstrira da se moduli za raspoređivanje i uobličavanje saobraćaja mogu koristiti i izvan konteksta mrežnog čvora. Na taj način se može olakšati sastavljanje i verifikacija specifičnih složenih  ponašanje raspređivanje i uobličavanja saobraćaja, koju bi bil teško ponoviti u kompleksnoj mreži.
 
Na sledećoj slici je dat prikaz mreže tri nezavisna izvora paketa koji su povezani na asihroni uobličivač preko multipleksera. U konfiguraciji su definisana sva tri izvora paketa.

<img width="1571" height="314" alt="Image" src="https://github.com/user-attachments/assets/af2a9e62-dedf-43f6-99f6-c3535f477846" />

Na sledećim dijagramima dati su prikazi koliko su dužine redova i koliko je vrijeme čekanja u tim redovima. Iz priloženog vidimo da se dijagrami razlikuju od onih prikazanih na sajtu.

<img width="727" height="265" alt="Image" src="https://github.com/user-attachments/assets/6ea3e4e1-2f19-4a0d-ba03-8ddca681f4b3" />

<img width="721" height="265" alt="Image" src="https://github.com/user-attachments/assets/7d81f984-dc61-4098-bd05-76b848cd0640" />









 






 






 