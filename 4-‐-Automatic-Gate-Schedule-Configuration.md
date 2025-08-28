
Cilj ovog eksperimenta je da pokaže kako automatski podesiti kapije. U time-aware uobličavanju, rasporedi otvaranja i zatvaranja kapija mogu se navesti ručno, tj. možemo specificirati kako i kada se kapije otvaraju/zatvaraju. U složenim situacijama ručno podešavanje postaje nemoguće pa se pribjegava automatskom, korištenjem konfiguratora rasporeda kapija(gate-ova). Ono što je potrebno navesti jeste ogrničenje za različite kategorije saobraćaja, kao što je maksimalno kašnjenje itd. Konfigiurator onda prema tim ograničenjima automatski računa i konfuguriše raspored kapija. 
u ovom eksperimentiu proćemo kroz tri konfiguratira rasporeda gate-ova. U **inet** projektu ovaj eksperiment se može pronaći na putanji: ``` inet/showcases/tsn/gatescheduling/ ```.

# Eager Gate Schedule Configuration

U ovom primjeru ćemo pokazati kako eager gate schedule konfigurator može podesiti rasporede u mreži, ovo je jednostavan model koji brzo dodjeljuje raspored,a može da zakaže u slučajevima kada rješenje postoji. Na narednoj slici ćemo prikazati topologiju mreže na kojoj se primjenjuje eksperiment.

<img width="682" height="340" alt="Image" src="https://github.com/user-attachments/assets/ee208328-b925-41fd-bb74-f2d708bc1e02" />

Da bi se prikazalo trajanje ciklusa gate-a potrebno je da u **.ini** fajlu odkomentarišemo liniju za snimanje događaja: ``` record-eventlog = true ```, te kasnije možemo zaustaviti simulaciju u bilo kom trenutku ili pustiti je da kraja. Nakom toga možemo izvršiti inspekciju **.elog** fajla(event log fajl). Rezultate zbog kompleksnosti samog fajla nećemo  ovde prikazati, ali zato ćemo prikazati kašnjenje za pojadinačne pakete različitih kategorija saobraćaja.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/61b01d27-9513-462a-a2af-6c657f243c9d" />

# SAT-Solver-based Gate Schedule Configuration

U ovom prmjeru dat je prikaz konfigurator kapija koji rješava problem autokonfiguracij koristeći sistem multivarijantnih linearnih nejednakosti, direktno generišući liste kontrole kapija iz definisanih varijabli. Koristi metodu zasnovanu na SAT-solver-u kako bi pronašao rješenja koja zadovoljavaju zahtjeve latencije i jitter-a. Koristi istu topologiju mreže kao u prethodnom primjeru.

Na sledećem dijagramu dat je prikaz kašnjenja aplikacija (end-to-end) za različite klase saobrćaja.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/b192aafe-124b-4109-8e30-8b6c7338bd51" />

Na sledećem dijagramu je dat uporedni prikaz kašnjenja aplikacija od kraja do kraja SAT-based i Eager konfiguratora, koji je dobijen tako što se u **.anf** fajl od SAT konfiguratora ubacili rezultati **.sca** i **.vec** fajlova od Eager konfiguratora(dodavanje je urađeno na principu "drag and drop"). 

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/a952de7e-bf2c-418b-8d79-ad0784c282ab" />

# TSNsched-based Gate Scheduling

U ovom primjeru je cilj da se pokaže kako TSNsched konfigurator gate rasporeda riješava problem autokonfiguracija pomoći spoljašnjih alata, u ovom slučaju eksternog SAT solver alata.
Koristi se ista mrežna topologija kao u prethodnim eksperimentima.

Prilikom pokretanja ovog primjera javio se problem da nemože da pronađe TSNsched alat i greška se javila prilikom inicijalizacije mreže, jedno od riješenja je bilo da se instalira TSNsched ili da koristim drugi alternativni konfigurator u ovom slučaju Eager. U ovom slučaju je odabran drugio riješenje, te je postupak dat u nastavku. Tako da smo zamjenili ovi liniju koda u **.ini** falu: ``` *.gateScheduleConfigurator.typename = "TSNschedGateScheduleConfigurator"```,a ovom linijom koda: ``` *.gateScheduleConfigurator.typename = "EagerGateScheduleConfigurator"```.


Na narednom dijagramu dat je prikaz kašnjenja aplikacije end-to-end  za četiri toka sa zamjenjenim konfiguratorom.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/b8055b96-8b91-4094-b6cd-a885f1a0ec96" />













