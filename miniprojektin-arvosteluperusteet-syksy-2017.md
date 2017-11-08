## Henkilökohtaiset pisteet

* Jokaiselle opiskelijalle määritellään sprinttikohtainen kerroin (väliltä 0-2), jonka arvolla kertomalla jokaisen sprintin ryhmäpisteet muutetaan henkilökohtaisiksi, miniprojektista saataviksi kurssipisteiksi
* kertoin muodostuu seuraavien seikkojen perusteella
  * anonyymi vertaispalaute
  * osallistuminen asiakastapaamisiin
  * ryhmän github-repositoriossa näkyvät commitit
  * työn tasainen edistäminen
  * loppuraportti
* kertoimeen  1 riittää normaali, aktiivinen työskentely

**Huom:** koska Githubiin tehtävien commitien määrä (ja laatu) vaikuttaa henkilökohtaiseen pisteeseen, varmista, että olet konfiguroinit email-osoitteesi gitiin ks. [lh1 tehtävä 2](https://github.com/mluukkai/ohjelmistotuotanto2017/blob/master/laskarit/1.md#2-githubiin), ja että commitatessasi ryhmäsi repositorioon tunnuksesi näkyy oikein repositorion commit-listalla, ja että tunnuksesi tulee repositorion [contributors](https://github.com/mluukkai/ohjelmistotuotanto2017/graphs/contributors)-listalle.

On suositeltavaa, että jokainen tekee (omalta koneeltaan) heti alussa yhden testicommitin ja tarkastaa, että Git on konfiguroitu oikein.

Jos committisi ovat kadoksissa, lue [tämä](https://github.com/mluukkai/ohtu2017/wiki/miniprojektin-arvosteluperusteet-syksy-2017#commitit-kadoksissa)

## Ensimmäisen sprintin arvosteluperusteet:

Projekti tulee olla rekisteröity osoitteeseen 

Linkit projektin backlogeihin ja muihin dokumentteihin, ja travisiin tulee laittaa projektin githubin README:hen!

### Täysiin pisteisiin (2.5p) vaaditaan:

* (0.5p) product backlog 
  * backlog on DEEP (storyjä ei tarvitse estimoida)
* (0.5p) sprintin 1 backlog
  * sprintiin valitut user storyt jaettu teknisen tason taskeiksi
  * päivittäinen jäjellä oleva työmäärä arvioitu taskeittain
  * burndown-käyrä olemassa
  * jokaiseen taskiin on merkitty sen tekijä(t)
* (0.5p) sprintiin 1 valittujen storyjen hyväksymisehdot kirjattu
* (0.5p) testaus
  * toteutettua koodia on yksikkötestattu kohtuullisella tasolla
  * ainakin jossain storyssä hyväksymäehtojen testausta (cucumber)	
* (0.5p) jatkuva integraatio
  * koodi githubissa
  * travis suorttaa ainakin yksikkötestit
* (0.5p) toteutus
  * ainakin _yksi_ sprintin tavoitteeseen sovituista storyistä toteutettu Definition of donen mukaisella tasolla
* (0.25p) työtä tehty tasaisesti
  * kaikki ei saa olla yhtenä päivänä tehty
* (0.25p) github readme:
  * readmesta löytyy linkki backlogeihin
  * definition of done kirjattu eksplisiittisesti 
  * linkki travisiin ja sovellukseen jos kyse web-sovelluksesta
  * jos kyse työpöytäsovelluksesta, ohjelman asennus- ja käyttöohje

## commitit kadoksissa

Jos committisi yhteydessä näkyy (gitin email-osoitteen konfiguroinnista huolimatta) harmaa symbooli kuten seuraavista alempi

![](https://github.com/mluukkai/ohtu2017/raw/master/images/commit1.png)

Klikkaa harmaan commitin nimeä katso mikä on email-osoite, joka commitiin liittyy mutta mitä github ei tunnista osoitteeksesi.

![](https://github.com/mluukkai/ohtu2017/raw/master/images/commit2.png)

Lisää osoite _settings_-valikosta:

![](https://github.com/mluukkai/ohtu2017/raw/master/images/commit3.png)