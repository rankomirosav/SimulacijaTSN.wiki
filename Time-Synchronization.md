
Time Synchronization(Vremenska Sihronizacija) ima za cilj da uskladi nezacvisne časovnike u mreži. Razlog tome jeste iako su u početku tajmeri tačno podešeni i usklađeni oni s vremenom odklizavju jedan od drugog. U inet paketu su data dva eksperimenta koja prikazuju vremensku sihronizaciju, a to su: Clock Drift i Using gPTP.

# Clock Drift(Odstupanje časovnika)
U ovom eksperimentu cilj je da prikaže problem odstupanja časovnika, te mehanizmi kojei periodično podešavaju časovnike u mreži kako bi ostali dovoljno uskljđeni međusobno.
na sledećoj slici dat je primjer TSN mreže na koju će se primjenjivati različite konfiguracije i reziltati tih eksperimenata će biti prikazani u nastavku.

##  NoClockDrift
 Mrežni čvorovi nemaju časovnike, već su sinhronizovani vremenom simulacije. Pošto mreža nema časovnike, konfiguracija je prazna.

## ConstantClockDrift
 Mrežni čvorovi imaju časovnike sa konstantnim odstupanjem, pa se njihovo vrijeme vremenom razilazi(časovnici odklizuju jedan od drugog). Na narednoj slici prikazan je grafik razlike u vremenu. 


## ConstantClockDriftOutOfBandSync
Časovnici imaju konstantno odstupanje, ali su sinhronizovani metodom izvan opsega (bez pravog protokola)

## RandomClockDrift
 Časovnici imaju periodično promjenljivo nasumično odstupanje

## RandomClockDriftOutOfBandSync
Časovnici imaju periodično promjenljivo nasumično odstupanje, a sinhronizovani su metodom izvan opsega (bez pravog protokola)

## RandomClockDriftGptpSync
Časovnici imaju periodično promjenljivo nasumično odstupanje, a sinhronizovani su pomoću gPTP-a









