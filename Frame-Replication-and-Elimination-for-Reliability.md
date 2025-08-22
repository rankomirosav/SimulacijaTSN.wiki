
Cilj ovog eksperimenta jeste da pokaže kako replikacija fremjova omogućava otpornost na greška bez potrebe za failover-om(mehanizam ili proces koji omogućava da sistem automatski pređe na rezervni resurs kada primarni resurs zakaže ili prestane da radi), tako što će diplirati frejmove i slati ih preko više različitih putanja. A na prijemnij strani će se emiminisati duplirani frjmovi bez da se u to uključuju viši slojevi protokola. Proćićemo kroz sledeće primjere koji omogućavaju replikaciju frejmova.

# Manual Stream Configuration

U eksperimentu sa ručnom konfiguracijom toka je cilj da pokaže kako se identifikacijom toka, spajanjem toka, kodiranjem i dekodiranjem toka može postići željena redudancija toka. Na narednos slici prikazana je mrežna topologija koja sadrži jedan izvorni i jedan odredišni čvor, gdje se pritom kroz pet switch-eva izvor šalje redudantni tok podataka. U tri switch-a se duplicira tok, u dva se spaja.

<img width="913" height="318" alt="Image" src="https://github.com/user-attachments/assets/cf40ada6-c842-49d1-9235-0e2227bb9b12" />

Na sldećem dijagramu dat je prikaz broja primljenih i poslatih paketa.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/95dd0821-8634-473f-9510-86f36b72880c" />

 dijagram odnosa priljenih i poslatih paketa nije moguće prikazati jer ne postoji  VIDJETI JOŠ ŠTA SA TIM.   !!!!!!!!!!!!!!!!!!


# Automatic Multipath Stream Configuration

U eksperimentu cilj je da demonstriramo automacku konfiguraciju redudantnog toka na više putanja od izvora do odredišta. Koristićemo konfigurator koji kao argument prima rzličite putanje za svaki redudantni tok. Automatski konfigurator postavlja parametre svih komponenti za identifikaciju toka, spajanje tokova, razdvajanje tokova, kodiranje i dekodiranje tokova za sve mrežne čvorove. Prikaz mreže je dat u **.ned** fajlu ovog eksperimenta.

Na sledćem dijagramu dat je prikaz broja primljenih i posaltih paketa.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/c2e7061a-9b0c-4354-bcfe-57fa5d1b5fdb" />







