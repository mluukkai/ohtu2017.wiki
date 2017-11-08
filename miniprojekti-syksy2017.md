## Ajankohtaista

* Miniprojektien aloitustilaisuudet ovat 
  * ma 13.11. 12.30-14 CK112 
  * ti 14.11. 12-14 CK112 
  * to 16.11. 16-18 CK112 

* _Osallistu yhteen tilaisuuteen_. Paikalla oltava alusta loppuun. Jos olet jo muodostanut miniprojektiryhmän, kaikkien ryhmäläisten tulee osallistua samaan tilaisuuteen.

## Johdanto

* Kurssin viikoilla 3-7 tehdään miniprojekti
* **kurssin läpipääsy edellyttää hyväksyttyä osallistumista miniprojektiin**
  * miniprojektiin osallistuminen ei ole välttämätöntä jos täytät työkokemuksen perusteella tapahtuvan Ohjelmistotuotantoprojektin hyväksiluvun edellyttävät kriteerit ks. kohta "Laaja suoritus" [sivulta](http://www.cs.helsinki.fi/opiskelu/tietotekniikka-alan-ty-kokemus-opintosuorituksena) 
  * jos "hyväksiluet" miniprojektin työkokemuksella, kerro asiasta välittömästi emailitse
* Projekti tehdään noin 4-6 hengen ryhmissä
* Projektissa ohjelmoidaan jonkin verran, pääpaino ei kuitenkaan ole ohjelmoinnissa vaan systemaattisen prosessin (tästä lisää myöhemmin) noudattamisessa
* **jokaisen ryhmän jäsenen on tarkoitus tehdä kunkin sprintin aikana töitä noin 6 tuntia projektin eteen**
* ryhmä tekee kussakin sprintissä sen minkä se sprinttiin varatussa ajassa pystyy tekemään, ei enempää eikä vähempää

## Ryhmän muodostaminen

* Ryhmä muodostetaan "spontaanisti" tai tulemalla paikalle miniprojektien aloitustilaisuuteen
  * ma 13.11. 12.30-14 CK112 
  * ti 14.11. 12-14 CK112 
  * to 16.11. 16-18 CK112 
* Jokaisen _tulee osallistua yhteen tilaisuuteen_. Paikalla on oltava alusta loppuun. Jos olet jo muodostanut miniprojektiryhmän, kaikkien tulee osallistua samaan tilaisuuteen.

* Ryhmä keksii itselleen nimen, luo Github-repositorion ja rekisteröi itsensä osoitteeseen tdb
* kun tulet asiakastapaamiseen, sinun on syytä tuntea viikkojen 1-2 luennoilla käsitellyt asiat: 
  * scrum
  * sprintti
  * user story
  * product backlog
  * sprint backlog
  * hyväksymäkriteeri
  * definition of done
* tämä dokumentti on myös syytä lukea huolellisesti ennen asiakastapaamista

## Työn eteneminen

### viikko 3 (13-19.11.)

* ryhmä muodostuvat/muodostetaan
* ryhmät tapaavat asiakkaan (ma, ti tai to)
* asiakaspalaverin pohjalta ryhmä tekee alustavan product backlogin ja sopii asiakkaan kanssa ensimmäisen sprintin tavoitteesta
* ryhmä suunnittelee ensimmäisen sprintin ja aloittaa työskentelyn
  * sprintin suunnittelun tuloksena ryhmä tekee sprint backlogin
  * backlogien sisällöstä enemmän [täällä](https://github.com/mluukkai/ohtu2017/wiki/Miniprojekti#tekniset-ja-prosessiin-liittyvät-vaatimukset)
* Sprintin 1 [arvosteluperusteet](https://github.com/mluukkai/ohjelmistotuotantou2017/wiki/Miniprojektin-arvosteluperusteita) kannattaa lukea huolellisesti
* ryhmät varaavat tapaamisen sprinttien 2-4 asiakastapaamisille
  * tapaamisaikojen varaaminen [täältä](https://docs.google.com/document/d/1AZ95kE5PL5HmH3YYUgcY1SXuhrDzOfwzwwd1EdMGH7A/edit?usp=sharin)

### viikko 4 (20-26.11.)

* Sprintin 1 demo ja sprintin 2 suunnittelu 
* [Asiakastapaamisten aikataulu](https://docs.google.com/document/d/1AZ95kE5PL5HmH3YYUgcY1SXuhrDzOfwzwwd1EdMGH7A/edit?usp=sharing)

### viikko 5 (27.11-3.12.)

* Sprintin 2 demo ja sprintin 3 suunnittelu 
* [Asiakastapaamisten aikataulu](https://docs.google.com/document/d/1AZ95kE5PL5HmH3YYUgcY1SXuhrDzOfwzwwd1EdMGH7A/edit?usp=sharing)

### viikko 6 (4.12.-.10.12.)

* Sprintin 3 demo ja sprintin 4 suunnittelu 
* [Asiakastapaamisten aikataulu](https://docs.google.com/document/d/1AZ95kE5PL5HmH3YYUgcY1SXuhrDzOfwzwwd1EdMGH7A/edit?usp=sharin)

### viikko 7 (11.-17.12.)

* Sprint 4 demot (=loppudemot)
  * jokainen ryhmä osallistuu yhteen noin 2 h kestoiseen demotilaisuuteen

## Toteutettava ohjelmisto

* Asiakkaan visio tuotteesta [täällä](https://github.com/mluukkai/ohjelmistotuotanto2017/wiki/miniprojekti-speksi)
* Vaatimukset sovitaan ja niitä tarkennetaan viikoittaisissa palavereissa

## Tekniset ja prosessiin liittyvät vaatimukset

* Ryhmä laatii yhdessä asiakkaan kanssa Product backlogin
  * Vaatimukset kirjataan backlogiin User story:inä
* Sprintin suunnittelun yhteydessä ryhmä sitoutuu toteuttamaan sopivan määrän Backlogin kärjessä olevista User storyistä
  * Jokaisen ryhmäläisen "työaika" on 6 tuntia viikossa
    * Työajan ylittävä sankarikoodaus ei ole suositeltavaa, se on jopa kiellettyä
  * Ryhmä sitoutuu ainoastaan niihin User storyihin, jotka se kuvittelee kykenevänsä toteuttamaan sprintissä **Definition of Donen** määrittelemällä laatutasolla. Definition of Done on määritelty alla
  * Kannattaa huomata, että storyihin sitoutuminen ei tarkoita sitä, että ne on pakko tehdä valmiiksi. Ohjelmistoja tehdessä sattuu ja tapahtuu ennakoimattomia asioita, ja aina suunnitelmat eivät toteudu. 
  * Asiakkaalle ei kannata luvata liikaa, ja varsinkin ensimmäisten sprinttien aikana arvioissa on otava varovaisempi, konfiguroimiseen ja testaamiseen tulee kulumaan paljon aikaa
* Ryhmä ylläpitää Sprint Backlogia
  * User storyt jaetaan sprintin suunnittelussa teknisen tason tehtäviksi eli _taskeiksi_ jotka sijoitetaan sprint backlogiin
  * Ryhmä tekee päivittäin jäljellä olevan työajan arviointia ja dokumentoi tämän Sprintin Burndown-käyränä
  * Sprint backlogista tulee ilmetä kunkin taskin osalta 
    * jäljellä olevan työajan estimaatti
    * taskin tila (esim. aloitettu, ohjelmoitu, testauksessa, valmis)
    * taskin tekijä(t)
* Ryhmä toteuttaa jatkuvaa integraatiota (Continuous Integration) 
  * <https://travis-ci.org/> 
* Koodi on talletettu GitHub:iin 
* projektin Github-repositoriolla on järkevä README.md 

### Product ja sprint backlog

* backlogissa vaatimukset ilmaistaan järkevästi muotoiltuna user storyinä
* kuten edellä todettiin sprint backlogista tulee ilmetä kunkin taskin osalta 
  * jäljellä olevan työajan estimaatti
  * taskin tila (esim. aloitettu, ohjelmoitu, testauksessa, valmis)
  * taskin tekijä(t)
* Backlogit voi toteuttaa esim. Google Docs -spreadsheetinä, mallia voi ottaa seuraavista:
 * erään ohtuprojektin [backlogit](https://docs.google.com/spreadsheets/d/13RzIZI2NFFuV0zdRjrrfoC-CrootK8AZNuHS571Wlxo/edit#gid=1)
 * <http://www.mountaingoatsoftware.com/scrum/sprint-backlog> (tämä on sikäli huono, että siitä eivät ilmene taskin tekijät)

### Definition of done

* User storyille tulee määritellä hyväksymäkriteerit, jotka dokumentoidaan [Cucumberin](https://github.com/mluukkai/ohjelmistotuotanto2017/blob/master/web/cucumber.md) featureiksi
  * hyvänä käytänteenä on laittaa README:stä linkki hyväksymäkriteerit määritteleviin tiedostoihin
* Toteututun koodin testikattavuus tulee olla vähintään 80% (rivikattavuus)
* Asiakas pääsee näkemään koko ajan koodin ja testien tilanteen CI-palvelimelta
* Koodin ylläpidettävyyden tulee olla mahdollisimman hyvä
  * järkevä nimeäminen
  * järkevä/selkeä ja perusteltu arkkitehtuuri
  * hyvän oliosuunnittelun periaatteita (luennot 7 ja 8) tulee noudattaa

### Repositorio ja README

README:ssa tulee löytyä ainakin seuraavat asiat: 
* linkit backlogeihin (backlogeista tulee olla luettavissa olevat versiot julkisessa internetissä)
* linkki Travisiin 
* linkki sovelluksen toimivaan versioon (jos sovellus on verkossa)
* jos kyse työpöytäsovelluksesta, tulee ohjelmalle olla asennus- ja käyttöohje
* työlle tulee määritellä lisenssi https://help.github.com/articles/licensing-a-repository/

## Teknologisia vihjeitä

* kokonaan uusien teknologioiden opettelu miniprojektin yhteydessä ei ole välttämättä järkevää
* komentoriviltä toimiva sovellus on teknologioiden suhteen riskittömin vaihtoehto ainakin Javaa käytettäessä
* mahdollisten koodikirjastojen käyttöönotto, testien tekeminen ja CI:n konfigurointi tulee viemään ainakin alussa todella paljon aikaa
* jos haluatte käyttää tietokantaa, on Tikapestakin tuttu _sqlite_ hyvä vaihtoehto  
  * Tikapen laskareissa käytetyn todo-sovelluksen gradle-versio osoitteessa https://github.com/mluukkai/tikape-todo
* viikon 3 laskareista kannattaa ottaa mallia cucumberilla tapahtuvaan storyjen testaamiseen 
* Ohjelmoinnin jatkokurssilla on tehty graafisia käyttöliittymiä viime keväästä asti JavaFX-kirjastolla. JavaFX:n   automatisoitu testaaminen on mahdollista [TestFX](https://github.com/TestFX/TestFX)-kirjaston avulla. Kirjaston dokumentaatio ei ole parhaasta päästä
  * yksinkertainen gradle+javaFX+cucumber+travis esimerkkikonfiguraatio osoitteessa https://github.com/mluukkai/fx-testing
* Java Swing-sovellusten cucumberilla tapahtuva käyttöliittymätason testaus on tässä vaiheessa vielä mysteeri
* **DANGER** edellisinä vuosina on huomattu, että Java Springin konfigurointi (toimimaan yhdessä gradlen, cucumberin ja Travisin kanssa) miniprojektille varatun ajan puitteissa on osoittautunut haastavaksi. Käyttäkää siis springiä omalla vastuulla
  * yksinkertainen gradle+spring+cucumber+travis esimerkkikonfiguraatio osoitteessa https://github.com/mluukkai/spring-cucumber

## Työn arvostelu

* Miniprojektista saa maksimissaan 10 kurssipistettä (laskarit 10 pistettä ja koe 20 pistettä)
* Miniprojektista saatavat kurssipisteet määräytyvät seuraavasti
  * jokaisesta sprintistä **ryhmälle** on jaossa 2.5 kurssipistettä
  * ensisijainen arvostelukriteeti on prosessin seuraaminen (ks. edellinen luku), tasainen eteneminen ja ohjelmaan toteutettujen ominaisuuksien laatu,  
  * toteutettujen ominaisuuksien määrän merkitys arvostelussa on pienempi
  * tarkemmat viikoittaiset arvosteluperusteet [täällä](https://github.com/mluukkai/ohtu2017/wiki/miniprojektin-arvosteluperusteet-syksy-2017)
  * Jokaiselle opiskelijalle määritellään **sprinttikohtainen kerroin** (väliltä 0-2), jonka arvolla kertomalla jokaisen sprintin ryhmäpisteet muutetaan henkilökohtaisiksi, miniprojektista saataviksi kurssipisteiksi
  * kertoin muodostuu seuraavien seikkojen perusteella
    * anonyymi vertaispalaute
    * osallistuminen asiakastapaamisiin
    * ryhmän github-repositoriossa näkyvät commitit
    * työn tasainen edistäminen
    * loppuraportti
  * kertoimeen 1 riittää normaali, aktiivinen työskentely

Täysiin pisteisiin kunkin viikon sprintissä vaaditaan kaikkien [Tekniset ja prosessiin liittyvät vaatimukset](https://github.com/mluukkai/ohjelmistotuotanto2017/wiki/Miniprojekti#tekniset-ja-prosessiin-liittyvät-vaatimukset)-kohdassa mainittujen asioiden noudattamista

Tarkemmat sprinteittäiset arvosteluperusteet [täällä](https://github.com/mluukkai/ohjelmistotuotanto2017/wiki/Miniprojektin-arvosteluperusteita)