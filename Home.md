
# Reprodukovanje eksperimenata za TSN koji su dati kao pokazni primjeri u INET framework-u

Cilj ovog projektnog zadatka je da se instalira OMNeT++ sa pratećim INET paketom, te da se reprodukuju eksperimenti dati na ovom linku vezani za TSN(Time-Sensitive NetWorking): 

        https://inet.omnetpp.org/docs/showcases/tsn/index.html
 Sve eksperimente potrebno je pokrenuti u lokalnom razvojnom okruženju i usporediti rezultate sa onima sa sajta.

# Instalcija OMNeT++ simulatora i INET frameworka

Prije nego sto krenmo u instalaciju simulacijskog okruženja potrebno je da inastaliramo opp_env Package Manager, alat koji automatizuje instalaciju OMNeT++ simulacijskog okruženja i pratećih paketa. Potrebno je napomenuti da nam j za instalaciju potrebana stabilna internet konekcija.
Prvi korak u instalciji jeste da se na računaru naprvi prostor za fajlove:

```
mkdir inet_workspace
cd inet_workspace
```
Nakon toga uz pomoć opp_env alata ćemo da instaliramo INET framework, te prateću verziju OMNeT++ simulatora. Pokrećemo sledeće komande:
```
opp_env init
opp_env install inet-latest  # or replace "latest" with a specific version
opp_env shell
```
Nakon prethodno pokrenutih komandi alat bi trebao biti spreman za pokretanje. Po potrebi bi bilo dobro restartovati računar. 

# Pokretanje i rad u alatu

Simulacijono okruženje pokrećemo tako što se pozicijoniramo u radni direktorijum koji sadrži **omnet** i **inet** pakete i tu pokrenemo : ```opp_env shell``` koje ativira virtuelno okruženje, a nakon toga unosimo komandu ```omnetpp```koja pokreće radno okruženje OMNeT++ simulatora. 
Projekat u OMNeT++ simulatoru kreiramo na tko što idemo: File -> New -> OMNeT++ Project, u otvorenom novom prozoru unesemo ime projekta i lokaciju na koju ga želimo smjestiti.
Da bi INET framework bio dostupan u projktu potrebno ga je ukjučiti, a to radimo tako što idemo: Desni klik na projekat -> Properties -> OmNeT++ -> Project References i onda izaberemo ```inet``` projekat za referencu.
Da bi smo izvršili reprodukciju eksperimenata najbolji savjet je da foldere koji sadrže eksperimente koji nam trebaju prekopiramo u novi projekta s ćiljem da uvijek imamo originalnu verziju prmjera, a tako ćemo napraviti i ovde. Nakon što bildamo projekat(desni klik na sam projekat -> Build Project), mozemo ga i pokrenuti da vidimo simulaciju. To radimo tako što idemo deski klik na **.ini** fajl -> Run As -> OMNeT++ Simulation, nakon ovoga otvara se novi prozor u kome možemo izvršavati simulaciju, definisanu datom konfiguracijom u **.ini** fajlu. 








