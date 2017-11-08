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

* product backlog 
  * backlog on DEEP (storyjä ei tarvitse estimoida)
* sprintin 1 backlog
  * sprintiin valitut user storyt jaettu teknisen tason taskeiksi
  * päivittäinen jäjellä oleva työmäärä arvioitu taskeittain
  * burndown-käyrä olemassa
  * jokaiseen taskiin on merkitty sen tekijä(t)
* sprintiin 1 valittujen storyjen hyväksymisehdot kirjattu
* testaus
  * toteutettua koodia on yksikkötestattu kohtuullisella tasolla
  * ainakin jossain storyssä hyväksymäehtojen testausta (cucumber)	
* jatkuva integraatio
  * koodi githubissa
  * travis suorttaa ainakin yksikkötestit
* toteutus
  * ainakin _yksi_ sprintin tavoitteeseen sovituista storyistä toteutettu Definition of donen mukaisella tasolla
* työtä tehty tasaisesti
  * kaikki ei saa olla yhtenä päivänä tehty
* toimiva, demossa näytettävä versio on _tagatty_ (tagilla sprintti1) ja siitä on luotu GitHubiin [release](https://help.github.com/articles/creating-releases/). Jos kyseessä ei ole websovellus, releaseen liitetään projektin ajettava jar-tiedosto
* github readme:
  * readmesta löytyy linkki backlogeihin
  * definition of done kirjattu eksplisiittisesti 
  * linkki travisiin ja sovellukseen jos kyse web-sovelluksesta

## commitit kadoksissa

Jos committisi yhteydessä näkyy (gitin email-osoitteen konfiguroinnista huolimatta) harmaa symbooli kuten seuraavista alempi

![](https://github.com/mluukkai/ohtu2017/raw/master/images/commit1.png)

Klikkaa harmaan commitin nimeä katso mikä on email-osoite, joka commitiin liittyy mutta mitä github ei tunnista osoitteeksesi.

![](https://github.com/mluukkai/ohtu2017/raw/master/images/commit2.png)

Lisää osoite _settings_-valikosta:

![](https://github.com/mluukkai/ohtu2017/raw/master/images/commit3.png)