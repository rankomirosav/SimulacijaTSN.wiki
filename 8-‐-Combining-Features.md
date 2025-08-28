
Kombinovanje karakteristika ima za cilj da pokaže da karakteristika TSN mreža nisu nezavisne, već da utiču jedan na drugu. Kroz sledeće primjere ćemo pokazati kako se mogu kombinovati različite karakteristike TSN mreže. Primjere je moguće pronaći u **inet** projektu na sledećoj putanji: ``` inet/showcases/tsn/combiningfeatures/ ```.


# Effects of Time Synchronization on Time-Aware Shaping

U ovom primjeru cilj je pokazati kako sihronizacija vremena utiče na kašnjenja end-to-end u mreži koja koristi vremenski uobličivač saobraćaja.

Za ovaj primjer koristićemo istu mrežu kao u primjeru gPTP, te je na narednoj slici dat prikaz mreže. 

<img width="1134" height="695" alt="Image" src="https://github.com/user-attachments/assets/e97e17c5-b1a3-4097-be7a-9c277cc5594b" />

U eksperimentu mreža koristi vremenski uobličavač saobraćaja i netačne lokalne časovnike u svakom mrežnom čvoru. Vremenski uobličavač saobraćaja za svoj ispravan rad zahtjeva sihronizovano vrijeme između čvorova, pa zbog toga koristimo i gPTP za vremensku sihronizaciju. Ovo će dovesti do end-to-end kašnjenja, te ćemo ispitivati kako kvar i oporavak u vremenskoj sihronizaciji utiču na kašnjenje.

Da bi smo bolje pokazali uticaj vremenske sihonizacije i vremenskog uobličavača saobraćaja proćićemo kroz tri slučaja: Normal operation(vremenska sinhronizacija funkcioniše i kašnjenje je konstantno), Link Failure of Master Clock(glavni sat se isključuje iz mreže i vrijeme više nije sinhronizovano) i Failover to Hot-Standby Clock(glavni sat se isključuje iz mreže, ali se vremenska sinhronizacija može nastaviti jer mrežni čvorovi prelaze na sekundarni glavni sat).
Saobraćaj u mreži sastoji se od UDP paketa koji se šalju između tsnDevice1 i tsnDevice4, kao i gPTP poruka koje šalju svi čvorovi.

## Normal Operation

u ovom primjeru vremenska sihroinizacija funkcijoniše ispravno. Na sledećem dijagramu dat je prikaz odstupanja časovnika u gPTP vrenenskom domenu 0, svi čvorovi u mreži održavaju svoje vrijeme prema ovom vremenskom domenu. Vidimo da switch-evi i slave čvorovi periodično sihronizuju svoje vrijeme sa primarnim glavnim čvorom. Dati rezultati se razlikuju od onih sa sajta.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/f1357392-2478-4d4a-93b6-db4f031862d2" />

Na sledećem dijagramu dat je prikaz odstupanja časovnika za gPTP vremenski domen 2, gdje informacije o vremenu potiču iz rezervnog(sekundarnog) glavnog časovnika, vidimo da se svi čvorovi sihronizuju sa rezervnim glavnim časovnikom dok se on pak sihronizuje sa primarnim glavnim časovnikom.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/05abdc89-4cb3-4e4d-a5fa-d24827b312c2" />

Sledeći dijagram prikazuje end-to-end kašnjenje za aplikativni saobraćaj.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/966beff5-0219-42c1-9b6d-6c44a6d148e5" />


## Link Failure of Master Clock

U ovom primjeru prikazaće se kako nakon dvije sekunde simulacije primarni glavni časovnik će da otkaže zbog kvara veze, te nakon toga aktivni časovnici u mreži počeće da ostupaju jedni od drugih.

Na narednoj slici dat je prikaz dijagram odstupanje časovnika za gPTP vremenski domen 0, vidimo za razliku od primjera sa sajta ovde kao da se nije desilo odkazvanje linka časovnika iako se to moglo potvrditi u simulaciji.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/45aa0bb7-0741-4785-b607-3633fbfdd072" />

Naredni dijagram prikazuje odstupanje časovnika u vremenskom domenu 2, tj u vremenskom domenu rezervnog glavnog časovnika, vidimo da časovnici u ovom  domenu nastavlja da budu sihonizovani. Iz priloženih rezultata se da zaključiti da nije došlo do otkazivaja linka primarnog glavnog časovnika. Trebalo bi da kada se primarni glavni časovnik odkači sa mreže, da rezerni glavni čvor nemože više da se sihronizuje sa njim, te da njegov časovnik odstupa od primarnog.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/3121921c-1d7f-4ae6-a050-156fdd692b45" /> 

Na sledećem dijagramu je prikazano kašnjenje. Vidimo da je kašnjenje isto kao u prvom slučaju, a trebalo bi da naglo poraste kada časovnici pređu odeđenu vrijednost i ne bi trebali imati stalno nisko kašnjenje.

<img width="728" height="255" alt="Image" src="https://github.com/user-attachments/assets/33c963ba-53a0-49c3-b8e2-91e2c54ff104" />

## Failover to Hot-Standby Clock

Cilj ovog primjera je da se primarni glavni časovnik isključi, kao u prethodnom primjeru, ali uz to da prebacimo da aktivni Časovnik u svakom čvoru je onaj koji se sihronizuje sa rezervnim glavnim časovnikom. Na ovaj način vremenska sihronizacija se nastavlja, a pritom razlika između satova u mreži ostaje ispod traženog ograničenja.

Na sledećem dijagramu dat je prikaz odstupanja časovnika u domenu 0, vidimo da se ni u ovom primjeru nije desilo odstupanje primarnog glavnog časovnika, te su rezultati slični onima kao u prvom primjeru.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/ce443596-018e-4e2a-9d2d-659f7a924c43" />

Na sledećem dijagramu dat je prikaz odstupanja časovnika u domenu 2, tj.  u vremenskom domenu rezervnog glavnog časovnika. Vidimo da se rezultati dosta razlikuju od očekivanih, zbog istog razloga.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/780efd94-8fed-482f-bb7b-8aaa7d568bbc" />

Sledeći dijagram prikazuje odstupanje aktivnog sata u svim čvorovima, isto zaključujemo da rezultati nisu onakvi kakvi su se očekivali.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/6702d70b-34ce-4a59-b165-302855c664e7" />

Na sledećem dijagramu dat je uporedni prikaz end-to-end kašnjenja za sva tri slučaja.

<img width="728" height="665" alt="Image" src="https://github.com/user-attachments/assets/4fcf6d16-65e3-42ac-bf44-d4bb4d713240" /> 


# Frame Replication with Time-Aware Shaping

Cilj ovoga primjera je da se pokaže kako se može automatski konfigurisati uobličavač zasnovan na vremenu u prisustvu replikacije frejmova.
Na narednoj slici prikazana je mreža na kojoj će se izvoditi eksperiment, a sa sastoji se iz izvora, destinacije i pet switch-eva.

<img width="1134" height="469" alt="Image" src="https://github.com/user-attachments/assets/55e4e7b7-903e-49e7-9efd-5aa10be37d6c" />

Na narednom dijagramu dat je prikaz broja pimljenih i poslatih paketa.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/3f7ba8c4-fb21-40eb-8c25-ad2c5d018211" />

Sledeći dijagram prikazuje omjer primljenih i poslatih paketa.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/6710f33a-4b49-4ec2-ba66-57cf6fde4c7f" />

# In-vehicle Network

Cilj ovog eksperimenta je da pokažemo kombinovane funkcionalnosti Time-Sensitive Networking-a u složenoj mreži unutar vozila. Mreža koristi: time-aware shaping, automatsko raspoređivanje kapija (gate scheduling), odstupanje časovnika (clock drift), sinhronizaciju vremena, credit-based shaping,per-stream filtering i policying, redundanciju tokova, unicast i multicast tokove, zaštitu od prekida veze, preemptiranje frejmova, te cut-through switching. 

Na narednoj slici dat je prikaz mreže koja modelira mrežnu komunikaciju unutar vozila. Mreža se sastoji od nekoliko Ethernet switch-eva povezanih na redudantni način i više krajnjih uređaja na kojima se nalaze aplikacije koje komuniciraju sa drugim uređajima preko više tokova podataka.

<img width="771" height="530" alt="Image" src="https://github.com/user-attachments/assets/05308f13-53de-484e-92b0-a9773bdf0e63" />

Na naredna dva dijagrma ćemo prikazati saobraćaj koji se razmijenio u sličaju standard Ethernet simulacije za pokvarenu kameru na aplikacijonom nivou na dolaznoj i odlaznoj strani.

<img width="728" height="255" alt="Image" src="https://github.com/user-attachments/assets/6d100a0d-2420-4cf1-ae06-9abf967d81d9" />

<img width="728" height="255" alt="Image" src="https://github.com/user-attachments/assets/f804007e-9ae5-4520-9d71-cfcb47bee80f" />

Za slučaj TSN simulacije prikazaćemo na narednim dijagrmima vremensku sihronizaciju u slučaju manualne i automatske konfiguracije.

Na narednom dijagramu je prikazana vremenska sihronizacija za manualnu konfiguraciju.

<img width="728" height="255" alt="Image" src="https://github.com/user-attachments/assets/3e9a59f7-89ef-4cb5-9b69-36f303f797a0" />

Na narednom dijagramu je prikazana vremenska sihronizacija za automatsku konfiguraciju.

<img width="728" height="255" alt="Image" src="https://github.com/user-attachments/assets/213edeb1-4d11-4abc-8831-98df6f6902a9" />































 





