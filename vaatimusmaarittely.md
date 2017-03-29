# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

Karo antoi meille tehtäväksi suunnitella vaatimukset opsikelija päätötyö arvionti järjestelmään. Hän on tehnyt pienen esimerkki sivuston, jossa selitti sivun toiminnan. Tällä pyritään automatisoimaa päättötyö arvostelun paperi sodan.

### Palvelukuvaus

Automatisoitu järjestelmä jossa arvioidaan päättötyö opettajien, opiskelijan ja vertaisarvioijan mukaan. Enismmäiseksi tämä päättötyö menee sähöpostitse ensimmäiselle opettajalle, joka tarkistaa raportin ja antaa neuvoja kunnes raportti on valmis seuraavalle opettajalle luettavaksi ja vertaisarvioijalle. Kaikkien luettua sähköposti ohjaa arvioijan arviointi lomakkeeseen, jossa annetaan arvio päättötyöstä ja saadaan tulostettua paperilla arvionti sekä päättötyö.

## Asiakastarina

Opiskelija aloittaa päättötyön ja alkaa työstämään raporttia jonka hän syöttää järjestelmään. Päättötyön koulutusvastaava huomaa ja tarkistaa tilanteen. Tästä hän voi huomata vikoja ja antaa opiskelijalle "tämä on ihan surkea kohta korjaa tämä". Opiskelija saa sähköpostiin korjaus ehdotuksen ja korjaa sen. Opiskelija jatkaa työstämistä hiki hatussa ja luulee olevansa valmis. Opettajalta kuitenkin tulee kaksi sivua korjaus ehdotuksia. Opiskelija jälleen menettää yöunet ja raataa päättötyön parissa. Opiskelija saa korjattua virheet ja opettaja hyväksyy myös muutokset ja päättötyön. Tämän jälkeen päättötyö menee toiselle koulutusvastaavalle ja tarkistaa. Vastaava ei huomaa mitään virhettä. Päättötyö etenee kaikille(opiskelija, vastaavat ja vertaisarvioija) sähköpostilla luettavaksi, jossa on myös mukana linkki arviointilomakkeeseen. Arviointilomakkeiden täytettyä järjestelmä laskee keskiarvon ja antaa tulokset, jotka tarkastetaan vastaavan toimesta.


## Sidosryhmät ja profiilikuvaukset

![SidosryhmäKartta](https://i.imgur.com/oTG41Vw.png)

### Profiilikuvaus
### Opiskelija
Pertti Pallokala

Pertti on 27-vuotias ahkera opiskelija, jolla on tulossa opiskelut päätökseen. Pertti kuitenkin on hyvin ahdistunut kun kaikki projektit pitäisi olla valmiita, mutta ei ole saanut mitään aikaiseksi.

### Ohjaaja

Antti Kuulakallo

Antti on ollut samassa työssä jo 30-vuotta, eikä häntä kiinnosta mikään enään. Antti on jo miettimissä vain eläkettä, kuinka hän makaa auringon lämmössä palmun alla.

### Vertaiarvoija

Justus Hupiukko

Justus on kunnon hupiukko eikä häntä kiinnosta tehdä mitään. Hupiukko on jo kuudennetta vuotta koulussa. Tykkää kyllä käydä opiskelija bileissä.

### Hacekerman

????? hacker

Häntä ei edes tunnisteta internetissä. Kulkee salanimellä xXxsnipergodxXx. Häntä ei juurikaan pelätä, koska ainut mitä on onnistunut on kaataa minecraft serveri. Tästä kyllä nuorempi sukupolvi suuttui.

### Koulutusvastaava

Tuulikki Tammenterho

Tuulikki on liian pirteä opettaja, jota kaikki vihaa. Tuulikki kuitenkin rakastaa työtään ja vetää kaikki yli innokkaasti.


## Asiakaspolku

![Asiakaspolku](http://i.imgur.com/eG2ibu1.png)

## Yleiset käyttötapaukset (General Use Cases)

### Use case 1
![Use case1](http://i.imgur.com/xcIWCuu.png)

### Use case 2

![Use case1](http://i.imgur.com/PPnpdZZ.png)



## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Tieto on saatava sähköpostitse kaikille osallisina oleville | Viestintä | ?? | 
| GENREQ002 | Kaikkien täytyy antaa arvio | Hallinta | ?? | 
| GENREQ006 | Opiskelija voi lähettää uuden päätötyön milloin vain | Hallinta | ?? | 
| GENREQ006 | Opiskelija voi lähettää mistä vain uutta tietoa | Hallinta | ?? | 
| GENREQ006 | Ohjaajat ja vastaava voi hallita osallisia | Hallinta | ?? | 
| GENREQ006 | Ohjaajalla ja vastaavalla täytyy olla opiskelijan tiedot nähtävissä | Hallinta | ?? | 



## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ006 | Järjestelmä on saatavilla mistä vain | Hallinta | ?? | 

### Suorituskyky? (Performance)



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ003 | Kaikki täytyy toimia sulavasti | Suorituskyky | ?? | 
| GENREQ004 | Tiedot ei saa hukkua matkalla | Suorituskyky | ?? | 

### Luotettavuus?



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 


### Tietoturva?


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ006 | Tunnistautumine opiskelijatunnuksilla | Tietoturva | ?? | 
| GENREQ005 | Tiedot ei saa päätyä vääriin käsiin | Tietoturva | ?? | 

## Palvelu MockUp-prototyyppi

https://ninjamock.com/s/DWLGL


### Dokumentit, standardit ja lähteet




*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 