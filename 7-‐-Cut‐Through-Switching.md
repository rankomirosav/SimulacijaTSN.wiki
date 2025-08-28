
Cilj ovog eksperimenta je da se prikaže način rada switch-a sa metoda cut-through switching. Cut-through switching to je metoda koja se koristi u sistemima za preklapanje paketa, za proslijeđivanje okvira ili paketa kroz mrežu. Ovo podrazumijeva započinjanje procesa prosleđivanja prije nego što je cijeli okvir primljen, već čim se odredi odredišna adresa i izlazni interfejs.

Ovakav pristup razlikuje se od store-and-forward switching-a, gdje se čeka da cijeli okvir bude primljen i provjeren prije slanja dalje. Prednost cut-through metode ogleda se u smanjenju kašnjenja (latencije), jer switch može početi sa prosleđivanjem okvira čim ima dovoljno informacija. Ipak, glavni nedostatak je što ova metoda ne provjerava cijeli okvir na greške, pa može doći do širenja neispravnih okvira kroz mrežu. Razlog manje pouzdanosti kod cut-through je taj što ova metoda preskače provjeru FCS u switch-u, jer ovo polje se nalazi na kraju okvira i dok switch dođe do tog polja ovom metodom cijeli ovir je gotovo poslan. Ovaj eksperiment u **inet** projektu se nalazi na ovoj putanji: ``` inet/showcases/tsn/cutthroughswitching ```.

U okviru ovog rada biće demonstrirano cut-through preklapanje i izvršeno poređenje sa store-and-forward metodom u pogledu kašnjenja.

Na narednoj slici prikazana je mrežna topologija za ovaj eksperiment. Mreža se sastoji iz dva uređaja, jedan uređaj šalje drugom preko dva switch-a.

<img width="719" height="261" alt="Image" src="https://github.com/user-attachments/assets/2099fe52-3366-4b48-8dfe-ca59f367a564" />

Kada se pokrene simulacija imamo mogucnost da izaberemo da li želimo opciju: store-and-forward ili cut-through. Kod opcije store-and-forward fino se vidi da switch primi cijeli okvir i tek onda ga proslijeđuje dalje koz mrežu, dok kod cut-through switching-a, kako se prima okvir tako se i šalje, doslovno imamo osjećaj da okvir samo klizi  kroz mrežu uz minimalno zadržavanje radi pronalaženja podataka u kom smijeru treba proslijediti okvir.

Na narednom dijagramu dat je prikaz end-to-end kašnjenja UDP paketa u slučaju store-and-forward i cut-through switching-a, vidimo sa grafika da je kašnjenje kod store-and-forward tri puta veće nego što je to slučaj kod cut-through switching-a.

<img width="728" height="265" alt="Image" src="https://github.com/user-attachments/assets/c15ffabc-afe6-400c-90da-82ab524b4929" />


