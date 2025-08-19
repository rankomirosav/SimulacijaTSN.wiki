
Time Synchronization(Vremenska Sihronizacija) ima za cilj da uskladi nezacvisne časovnike u mreži. Razlog tome jeste iako su u početku tajmeri tačno podešeni i usklađeni oni s vremenom odklizavju jedan od drugog. U inet paketu su data dva eksperimenta koja prikazuju vremensku sihronizaciju, a to su: Clock Drift i Using gPTP.

# Clock Drift(Odstupanje časovnika)
U ovom eksperimentu cilj je da prikaže problem odstupanja časovnika, te mehanizmi kojei periodično podešavaju časovnike u mreži kako bi ostali dovoljno uskljđeni međusobno.
na sledećoj slici dat je primjer TSN mreže na koju će se primjenjivati različite konfiguracije i reziltati tih eksperimenata će biti prikazani u nastavku.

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
Časovnici imaju periodično promjenljivo nasumično odstupanje, a sinhronizovani su metodom izvan opsega (bez pravog protokola)

## RandomClockDriftGptpSync
Časovnici imaju periodično promjenljivo nasumično odstupanje, a sinhronizovani su pomoću gPTP-a









