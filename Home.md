# Tere tulemast Koodeksi wikisse!

Autorite nimed: Ulyana Galimova, Sandra Karo.  

## Projekti põhjalik kirjeldus, kus on kirjas programmi eesmärk ja selgitus programmi üldisest tööst, vajadusel lühike kasutusjuhis.  
  
**Eesmärk:** võimaldada kasutajal, kes on sisse loginud, teisendada arve kahend-, kaheksand- kuueteistkümnend- ja kümnendkoodist omavahel.  
  
**Selgitus:** programm küsib kasutaja sisselogimistunnuseid, registreerib talle konto / logib sisse ning küsib arvu, mida teisendada, selle kodeeringut ja soovitud tulemuse kodeeringut ning salvestab viimati teisendatud koodi. Programm võimaldab hiljem uuesti sisse logida.  
  
**Kasutusjuhis:** Programmi kävitamisel palutakse luua konto või logida sisse. Kui see on tehtud, saab hakata küsimuste vastusi sisestama.

## Iga klassi kohta eraldi selle eesmärk ja olulisemad meetodid

**---Esimene etapp**  
1. **Kasutaja klass:** eesmärk on sisselogimine. Meetodid: get, klassimeetod looRasi(String), isendimeetod sisseloogimine(String, String), isendimeetod lisaTeisendus(String), isendimeetod salvestaFaili(), klassimeetod loeFailist(String, String).  
2. **Koodide klass:** eesmärk vastavasse kodeeringusse teisendamine. Meetodid: get ja set, isendimeetod teisendaKümnendkoodi() (peamiselt kasutusel teisenda(int) funktsiooni lihtsustamiseks), isendimeetod teisenda(int) (teisendab arvu kasutaja valitud kodeeringusse, mille tähis on meetodi parameeter).  
3. **Main klass:** sisselogimise ja koodide küsimine. Main meetod.  

**---Teine etapp**  
1. **MainApp:** eesmärk on programmi käivitamine. Start(Stage) meetod.  
2. **AlgneVaade:** programmi käivitamisel näidatav vaade. Show meetod.  
3. **RegVaade:** kasutajaks registreerimise vaade. Show meetod.  
4. **KasutajaVaade:** sisselogimise vaade. Show meetod.  
5. **KoodVaade:** koodide/arvude sisestamise vaade. Show meetod, looInputRida(String,Node) abimeetod.  
6. **Stiil:** vaadetele stiili/kujunduse lisamine. Meetodid lisaTaust(Pane), pealkirjaStiil(Label), kirjelduseStiil(Label), koodStiil(Label), nuppudeStiil(Button), nupuTagasiStiil(Button).  

## Projekti tegemise protsessi kirjeldus (erinevad etapid ja rühmaliikmete osalemine neis)  

**---Esimene etapp**  
Projekti loomise protsessi etapid olid seotud loodud klassidega. Alguspunktiks oli koodide klass ja selle testklass, sealt edasi Main klass, siis kasutaja klass ja selle testklass, funktsionaalsuste lisamine Main klassi ning hiljem veel viimistlemine ja tervikuks ühendamine.  

0\. Repo loomine, wiki loomine. Tegija: Sandra.  
1\. Koodide klass: kahendkoodi funktsionaalsus, kaheksandkoodi, kuueteistkümnendkoodi, kümnendkoodi, testklassis meetodite testimine. Tegija: Sandra.  
2\. Main klass: koodide järjepidev küsimine, töötlus sobivale kujule; koodi tüübi küsimine, tulemuse väljastamine. Tegija: Sandra.  
3\. Kasutaja klass: sisselogimine, parooli räsi salvestamine, viimatise teisenduse salvestamine, testklassis meetodite testimine. Tegija: Ulyana.  
4\. Main klass: sisselogimise küsimine, teisenduse salvestamine. Tegija: Ulyana.  

**---Teine etapp**  
Teise etapi alguspunktiks oli eelmise etapi paranduste sisseviimine ning JavaFX projekti loomine. Seejärel GUI loomine ja komakohtadega arvude käsitlemine. Järgmine osa oli GUI-st tuleva sisendi töötlemine ning koodi ümbervormistamine vastavalt uutele vajadustele. Viimane osa oli testimine ja silumine ning erindikäsitluse viimistlemine.  

0\. Projekti muutmine JavaFX projektiks, komakohtadega arvude funktsionaalsus, wiki täiendamine. Tegija: Sandra.  
1\. GUI klassid: graafilise liidese loomine ja kujundus, tekstikastid kasutaja sisestusteks. Tegija: Ulyana.  
2\. GUI klasside funktsionaalsused: saadud sisestuse töötlemine, erindite rakendamine. Tegija: Sandra.  

## Tehisintellekti kasutamise kirjeldus (milleks ja kuidas seda kasutati (kui seda kasutati), milliseid tööriistu kasutati ning milline osa lahendusest on tehisintellekti abil loodud)
Projekti arendamisel kasutati tehisintellekti tööriista Gemini. AI abi kasutati näiteks Alert teavituste loomiseks ning kasutajaliidese kujundamisel, rakendades Region ja setHgrow meetodit elementide vahede reguleerimiseks HBox-is. Lisaks oli tehisintellektist kasu koodis esinenud vigade kiiremaks leidmiseks.  

## Iga rühmaliikme panus (sh tehtud klassid/meetodid) ja ajakulu (orienteeruvalt)
Tehtud klassid ja meetodid on mainitud eelolevas protsessi kirjelduses.

Esimese etapi ajakulu:  
Sandra – kokku ligikaudu 30 h.  
Ulyana – kokku ligikaudu 20 h.  

Teise etapi ajakulu:  
Sandra – kokku ligikaudu 20 h.  
Ulyana – kokku ligikaudu 30 h.  

## Tegemise mured (nt millistest teadmistest/oskustest tundsite projekti tegemisel puudust)  

**---Esimene etapp**  
Oleks hea, kui kohe projekti alguses oleksid olnud olemas teadmised liidestest ja ehk ka pärilusest, aga võimalik, et see oleks tol hetkel veidi segane olnud. Lisaks oleks võinud olla rohkem juttu erinditest ja nende loomisest ning sellest, millal tasub neid kasutada ja millal lihtsalt if-lausega lahendada.

**---Teine etapp**  
Teise etapi jooksul ei olnud üldiselt millestki puudus. Võibolla oleks erindite teemas võinud käsitleda veidi rohkem ka erindite rakendamist graafilises liideses (head tavad, kuidas kasutajale märku anda, kasulikud meetodid jm).  

## Hinnang oma töö lõpptulemusele (millega saite hästi hakkama ja mis vajab arendamist)  

**---Esimene etapp**  
**Hinnang lõpptulemusele:** oleme tulemusega esimeses etapis vägagi rahul, kuid näeme kindlasti kohti, kus programmi palju paremaks saaks teha.  
  
**Saavutused:** kõikides kodeeringutes koodide omavaheline teisendamine võimaldatud, leidsime üles erinevaid erijuhte, mille puhul *error handling*'ut parandada, kasutaja konto ei kao programmi sulgemisel, kasutaja näeb oma viimati tehtud teisendust.  
  
**Asjad, mida saab veel arendada:** komakohtadega arvude funktsionaalsus, koodi klassi eraldamine algtüübi (ehk algkodeeringu) järgi ning selleks liidese lisamine, ASCII koodi funktsionaalsus, GUI.  

**---Teine etapp**  
**Hinnang lõpptulemusele:** oleme lõpptulemusega vägagi rahul. Saime kõik oma tekkinud ideed rakendatud ning programm toimib hästi, seda on mugav kasutada ja visuaal on meeldiv.  

**Saavutused:**  komaga arvude teisendamine lisatud kõikide kodeeringute puhul, terviklik graafiline liides, kasutaja näeb eelmist teisendust reaalajas, kasutajate logimisel salvestatakse üks rida.  

**Asjad, mida saab veel arendada:** ASCII koodi lisamine, errori akende kujundamine programmiga samas stiilis, arvu kontrollimine (nt kas kasutaja sisestatud binaarkoodi arv sisaldab ainult numbreid 0 ja 1).   


## Selgitus ja/või näited, kuidas programmi osi eraldi ja programmi tervikuna testisite ehk kuidas veendusite, et programm töötab korrektselt  

**---Esimene etapp**  
Klasside Kood ja Kasutaja testimiseks lõime testklassid, mida jooksvalt muutsime, et erinevaid klassi meetodeid/osi erinevatel juhtudel testida. Lisaks testisime main klassi konto loomisega, erinevate väärtustega, suvalise ebasobiva sisendiga jms ning kohandasime ja testisime uuesti, kuni kõik probleemsed kohad said lahendatud.

**---Teine etapp**  
Testisime erinevate kasutajate loomist ning nende tegevuste faili logimist, samuti vaadete korrektset muutumist kasutaja tegevuste järgi. Lisaks testisime igas vaates erinevaid mittesobivaid sisendeid (nt tühi kasutajanimi, vale kodeering) ja erindi tekkimise olukordi. Testisime ka erineva pikkusega arve, mõlemat koma varianti jms. Täiendasime vajadusel programmi ning testisime veelkord.