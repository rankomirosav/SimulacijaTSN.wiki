
Cilj eksperimenta sa raspoređivanjem i uobličavanjem saobraćaja je postizanje ograničene niske latencije i nultog gubitka zbog zagušenja. Odlike o raspoređivanju i uoblučavanju sobraćaja koriste različite metode, te ćemo za ovu temu proći kroz par narednih ekperimenata vezanih za ovu oblast koji se nalaze u inet prijektu na putanji: ```inet/showcases/tsn/trafficshaping/```.

# Time-Aware Shaping

Uobličivač sobraćaja zasnovan na vremenu ima za cilji da poboljša preformanse vremenskih kritičnih aplikacija u Ethernet mreži, te da obezbijedi ograničenu latencijeu za vremenski kritične okvire. Uobličavač zasnovan na vremenu (TAS), koriste šemu Time-division multiple access (TDMA) za slanje tokova saobraćaja različitih prioriteta u njima dodijeljenim vremenskim prozorima za prenos. Na ovaj način kašnjenje postaje ograničeno, jer okviri nižeg prioriteta ne mogu zadržavati one višeg prioriteta.

Mrežna topologija je sastavljana iz tri čvora(prikazano na slici ispod), klijenta i servera,te switch-a koji ih povezuje i iznad kojeg se može vidjeti vizuelno stanje raspoređivanje video i best effort saobraćaja.

<img width="769" height="225" alt="Image" src="https://github.com/user-attachments/assets/e76031ef-03c8-4c53-9d84-82966a760998" />

Klijent je konfigurisan da šalje saobraćaj ka serveru i pritom uobličavamo sobraćaj zasnovano na vremenu u switch-u. Prvo se best effort i video paketi šalju do switch-a, a zatim od switch-a dalje prema serveru u zavisnosti od toga kako je koja kapija otvorena za slanje.Na slećoj slici prikazan je dijagram brzine prenosa video i best effort tokova, mjerenu na aplikaciji klijenta i kao dolazni saobraćaj u uoblikovaču saobraćaja.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/a4b01de1-56c8-43a6-a564-6ded60c47e3d" /> 










 