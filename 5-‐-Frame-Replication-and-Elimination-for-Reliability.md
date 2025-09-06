
Cilj ovog eksperimenta jeste da pokaže kako replikacija frame-ova(okvira) omogućava otpornost na greška bez potrebe za failover-om(mehanizam ili proces koji omogućava da sistem automatski pređe na rezervni resurs kada primarni resurs zakaže ili prestane da radi), tako što će duplirati okvire i slati ih preko više različitih putanja. Na prijemnoj strani će se eliminisati duplirani okviri bez da se u to uključuju viši slojevi protokola. Naredni primjeri omogućavaju replikaciju frejmova, putanja u **inet** projektu do ovog eksperimenta je sledeća: ``` inet/showcases/tsn/framereplication/ ``` .

# Manual Stream Configuration

U eksperimentu sa ručnom konfiguracijom toka je cilj da se pokaže kako identifikacijom toka, spajanjem toka, kodiranjem i dekodiranjem toka može se postići željena redudancija toka. Na narednos slici prikazana je mrežna topologija koja sadrži jedan izvorni i jedan odredišni čvor, gdje kroz pet switch-eva izvor šalje redudantni tok podataka. U tri switch-a se duplicira tok, u dva se spaja.

<img width="913" height="318" alt="Image" src="https://github.com/user-attachments/assets/cf40ada6-c842-49d1-9235-0e2227bb9b12" />

Na sldećem dijagramu dat je prikaz broja primljenih i poslatih paketa.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/95dd0821-8634-473f-9510-86f36b72880c" />

Da bi smo prikazali dijagram odnosa priljenih i poslatih paketa moramo napraviti neke izmjene u python skripti, a razlog tome je nekompatibilana verzija Pandas metoda. Ukratko narednu liniju koda u skripti:

```
df = df.append({"title": "quotient", "vectime": tout, "vecvalue": vout}, ignore_index=True)

```
treba zamjeniti sa:

``` 
new_row = pd.DataFrame([{"title": "quotient", "vectime": tout, "vecvalue": vout}])
df = pd.concat([df, new_row], ignore_index=True)
```
i pritom naravno dodati na početku skripte:

``` 
import pandas as pd
```
ovo treba ponoviti i za naredna dva eksperimenta.

Na sledećem dijagramu je prikazan odnosa primljenih i poslatih paketa.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/c0d6f7fa-d1b5-474d-a4b9-52a682c6269c" />

# Automatic Multipath Stream Configuration

U eksperimentu cilj je da demonstriramo automacku konfiguraciju redudantnog toka na više putanja od izvora do odredišta. Koristićemo konfigurator koji kao argument prima različite putanje za svaki redudantni tok. Automatski konfigurator postavlja parametre svih komponenti za identifikaciju toka, spajanje tokova, razdvajanje tokova, kodiranje i dekodiranje tokova za sve mrežne čvorove. Prikaz mreže je dat u **.ned** fajlu ovog eksperimenta.

Na sledećem dijagramu dat je prikaz broja primljenih i posaltih paketa.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/c2e7061a-9b0c-4354-bcfe-57fa5d1b5fdb" />

Na sledećem dijagramu dat je prikaz odnosa priljenih i poslatih paketa.
     
<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/97288c20-6386-4e43-b5ae-138c74f6b0a5" />

# Automatic Stream Configuration with Failure Protection

U ovom primjeru je cilj da demonstriramo automatsku konfiguraciju redudantnog toka zasnovanu na zahtjevima za zaštitu od kvara veza i čvorova. Koristićemo drugačiji automatski konfigurator redundantnog toka koji kao argument prima zahtjeve za zaštitu od kvara veza i čvorova za svaki redundantni tok. Da bi nam barem jedan funkcijonalan put ostao, konfigurator će izračunavati različite puteve koje svaki tok mora koristit kako bi bio zaštićen od bilo kojeg navedenog kvara. Mrežna topologija je data u **.ned** fajlu u skolpu ovog eksperimenta.

Na narednom dijagramu dat je prikaz broja posaltih i primljenih paketa.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/6dfb991e-d259-4f8c-bc3d-e15e28730a86" />

Na sledećem dijagramu je prikazan odnosa priljenih i poslatih paketa.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/9dfc6bac-7f16-4b05-a12c-7591d4dd1105" />


# Multicast Streams with Failure Protection

Cilj ovog eksperimenta jeste da demonstriramo primjer multicast tokova. Za to ćemo koristit TSN mrežu switch-eva, kod kojih se šalje multicast tok kroz mrežu od jednod switch-a prema svima ostalim. Topologija mreže za ovaj eksperiment prikazana je na slici ispod.

<img width="728" height="341" alt="Image" src="https://github.com/user-attachments/assets/c753d091-1bcc-4144-86af-2ebc6895dd4b" />

U ovom eksperimentu nismo dobili rezultate koje bi se mogli vizuelno prikazati već se može vidjeti kako se šalju paketi kada se pokrene simulacija. Čvor **a** će da šalje istovremeno pakete čvorovima **b** i **c**, a oni će dalje te pakete da proslijede svim čvorovima prema kojima imaju uspostavljen tok(pogledati simulaciju). Na taj način svi čvorovi u mreži će zaprimiti pakete od čvora **a**.









