
# Reprodukovanje eksperimenata za TSN koji su dati kao pokazni primjeri u INET framework-u

Cilj ovog projektnog zadatka je da se instalira OMNeT++ sa pratećim INET paketom, te da se reprodukuju eksperimenti dati na ovom linku vezani za TSN(Time-Sensitive NetWorking): 

        https://inet.omnetpp.org/docs/showcases/tsn/index.html
 Sve eksperimente potrebno je pokrenuti u lokalnom razvojnom okruženju i usporediti rezultate sa onima na sajta.

# Instalcija OMNeT++ simulatora i INET frameworka

Prije nego što krenemo u instalaciju simulacijskog okruženja potrebno je da inastaliramo opp_env Package Manager, alat koji automatizuje instalaciju OMNeT++ simulacijskog okruženja i pratećih paketa. Potrebno je napomenuti da nam je za instalaciju potrebana stabilna internet konekcija.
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

Simulacijono okruženje pokrećemo tako što se pozicijoniramo u radni direktorijum koji sadrži **omnet** i **inet** pakete, te terminalu pokrenemo : ```opp_env shell``` koje ativira virtuelno okruženje, a nakon toga unosimo komandu ```omnetpp```koja pokreće radno okruženje OMNeT++ simulatora. 

Projekat u OMNeT++ simulatoru kreiramo na tako što idemo: File -> New -> OMNeT++ Project, u otvorenom novom prozoru unesemo ime projekta i lokaciju na koju ga želimo smjestiti.
Da bi INET framework bio dostupan u projektu, potrebno ga je uključiti, a to radimo tako što idemo: desni klik na projekat -> Properties -> OmNeT++ -> Project References i onda izaberemo ```inet``` projekat za referencu.

Da bi smo izvršili reprodukciju eksperimenata najbolji savjet je da foldere koji sadrže eksperimente koji nam trebaju prekopiramo u novi projekta s ciljem da uvijek imamo originalnu verziju primjera, a tako ćemo napraviti i ovde. Nakon što bildamo projekat(desni klik na sam projekat -> Build Project), možemo ga i pokrenuti da izvršimo simulaciju. To radimo tako što idemo: deski klik na **.ini** fajl -> Run As -> OMNeT++ Simulation, nakon ovoga otvara se novi prozor u kome možemo izvršavati simulaciju, definisanu datom konfiguracijom(može biti i više konfiguracija) u **.ini** fajlu. Na narednoj slici prikazan je Qtenv przor u kojem izvršavamo simulaciju.

<img width="858" height="324" alt="Image" src="https://github.com/user-attachments/assets/97d3b957-c482-4032-b687-34dd4ef99f65" />

U liniji menija možemo da biramo konfiguraciju, te da kontrolišemo brzinu izvršavanja, zaustavimo ili ponovo pokrenemo simulaciju, date komande su prikazane sa slici ispod.

<img width="216" height="62" alt="Image" src="https://github.com/user-attachments/assets/5d645f37-8e77-4e9e-be4a-6712522792aa" />

Nakon što je simulacija završena možemo da vidimo rezultate(grafove) za datu simulaciju u **.anf** fajlu. To radimo tako što na dvoklik(ili desni klik na fajl -> Open With-> OMNeT++ Analysis) otvorimo željeni **.anf** fajl i ako nisu automatski dodani **.sca** i **.vec** fajlovi u Inputs, moženo ih ručno sa "drag and drop" dodati. Fajlovi **.sca** i **.vec** se nalaze u folderu ```results```, koji se automatski formira i popunjava tokom simulacije. U odjeljku Charts se nalaze grafovi za datu simulaciju.   








