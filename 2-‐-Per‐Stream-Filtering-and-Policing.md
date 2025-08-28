
Mehanizam za nadzor i filtriranje tokova obezbjeđuje zaštitu od od kršenja propusnog opsega, neispravnog uređaja itd. To je mehanizam koji otklanja okvire koji sadrže neki tip greške i na taj način obezbijeđuje zadržavanje geške, tj. spriječava njeno propagiranje dalje kroz mrežu. U nastavku ćemo odraditi tri primjera za nadzor i filtriranje tokova.
Svi primjeri nalaze se u inet projektu na putanji: ```inet/showcases/tsn/streamfiltering```, savjet je da se folderi od svakog primjera za ovaj eksperiment kao i za svaki drugi ekspeiment prekopiraju u novi projekati i tu pokrenu. Ako se radi na ovaj način biće još samo potrebno da se promjene nazivi paketa u **.ned** fajlovima i to samo u slučaju ako se i oni prekopiraju.

# Token Bucket based Policing

Cilj ovog primjera jeste da demonstriramo mehanizam za nadzor korištenjem ulančani **tocken bucket** mehanizama, a to nam omogućava određivanje zagarantovanih brzina prenosa i burst size. Topologija mreže prikazana je slici ispod i sastoji se iz klijenta i servera koji su povezani preko switch-a.

<img width="472" height="175" alt="Image" src="https://github.com/user-attachments/assets/ca72426c-84c2-4ca3-bf14-348833dbb742" />

Eksperiment će se raditi tako da imamo dva toka sa dvije različite klase saobraćaja: best effort i video. Prvi dijagram koji ćemo prikazati, jeste prikaz brzine prenosa odlaznog saobraćaja na aplikativnom nivou kod klijenta. Možemo primjetiti da brzina prenosa varira za obe klase tokom vremena koristeći sinusoidalni interval paketa.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/484b3fce-f867-4d5e-9c66-134bc4749854" />

Sledeća slika prikazuje dijagram rada filtera po toku za klasu saobraćaja best effort, gdje imamo da je odlazna brzina prenosa jedanaka zbiru brzina prenosa dolaznih i odbačenih paketa.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/22bdb230-58ec-4c40-8b70-9200ffdd5d3f" />

Sledeći dijagram prikazuje isto što i prethodni ali samo za video klasu saobraćaja.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/4cfcf217-ac7d-4739-8050-b50e984b0ad6" />

Sledići dijagram pokazuje broj tokena za u tocken bucket za oba toka. Vidimo da se broj tokena brzo mijenja kako paketi prolaze kroz njega.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/ecd4843b-d205-40c0-93d1-a1eb8e402453" />

Na narednoj slici prikazana je brzina prenosa dolaznog saobraćaja na aplikativnom nivou kod servera. Vidimo da je brzina niža, nego što je to bio slučaj kod odlaznog saobraćaja odgovarajućeg filtera u toku(kod klijenta).

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/7238e0e5-7435-472a-aca2-91e950642fb6" />


# Statistical Policing

U ovoj konfiguraciji koristimo mjerač brzine sa kliznim prozorom u kombinaciji sa statističkim ograničivačem brzine. Prvi mjeri protok sabiranjem bajtova paketa tokom vremenskog prozora, dok drugi odbacuje pakete na probabilistički način upoređujući izmjerenu brzinu prenosa sa maksimalno dozvoljenom brzinom. Na narednim slikama dati je grafički prikaz dobijenih reziltata, rezultati su slični onima u prvom primjeru.
Rezultati eksperimenta se u maloj mjeri razlikuju od onih sa sajta, skori zanemarivo.Topologija mreže je ista kao u prvom primjer. 

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/4a2e8854-2978-4fa7-9ff6-dff28695d71c" />

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/267a140a-1d09-4936-a6f9-e9dafecc37f2" />

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/2d18c5f0-49a8-4245-92fa-b6733de2cd0c" />

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/21355d18-48f9-447c-b50f-31950f5b49cd" />

#  Peeking Under the Hood

Cilj ovog eksperimenta je pokazati da moduli za fltriranje i nadzor mogu raditi izvan konteksta mrežnog čvora. Takvo nešto može olakšati sastavljanje i provjeru specifičnih složenih ponašanjan filtriranja i nadzora, koje može biti teško replicirati u kompletnoj mreži. U konfiguraciji su direktno povezani moduli za filtriranje po toku sa više izvora paketa. Na sledećoj slici dat je prikaz mreže, koji se izgledom razlikuje od onoga na sajtu,  ali je u suštini isti jer su u konfiguracijonom fajlu definisana tri izvora.

<img width="964" height="282" alt="Image" src="https://github.com/user-attachments/assets/cb6ca5ab-4c45-4af7-acae-af2d4bbc5584" />

Na sledećim slikama dati su grafički prikazi brzina prenosa sve tri klase saobraćaja.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/4457b4fe-1387-41ba-99de-84a34aec5cb3" />

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/f7f3bac5-18f4-4fdb-8f93-18bfdc3d1db8" />

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/9fbb8269-7647-482e-b71c-ba810364d11b" />




