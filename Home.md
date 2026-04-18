# Tere tulemast Koodeksi wikisse!

Autorite nimed: Ulyana Galimova, Sandra Karo.  

## Projekti põhjalik kirjeldus, kus on kirjas programmi eesmärk ja selgitus programmi üldisest tööst, vajadusel lühike kasutusjuhis.  
  
**Eesmärk:** võimaldada kasutajal, kes on sisse loginud, teisendada numbreid kahend-, kaheksand- kuueteistkümnend- ja kümnendkoodist omavahel.  
  
**Selgitus:** programm küsib kasutaja sisselogimistunnuseid, registreerib talle konto / logib sisse ning hakkab küsima koode, mida teisendada, nende tüüpi ning salvestab viimati teisendatud koodi. Programm võimaldab hiljem uuesti sisse logida.  
  
**Kasutusjuhis:** Programmi kävitamisel palutakse luua konto või logida sisse. Kui see on tehtud, saab hakata käsureale ilmuvate küsimuste vastusi sisestama.

## Iga klassi kohta eraldi selle eesmärk ja olulisemad meetodid
1. **Kasutaja klass:** eesmärk on sisselogimine. Meetodid: get, klassimeetod looRasi(String), isendimeetod sisseloogimine(String, String), isendimeetod lisaTeisendus(String), isendimeetod salvestaFaili(), klassimeetod loeFailist(String, String).  
2. **Koodide klass:** eesmärk vastavasse kodeeringusse teisendamine. Meetodid: get ja set, isendimeetod teisendaKümnendkoodi() (peamiselt kasutusel teisenda(int) funktsiooni lihtsustamiseks), isendimeetod teisenda(int) (teisendab arvu kasutaja valitud kodeeringusse, mille tähis on meetodi parameeter).  
3. **Main klass:** sisselogimise ja koodide küsimine. Main meetod.  

## Projekti tegemise protsessi kirjeldus (erinevad etapid ja rühmaliikmete osalemine neis)  
Projekti loomise protsessi etapid olid seotud loodud klassidega. Alguspunktiks oli koodide klass ja selle testklass, sealt edasi Main klass, siis kasutaja klass ja selle testklass, funktsionaalsuste lisamine Main klassi ning hiljem veel viimistlemine ja tervikuks ühendamine.  

0. Repo loomine, wiki loomine. Tegija: Sandra.  
1. Koodide klass: kahendkoodi funktsionaalsus, kaheksandkoodi, kuueteistkümnendkoodi, kümnendkoodi, testklassis meetodite testimine. Tegija: Sandra.  
2. Main klass: koodide järjepidev küsimine, töötlus sobivale kujule; koodi tüübi küsimine, tulemuse väljastamine. Tegija: Sandra.  
3. Kasutaja klass: sisselogimine, parooli räsi salvestamine, viimatise teisenduse salvestamine, testklassis meetodite testimine. Tegija: Ulyana.  
4. Main klass: sisselogimise küsimine, teisenduse salvestamine. Tegija: Ulyana.  

## Iga rühmaliikme panus (sh tehtud klassid/meetodid) ja ajakulu (orienteeruvalt)
Tehtud klassid ja meetodid on mainitud eelolevas protsessi kirjelduses. Ajakulu:  
Sandra – kokku ligikaudu 30 h.  
Ulyana – kokku ligikaudu 20 h.  

## Tegemise mured (nt millistest teadmistest/oskustest tundsite projekti tegemisel puudust)  
Oleks hea, kui kohe projekti alguses oleksid olnud olemas teadmised liidestest ja ehk ka pärilusest, aga võimalik, et see oleks tol hetkel veidi segane olnud. Lisaks oleks võinud olla rohkem juttu erinditest ja nende loomisest ning sellest, millal tasub neid kasutada ja millal lihtsalt if-lausega lahendada.  

## Hinnang oma töö lõpptulemusele (millega saite hästi hakkama ja mis vajab arendamist)  
**Hinnang lõpptulemusele:** oleme tulemusega esimeses etapis vägagi rahul, kuid näeme kindlasti kohti, kus programmi palju paremaks saaks teha.  
  
**Saavutused:** kõikides kodeeringutes koodide omavaheline teisendamine võimaldatud, leidsime üles erinevaid erijuhte, mille puhul *error handling*'ut parandada, kasutaja konto ei kao programmi sulgemisel, kasutaja näeb oma viimati tehtud teisendust.  
  
**Asjad, mida saab veel arendada:** komakohtadega arvude funktsionaalsus, koodi klassi eraldamine algtüübi (ehk algkodeeringu) järgi ning selleks liidese lisamine, ASCII koodi funktsionaalsus, GUI.  

## Selgitus ja/või näited, kuidas programmi osi eraldi ja programmi tervikuna testisite ehk kuidas veendusite, et programm töötab korrektselt  
Klasside Kood ja Kasutaja testimiseks lõime testklassid, mida jooksvalt muutsime, et erinevaid klassi meetodeid/osi erinevatel juhtudel testida. Lisaks testisime main klassi konto loomisega, erinevate väärtustega, suvalise ebasobiva sisendiga jms ning kohandasime ja testisime uuesti, kuni kõik probleemsed kohad said lahendatud.