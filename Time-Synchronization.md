
Time Synchronization(Vremenska Sihronizacija) ima za cilj da uskladi nezacvisne časovnike u mreži. Razlog tome jeste iako su u početku tajmeri tačno podešeni i usklađeni oni s vremenom odklizavju jedan od drugog. U inet paketu su data dva eksperimenta koja prikazuju vremensku sihronizaciju, a to su: Clock Drift i Using gPTP.

# Clock Drift(Odstupanje časovnika)
U ovom eksperimentu cilj je da prikaže problem odstupanja časovnika, te mehanizmi kojei periodično podešavaju časovnike u mreži kako bi ostali dovoljno uskljđeni međusobno.
na sledećoj slici dat je primjer TSN mreže na koju će se primjenjivati različite konfiguracije i reziltati tih eksperimenata će biti prikazani u nastavku. Na sledećoj slici dat je prikaz TSN mreže na kojoj se primjenjuju konfiguracije za vremensko odstupanje.

<img width="672" height="424" alt="Image" src="https://github.com/user-attachments/assets/0ec1a956-3bc2-4e65-86a4-56a2fe73d056" />

##  NoClockDrift
 Mrežni čvorovi nemaju časovnike, već su sinhronizovani vremenom simulacije. Pošto mreža nema časovnike, konfiguracija je prazna.

## ConstantClockDrift
 Mrežni čvorovi imaju časovnike sa konstantnim odstupanjem, pa se njihovo vrijeme vremenom razilazi(časovnici odklizuju jedan od drugog). Na narednoj slici prikazan je grafik razlike u vremenu tri časovnika koji imaju različite stope odstupanja. Vidomo sa datog grafa da imao iste rezultate,tj. da nam source2 kasni, a source1 prednjači u odnosu na switch1.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/b4e00d9b-5095-46ae-bef7-21e098e39dd1" />

## ConstantClockDriftOutOfBandSync
Časovnici imaju konstantno odstupanje, kao u prethodnoj konfiguraciji, ali su sinhronizovani out-of-band mehanizmom. Specificirana je mala nasumična greška vremena za sihronizaciju tako da časvnici neće biti savršeno osklađeni. Na narednoj slici prikazane su razlike u vremenu(zumirano), sa slike vidimo da switch1 ima konstantnu stopu odstupanja u odnosu na vrijeme simulacije, na početku simulacije časovnici imaju različitu stopu odstupanja, nakon prvog događaja sihronizacije, svi časovnici će imati istu stopu odstupanja kao časovnik switch1.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/f3173ce2-70aa-4a6b-b26f-339a407ff9d5" />

## RandomClockDrift
 Časovnici imaju periodično promjenljivo nasumično odstupanje,koje periodično mijenja odstupanje pomoću procesa nasumičnog hoda. Interval promjene stope odstupanja je postavljen da bude konstantan. Na sledećoj slici je prkazano razilaženje časovnika tokom vremena.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/1c286adf-7808-4f53-8de9-d8997fc38357" />

## RandomClockDriftOutOfBandSync
Časovnici imaju periodično promjenljivo nasumično odstupanje, a sinhronizovani su metodom out-of-band sinhronizacije. Kao u slučaku konstantnog odstupanja specificirana je mala nasumična greška u sihronizaciji vremena časovnika, aloi bez greške u sihronizaciji stope odstupanja. Na slici isšpod vidimo da je odstupanje časovnika savršeno sihronizovano, stim da se linije razilaze izmedju događaja sohronizacije.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/01391ffe-ee7e-42b7-a275-23fa66d95e58" />

## RandomClockDriftGptpSync
Časovnici imaju periodično promjenljivo nasumično odstupanje(imaju iste stope osdtupanja kao u prethodna dva slučaja), a sinhronizovani su sa master časovnikom uz pomoć gPTP-a(Generic Precision Time Protocol). To je protokol koji mjeri kašnjenje pojedinačnih veza i šalje vrijeme master časovnika kroz mrežu pomoću spanning tree strukture. na narednoj slici vidimo da časovnik switch1 ima periodično promjenjivu nasumičnu stopu odstupanja, dok se ostali časovnici sihronizuji sa njim.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/f7130558-0e2d-4298-82cd-a79c8ceabbef" />

## Accuracy of Synchronization
Ovim eksperimentom cilj je da pokažemo kako se priciznost vremenske sihronizacije moze virtualizovati približavanjem gore prikazanih grafova vremena časovnika. Kada su časovnici sihtonizovani, razlike u stopi odstupanja  se također kompenzuju podešavanjem kompenzacije osciltora u časovnika, jer oscilatori direktno utiču na vrijeme i rad časovnika. Sihronizacija utiče na to da se stope odstupanja bliže jedna drugoj, ali je i dalje primjetno promjena stope ostupanja izmedju događaja sihronizacije, zbog procesa nasumičnog hoda. Ovo se može vidjeti sa slici ispod.

<img width="714" height="265" alt="Image" src="https://github.com/user-attachments/assets/45a5ba40-2505-4dce-9a52-c0907031f607" />

## Effects of Clock Drift on End-to-end Delay

Ovo poglavlje ima za cilj da pokaže koliko odstupanje časovnika može imati značajan uticaj na rad mreže.U slučajeve out-of-band sinhronizacije, kada nema odstupanja časovnika, generisanje paketa je savršeno usklađeno u vremenu sa rasporedom portova, tako da paketi uvijek nalaze portove otvorene. Kašnjenje od kraja do kraja je konstantno, jer proizlazi samo iz vremena prenosa (bez kašnjenja u redovima zbog zatvorenih portova). Kod gPTP se paketi moraju slati kroz mrežu radi sihronizacije vremena,ove poruke mogu izazvati kašnjenja za pakete iz source1, zbog čega oni čekaju u redu.Na Sljedećoj slici dat je uporedni prikaz out-of-band i gPTP sihronizacije.

<img width="714" height="355" alt="Image" src="https://github.com/user-attachments/assets/dee7ae37-b370-4676-becd-9a85722bbf30" />

U slučajevima kada sihronizacija ne postoji, konstantno odstupanje časovnika značajno utiče na kašnjenje paketa u mreži. Kada se časovnici ne sinhronizuju, mreža ne može garantovati ograničeno end-to-end kašnjenje. Paketni tok iz sporijeg čvora postaje rjeđi, pa paketi ponekad ne čekaju u redu, dok paketni tok iz bržeg čvora postaje gušći i dolazi do akumulacije paketa u redu, što uzrokuje rast kašnjenja. Relativno pomjeranje generisanja paketa i otvaranja portova dovodi do fluktuacija kašnjenja, sa opadajućim, horizontalnim i rastućim dijelovima krive. Ovaj primjer jasno pokazuje da je sinhronizacija časovnika kritična za TSN mreže, jer čak i predvidivi konstantno odstupanje može značajno uticati na performanse, a nasumičnog odstupanja dodatno povećava nepredvidivost kašnjenja. Ovo je prikazano na sledećoj slici.

<img width="714" height="355" alt="Image" src="https://github.com/user-attachments/assets/ce45bd39-df15-4d92-bccf-b98b2ff2c806" />






