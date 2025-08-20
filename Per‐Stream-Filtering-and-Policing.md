
Mehanizam za nadzor i filtriranje tokova obezbjeđuje zaštitu od od kršenja propusnog opsega, neispravnog uređaja itd. To je mehanizam koji otklanje okvire koji sadrže neki tip greške i na taj način obezbijeđuje zadržavanje geške, tj. srpriječava njeno propagiranje dalje kroz mrežu. U nastavnu ćemo odraditi tri primjera za nadzor i filtriranje tokova.
Svi primjeri nalaze se u inet projektu na putanji: ```inet/showcases/tsn/streamfiltering```, savjet je da se folderi od svakog primjera za ovaj eksperiment prekopiraju u novi projekati i tu pokrenu. Ako se radi na ovaj načim biće još samo potrebno da se promjene nazivi paketa u **.ned** fajlovima i to samo u slučaju ako se i oni prekopiravaju.

# Token Bucket based Policing

Cilj ovog primjera jeste da demonstriramo mehanizam za nadzor korištenjem ulančane **tocken bucket** mehanizme, a to nam omogućava određivanje zagarantovanih brzina prenosa i burst size. Tomologija mreže prikazana je slici ispod i sastoji se iz klijenta i srvera koji su povezani preko switcha.

<img width="472" height="175" alt="Image" src="https://github.com/user-attachments/assets/ca72426c-84c2-4ca3-bf14-348833dbb742" />

Eksperiment če se raditi tako da imamo dva toka sa dvije različite klase saobraćaja: best effort i video. Prvi dijagram koji ćemo prikazati jeste prikaz brzine prenosa odlaznog saobraćaja na aplikativnom nivou kod klijenta. Možemo primjetiti da brzina prenosa varira za obe klase tokom vremena koristeći sinusoidalni interval paketa.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/484b3fce-f867-4d5e-9c66-134bc4749854" />

Sledeća slika prikazuje dijagram rada filtera po tokuza klasu saobraćaja best effort, gdje imamo da je odlazna brzina prenosa jedanaka zbiru brzina prenosa dolaznih i odbačenih paketa.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/22bdb230-58ec-4c40-8b70-9200ffdd5d3f" />

Sledeći dijagram prikazuje isto što i prethodni ali samo za video klasu saobraćaja.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/4cfcf217-ac7d-4739-8050-b50e984b0ad6" />

Sledići dijagram pokazuje broj tokena za u tocken bucket za oba toka. vidimo da se broj tokena brzo mijenja kako paketi prolaze kroz njega.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/ecd4843b-d205-40c0-93d1-a1eb8e402453" />

Na narednoj slici prikazana je brzina prenosa dolaznog saobraćaja na aplikativnom noivou kod servera. Vidimo da je brzina niza nego što je to bio slučaj kod odlaznog saobraćaja odgovarajućeg filtera u toku(kod klijenta).

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/7238e0e5-7435-472a-aca2-91e950642fb6" />








