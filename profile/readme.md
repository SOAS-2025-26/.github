# Servisno orijentisana arhitektura sistema 2025/26

## Projektni zadatak

## Aplikacija za razmenu običnih(fiat) i crypto valuta



## Obavezne tehnologije za izradu projekta:

### Maven

### Java programski jezik

### Docker

### H2 in-memory baza podataka

### Angular ili React framework

Za realizaciju ove aplikacije neophodno je napraviti sledeće mikroservise:

## Naming server (Obavezan mikroservis)

Mikroservis koji predstavlja Eureka server, svi mikroservisi u okviru aplikacije moraju biti registrovani na spomenuti server.

Preporučeni port na kome se mikroservis pokreće: 8761

## Users service (Obavezan mikroservis – 5 bodova)

Mikroservis koji komunicira sa H2 bazom podataka u okviru koje se čuvaju podaci o korisnicima aplikacije. Za svakog korisnika se beleži id,email adresa, lozinka i uloga. Svaki korisnik može da poseduje samo jednu od sledećih uloga: OWNER,ADMIN,USER.

Ovlašćenja datih uloga su navedena u okviru svakog mikroservisa.

Ovaj mikroservis treba da obezbedi i funkcionalnosti dodavanja novih kao i ažuriranje i brisanje postojećih korisnika.



Autorizacija:

OWNER može da dodaje, ažurira i briše sve korisnike

ADMIN može da dodaje i ažurira korisnike sa ulogom USER

USER nema pristup ovom servisu

U sistemu može postojati samo jedan korisnik sa ulogom OWNER. Preporučeni port na kome se mikroservis pokreće: 8770





## Currency exchange

Mikroservis koji komunicira sa eksternim API servisom kako bi pribavio kurseve za razmenu običnih fiat valuta.

Autorizacija:

Korisnik sa bilo kojom ulogom može da pristupi ovom servisu

Preporučeni port na kome se mikroservis pokreće: 8000



## Currency conversion (5 bodova)

Mikroservis koji predstavlja end-point korisničkih zahteva za razmenu fiat valuta. Prilikom korisničkog zahteva ovaj mikroservis identifikuje količinu valute za razmenu i vrši  proveru korisničkih sredstava na odgovarajućem računu (bank account) – ukoliko korisnik poseduje dovoljnu količinu sredstava vrši se razmena valuta na osnovu postojećeg kursa koji se dobija komunikacijom sa currency-exchange mikroservisom. Ovaj servis dozvoljava razmenu valuta koje su dostupne na korisnikovom računu u bilo koju valutu koja je dostupna na eksternom API-ju, što shodno izaziva izmene na korisnikovom bankovnom računu.

Rezultat uspešnog izvršavanja ovog servisa je prikaz stanja bankovnog računa odgovarajućeg korisnika, nakon izvršene razmene valuta, uz dodatak String-a u kojim se opisuje rezultat transakcije (npr. Uspešno je izvršena razmena EUR: 100 za RSD:11700).

Autorizacija:

OWNER ne može da pristupi datom servisu

ADMIN ne može da pristupi datom servisu

USER je autorizovan za upotrebu datog servisa

Preporučeni port na kome se mikroservis pokreće: 8100



## Bank account (5 bodova)

Mikroservis koji komunicira sa H2 bazom podataka u okviru koje se nalaze podaci o korisničkim bankovnim računima -  koji nose informaciju o količini svake fiat valute koje vlasnik računa poseduje. Strukturalno data tabela bi trebalo da nosi informaciju o ID-u, e-mail adresi korisnika, kodu valute koje korisnik poseduje kao i o količini te valute.

Bankovni računi su dozvoljeni samo za korisnike sa ulogom USER. E-mail adresa mora da bude jedinstvena i mora da se poklapa sa email-om korisnika iz users-service-a.

Ukoliko se u users-service-u doda novi korisnik sa ulogom USER, automatski se za njega kreira bankovni račun sa stanjem 0 za valutu EUR. Brisanje korisnika u Users servisu mora da dovede do automatskog brisanja korisnikovog računa.

Ovaj mikroservis mora da obezbedi funkcionalnosti pregledanja, dodavanja, ažuriranja i brisanja računa.

Autorizacija:

OWNER nije autorizovan za korišćenje datog servisa

ADMIN može da dodaje, ažurira i pregleda sve bankovne račune

USER može da pregleda samo svoj račun



Ukoliko je tokom korišćena aplikacije izbrisan korisnik sa ulogom USER koji poseduje bankovni račun, tom prilikom se briše i bankovni račun sa odgovarajućim email-om.

Preporučeni port na kome se mikroservis pokreće: 8200



## Crypto wallet (5 bodova)

Mikroservis koji komunicira sa H2 bazom podataka u okviru koje se nalaze podaci o korisničkim kripto novčanicima -  koji nose informaciju o količini svake kripto valute koje vlasnik novčanika poseduje. Strukturalno data tabela bi trebalo da nosi informaciju o ID-u, e-mail adresi korisnika, kodu kritpo valute koje korisnik poseduje kao i o količini te valute.

Novčanici su dozvoljeni samo za korisnike sa ulogom USER. E-mail adresa mora da bude jedinstvena i mora da se poklapa sa email-om korisnika iz users-service-a.

Ukoliko se u users-service-u doda novi korisnik sa ulogom USER, automatski se za njega kreira bankovni račun sa stanjem 0 za kritpo ETH. Brisanje korisnika u users-servisu mora da dovede do automatskog brisanja korisnikovog novčanika.

Ovaj mikroservis mora da obezbedi funkcionalnosti pregledanja, dodavanja, ažuriranja i brisanja novčanika.

Autorizacija:

OWNER nije autorizovan za korišćenje datog servisa

ADMIN može da dodaje, ažurira i pregleda sve novčanike

USER može da pregleda samo svoj račun



Ukoliko je tokom korišćena aplikacije izbrisan korisnik sa ulogom USER koji poseduje novčanik, tom prilikom se briše i novčanik sa odgovarajućim email-om.



Preporučeni port na kome se mikroservis pokreće: 8300

## Crypto exchange (5 bodova)

Mikroservis koji komunicira sa eksternim API servisom kako bi pribavio kurseve za razmenu crypto valuta. Dozvoljeno je koristiti API po izboru, trebalo bi da podržava najveće crypto valute.

Autorizacija:

Korisnik sa bilo kojom ulogom može da pristupi ovom servisu

Preporučeni port na kome se mikroservis pokreće: 8400





## Trade service (15 bodova)

Mikroservis koji obezbeđuje funkcionalnosti razmene običnih(fiat) i crypto valuta.

Opis funkcionalnosti:

Razmena crypto u crypto – Ovaj servis dozvoljava razmenu crypto valuta na osnovu kurseva koje dostavlja crypto-exchange servis. Ova funkcionalnost dozvoljava razmenu iz crypto valuta dostupnih na korisnikovom novčaniku u bilo koju drugu crypto valutu dostupnu preko crypto-exchange servisa.

Razmena fiat u crypto – Sa bankovnog računa se oduzima odgovarajuća svota fiat valute, ukoliko postoji dovoljna količina iste, nakon čega se na osnovu kursa razmene između fiat i crypto valuta,  povećava svota željene crypto valute na novčaniku. Crypto valute je moguće kupovati                                         samo uz USD(američki dolar) i EUR(euro), ukoliko se u zahtevu nalazi neka druga valuta izvršava se razmena prosleđene valute u dolar ili euro kroz currency-conversion servis pa tek onda spomenuta razmena u crypto.

Razmena crypto u fiat – Sa novčanika se oduzima odgovarajuća svota crypto valute, ukoliko postoji dovoljna količina iste, nakon čega se na osnovu kursa razmene između fiat i crypto valuta,  dodaje odgovarajuća svota željene fiat valute na bankovnom računu. Crypto valute je moguće razmeniti samo za USD(američki dolar) i EUR(euro), ukoliko se u zahtevu nalazi neka druga fiat valuta izvršava se razmena prosleđene crypto valute u dolar ili euro pa tek onda spomenuta razmena u željenu fiat valutu kroz currency-conversion servis.

Rezultat uspešnog izvršavanja ovog servisa jeste prikaz:

Stanja bankovnog računa korisnika ukoliko se crypto valuta pretvara u fiat valutu uz dodatak String-a koji predstavlja izveštaj o transakciji (slično kao u currency-conversion mikroservisu).

Stanja korisničkog crypto novčanika ukoliko se fiat valuta pretvara u crypto valutu ili crypto u crypto, uz  dodatak String-a koji predstavlja izveštaj o transakciji (slično kao u currency-conversion mikroservisu).

Autorizacija:

OWNER ne može da pristupi datom servisu

ADMIN ne može da pristupi datom servisu

USER je autorizovan za upotrebu datog servisa

Preporučeni port na kome se mikroservis pokreće: 8600



## API Gateway (Obavezan mikroservis)

Mikroservis koji predstavlja ulaznu tačku aplikacije, ka njemu se šalju svi korisnički zahtevi. API Gateway mora biti pokrenut na portu 8765.

Korisnički zahtevi ka određenim mikroservisima moraju da imaju sledeću formu:

### localhost:8765/currency-conversion?from=X&to=Y&quantity=Q

Zahtev za razmenu običnih(fiat) valuta, Q predstavlja količinu X valute koja se razmenjuje za Y valutu

### localhost:8765/trade-service?from=X&to=Y&quantity=Q

Zahtev za razmenu valuta, Q predstavlja količinu X valute koja se razmenjuje za Y valutu.

Na nivou API-Gateway-a je obavezna implementacija basic autentikacije, bez spomenute implementacije mikroservis se smatra neodrađenim!



## 10.       Service Library i Util zavisnosti (10 bodova)



Zavisnosti koje sadrže pomoćne komponente za funkcionisanje aplikacije.

U okviru Service Library projekta je obavezno deklarisanje svih servisa, feign proxy-ja, data transfer objekata (dto) i ostalih pomoćnih komponenti ukoliko postoje.

Util projekat služi za postavke globalnog upravljanja izuzecima za sve mikroservise. U okviru global exception handler-a je neophodno obraditi sve potencijalne izuzetke koji se mogu pojaviti u prethodno navedenim mikroservisima sa glavnim fokusom na izuzetke koji nastaju izvršavanjem poslovne logike. Svaki izuzetak je potrebno obraditi na način kojim se korisniku vraća statusni kod i jasno tekstualno objašnjenje greške, stack-trace se smatra neobrađenim izuzetkom.



## Docker (15 bodova):

Neophodno je napraviti slike (image) za sve predate mikroservise

Napravljene slike postaviti na repozitorijum koji pripada vašem korisničkom nalogu u okviru Docker hub-a , okačene slike moraju imati latest tag

Kreirati docker-compose.yaml fajl putem koga se pokreće kompletna aplikacija u okviru Docker-a

Nije potrebno dokerizovanje front-end dela aplikacije





## Korisnički interfejs (30 bodova)

Funkcionalnost aplikacije predstaviti putem korisničkog interfejsa koji se realizuje putem React ili Angular framework-a. Dati interfejs bi trebalo da predstavi funkcionalnosti svih kreiranih servisa izuzev naming-server-a i api-gateway-a. Sve funkcionalnosti izuzev currency-exchange i crypto-exchange bi trebalo da stoje iza Login stranice, odnosno, samo ulogovani korisnici mogu da ih koriste.



## Dodatne specifikacije (5 bodova)

U okviru trade mikroservisa implementirati fault tolerance mehanizam (circuit breaker ili retry)



## Predaja projekta:

Celokupan kod aplikacije se predaje na repozitorijum koji vam je     	dodeljen u okviru sledećeg classroom-a:  https://github.com/SOAS-2025-26

U okviru GitHub repozitorijuma obavezno je dodavanje .md fajla u okviru koga se navode:

Svi funkcionalni URL-ovi (preko API-Gatewaya) za sve mikroservise

Kredencijali za sve korisnike u sistemu





## Napomene:



Nije dozvoljeno korišćenje funkcionalnosti RestTemplate-a u mikroservisima, jedini izuzetak je API-Gateway mikroservis

Komunikacija između mikroservisa mora da se odvija putem FEIGN client-a

Obavezno poštovanje database per service design obrasca

Minimum bodova koje je potrebno ostvariti kako bi projekat bio odbranjen je 51

Odbranu projekta je moguće prijaviti u bilo kom roku s tim što se prijava vrši minimalno 7 dana pred datum ispita

Za sva dodatna pitanja kao i prijavu odbrane projekta obratiti se na:

 vfficial98@gmail.com
