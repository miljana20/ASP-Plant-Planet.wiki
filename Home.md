
![image](https://github.com/miljana20/ASP-Plant-Planet/assets/87268657/04bd7bff-7199-42e6-b0f0-51004e235230)
PlantPlanet je baza koja predstavlja prodavnicu biljaka sa mogućnošću poručivanja proizvoda.

Vecina funkcionalnosti kao što su unos, ažuriranje i brisanje je dozvoljeno samo autorizovanim korisnicima, dok je neautorizovanim korisnicima dozvoljeno samo pregledanje kako proizvodatako i njegovih specikacija.

Popunjavanje baze podataka je realizovano pomocu ValueController-a koriscenjem metoda POST. Realizovana je paginacija prilikom listanja entiteta iz svih tabela. Pracenje svih aktivnosti je realizovano preko Log tabele u bazi. Uradjen je i upload fajlova koji se smesteni u folder users images prilikom unosa.

Funkcionalnost:


Users:
* registracije neautorizovanog korisnika
* prikaz svih korisnika uz pretragu
* prikaz jednog korisnika po ID-u
* brisanje korisnika
* azuriranje korisnika

Role:
* prikaz svih uloga uz pretragu
* prikaz jedne uloge po ID-u

Durability:
* prikaz svih kategorija durability uz pretragu
* prikaz jedne kategorije durability po ID-u
* dodavanje nove kategorije durability uz validaciju
* azuriranje kategorije durability
* brisanje kategorije durability

Species:
* prikaz svih kategorija species uz pretragu
* prikaz jedne kategorije species po ID-u
* dodavanje nove kategorije species uz validaciju
* azuriranje kategorije species
* brisanje kategorije species

Habitat:
* prikaz svih kategorija habitat uz pretragu
* prikaz jedne kategorije habitat po ID-u
* dodavanje nove kategorije habitat uz validaciju
* azuriranje kategorije habitat 
* brisanje kategorije habitat 

Plant:
* prikaz svih biljaka uz pretragu
* prikaz jedne biljke po ID-u
* dodavanje nove biljke uz validaciju
* azuriranje biljke
* brisanje biljke

Cart:
* prikaz svih korpi uz pretragu
* prikaz jedne korpe po ID-u
* dodavanje nove korpe uz validaciju
* azuriranje korpe u vidu pravljenja porudžbine setovanjem statusa na "true"
* brisanje korpe

CartPlant:
* dodavanje novog proizvoda u već postojeću korpu uz validaciju
* brisanje proizvoda iz korpe

LogEntries
* prikaz svih logova uz mogucnost pretrage po actor-u, datumu i imenu slucaja