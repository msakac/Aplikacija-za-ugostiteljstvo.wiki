# Metoda razvoja
Metoda razvoja koju smo odabrali za razvoj informacijskog sustava je vodopadni model. Razlog odabira vodopadnog modela je zato jer je to jedan od najboljih pristupa razvoju IS-a te prikazuje postepeni razvoj same aplikacije od početne do završne faze. U prvoj fazi prikupljaju se informacije te se analiziraju zahtjevi sustava i korisnika. U drugoj fazi definira se poslovna logika te se izrađuju modeli koji će biti korišteni za izradu aplikacije. Modeli koji će biti izrađeni su ERA model, dijagrami slučajeva korištenja, dijagrami aktivnosti, dijagrami klasa te dijagrami slijeda. Nakon štu su svi dijagrami izrađeni, prelazi se na fazu implementacije u kojoj se na temelju dijagrama iz prethodne faze izrađuju klase, popunjava se baza podataka početnim podacima te se povezuje sa klasama i kreira se korisničko sučelje. Završetkom implementacije prelazi se na fazu testiranje u kojoj se aplikacija detaljno testira kako bi se pronašle sve greške i iste uklonile. U zadnjoj fazi informacijski sustav je spreman za isporuku korisniku te se po potrebi održava.
#  Specifikacija softverskih zahtjeva
## Uvod
U ovom dijelu ukratko će biti objašnjenja svrha ove dokumentacije, pristup dokumentaicji i opseg aplikacije.
### Svrha
Svrha ove dokumentaciju su detaljno razređeni problemi domene aplikacije te rješenja koja odgovaraju i na efikasan način rješavaju te probleme. 
### Pristup
Pristup specifikaciji softverskog zahtjeva imat će voditelji projekta, programeri, testeri tj. svi koji sudjeluju u izradu programskog rješenja. Naravno specifikacije su također dostupne krajnijim korisnicima koji će uostalom i koristiti ovu aplikaciju.
### Namjena aplikacije
Aplikacija za  ugostiteljtvo je aplikacija koja korisnicima pri svom radu u ugostiteljskom objektu omogućuje izradu računa, pregledavanje stanja skladišta, dodavanje količine artikala na skladište, pregledavanje i dodavanje popisa zaposlenih i artikala te za pregled prometa ugostiteljskog objekta tijekom radnog dana ili odredenog razdoblja.
### Ciljani korisnici
Aplikacija je namjenjena vlasniku ugostiteljskog objekta te njegovim zaposlenicima.
### Opseg
Aplikacija služi kao sučelje koje u radu sa bazom podataka s kojom je povezana omogućuje upravljanje sredstvima koje koristi 
ugostiteljski objekt. Sa ovom aplikacijom je omogućena potpuna kontrola nad resursima što uključuje dodavanje novog, ažuriranje i brisanje
postojećeg. Svaka promjena podataka resursa se pohranjuje u bazu podataka te se software automatski osvježava
kako bi prikazao najnovije podatke. Glavna funkcionalnost aplikacije temelji se na izradi računa i pregledu izdanih računa te praćenju količine proizvoda na skladištu. Također administrator ima mogućnost ažuriranja, dodavanja ili brisanja korisnika i artikala. Osim toga svim korisnicima je omogućena dodatna pomoć koja se prikazuje pritiskom na F1.

## Opis aplikacije
### Funkcionalnost aplikacije
Funkcionalnost aplikacije možemo podijeliti u tri djela: prijava, izrada računa te izvješća. 
Prilikom startanja aplikacije korisnik se mora prijaviti sa svojim korisničkim podacima kako bi imao pristup glavnom dijelu aplikacije. Uz korisnički račun vežu se računi.
Sama svrha ove aplikacije je manevriranje računima. Svaki korisnik može izraditi račun odabirom ponuđenih artikala te spremiti taj račun ili odustati.
Pregledom izvješća moguće je pregledavati sve izdane račune te izrađivati izvješća i predvidjeti prodaju. 
### Korisnički zahtjevi
Pristup aplikaciji dostupan je isključivo korisniku koji koji ima korisničke podatke za prijavu u aplikaciju.
Zaposlenik koristi aplikaciju na način da može izrađivati račune, naplatiti račune, brisati ralune, upravljati stanjem 
skladišta.
Vlasnik ima sve privilegije kao i zaposlenik sa dodatkom da može upravljati korisnicima i artiklima.
### Ograničenja
Aplikacija zahtjeva rad s bazom podataka kako bi ispravno radila. Aplikacije zahtjeva instaliran .NET Framework na računalu te je dostupna samo na Windows operacijskim sustavima.
### Specifični zahtjevi

Funkcionalnosti aplikacije su sljedeće:
1.	Prilikom pokretanja aplikacije otvara se forma za unos korisničkih podataka. Korisnik koji želi koristiti aplikaciju mora imati korisničke podatke tj. korisničko ime i lozinku pomoću kojih će pristupiti samim funkcionalnostima aplikacije.
2.	Aplikacija treba korisniku omogućiti izradu računa, pregled stanja skladišta, pregled stanja blagajne te pregled stanja prodaje.
3.	Aplikacija administratoru mora još omogućiti upravljanje korisnicima te upravljanje artiklima.
4.	Na glavnoj formi aplikacije korisnik odabire artikle koje želi staviti na račun, može povećavati ili smanjiti količinu artikla na računu, obrisati artikle sa računa te izdati račun. Sa strane se nalazi izbornik kojim se korisnik može preusmjeriti na forme za pregled stanja skladišta, pregled stanja blagajne, pregled izvješća o prodaji te se odjaviti iz aplikacije. Administratoru će u izborniku biti vidljive još dvije kratice koje će otvarati forme za upravljanje korisnicima i upravljanje artiklima. 
5.	Na formi skladišta korisniku su vidljivi svi artikli koji se trenutno nalaze na skladištu, njihova jedinična cijena, količina, ukupna cijena te su posebno označeni artikli kojima je količina na skladištu pala ispod alarmne količine. Također kad dobavljač dostavi neki artikl korisnik može povećati količinu tog artikla na skladištu.
6.	Na formi blagajne vidljiv je sav promet tekućeg dana, tj. broj izadnih računa, broj prodanih artikala i stanje blagajne.
7.	Na formi izvješća korisnik može vidjeti sve filtiranjem pomoću datuma ili pomoću artikla vidjeti količina prometa, količina prodanih artikala te pregled svih računa te je moguće brisanje računa koji su pogrešno unešeni.
8.	Na formi upravljanje korisnicima administratoru vidljiv je popis svih korisnika koji mogu pristupiti aplikaciji. Dostupne su opcije ažuriranje, brisanja ili dodavanja novog korisnika. Pritiskom na nekog od korisnika, on se može obrisati ili ažurirati. Ažuriranjem korisnika otvara se nova forma u kojoj se podaci mogu mijenjati. Klikom na dodavanje također se otvara forma u koju se unose podaci o korisniku.
9.	Na formi upravljanje artiklima administratoru je vidljiv popis svih artikala. Dostupne su opcije ažuriranje, brisanja ili dodavanja novog artikla. Pritiskom na neki od artikla, on se može obrisati ili ažurirati. Ažuriranjem artikla otvara se nova forma u kojoj se podaci artikla mogu mijenjati. Klikom na dodavanje također se otvara forma u koju se unose podaci o novom artiklu.
10.	Na svim formama dostupna je korisnička interaktivna pomoć pritiskov na tipku 'F1'.

# Projektni plan

## Projekti tim
Projektni tim sastoji se od dva člana, Borna Rosandić i Martin Sakač koji su zajednički izradili svu potrebnu dokumentaciju na temelju korisničkih zahtjeva, izradili sve potrebne dijagrame i bazu podataka te implementirali u programski kod i izradili korisničko sučelje. Ispod je vidljiv popis poslova za koje je određeni član odgovoran:

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/zadaci_clanova.PNG)
## Plan projekta
Plan projekt izrađen je pomoću programa ProjectLibre. Dodana su 2 resursa tipa radnici (članovi) te smo im definirali cijene po satu (cca 70kn/h). Te resurse smo koristili za izvršenje zadataka kako bi na kraju dobili ukupno vremensko trajanje projekta i neto cijenu rada.
Slika ispod prikazuje projektni plan i zaduženje svakog člana po fazi te trajanje rada.

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/projektni_plan.PNG)

### Prikaz radnih sati i zaduženja - Borna Rosandić

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/borna_radni_sati.PNG)

### Prikaz radnih sati i zaduženja - Martin Sakač

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/martin_radni_sati.PNG)

### Gantogram

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/gantogram.PNG)

### Proračun projekta
Proračun projekta automatski je generiran iz izrađenog plana projekta unutar alata ProjectLibre.

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/budzet_projekta.PNG)

### Ponuda
![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/ponuda.PNG)
# Specifikacija dizajna programskog proizvoda
## ERA model
Na ERA dijagramu prikazani su entiteti sa kojima će aplikacija komunicirati. ERA model sadrži 5 jakih entiteta i 1 slabi, a to su: Korisnik, Uloga_korisnika, Racun, Artikl, Tip_artikla te slabi entitet Stavke_racuna. U modelu je jedna veza M:N(više-više) između entiteta Racun i Artikl te je tako kreiran entite Stavke_racuna. U tablici Uloga_korisnika zapisane su uloge administrator i korisnik. Jedna od tih uloga dodjeljuje se korisniku. U tablici artikl zapisani su svi artikli koji su dostupni. Svakom artiklu je pridružena je vrijednost tipa artikla(topli napitak, sok, alkoholno piće..). U tablici račun pohranjivat će se svi računi. U računu biti će vidljivo koji je korisnik napravio taj račun, te se svi artikli koji su bili na tom računu zapisuju u tablicu Stavke_racuna zajedno s Id-om računa. 

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/era_final.png)
## Use case dijagrami
### Use case - Korisnik

Use case dijagram ili dijagram korištenja koristimo kako bi prikazali sve načine na koje korisnik može imati interakciju sa aplikacijom. Korisnik se može prijaviti u aplikaciju. Nakon uspješne prijave korisnik može pristupiti izradi računa, izvješćima, blagajni i skladištu. Prijelazom na skladište korisnik može dodati količinu za određeni artikl. U izvješćima korisnik može obrisati račun koji je nepotreban ili je pogrešno kreiran. Kod izrade račun korisnik može dodati, brisati, vidjeti i ažurirati količinu nekog artikla na računu. Osim toga taj račun može i spremiti.

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/use_case_korisnik.png)

### Use case - Administrator

Administrator može obavljati sve radnje kao i korisnik. No još dodatno može pristupiti korisnicima i artiklima. Prijelazom na korisnike, administrator može vidjeti sve korisnike, kreirati novog korisnika, obrisati ili ažurirati postojećeg korisnika. Prijelazom na artikle, administrator može vidjeti sve artikle, kreirati novi artikl, obrisati ili ažurirati postojeći artikli.

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/use_case_admin.png)
## Dijagrami aktivnosti
### Prijava
Prilikom pokretanja aplikacije prikazuje se forma za prijavu. Kako bi korisnik imao pristup glavnoj funkcionalnosti aplikacije potrebno je prijaviti se. Potrebo je upisati korisnicko ime i lozinku te pritisnuti tipku prijava. Prilikom pritiska na prijavu provjerava se da li su uneseni svi podaci. Ukoliko neki dio nije unešen ispisuje se poruka korisniku te se ponovno traži upis svih podataka. Ukoliko su podaci upisani, provjerava se da li taj korisnik uopće postoji u bazi. Ako korisnik nije pronađen ispisuje se upozorenje te se ponovno traži unos korisničkih podataka. Inače forma za prijavu se zatvara te se prikazuje glavna forma.

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/ad_prijava.png)
### Upravljanja korisnicima
Dijagram aktivnosti upravljanj korisnicima prikazuje 3 načina na koje administrator može upravljati pojedinim korisnikom. Putem forme na kojoj su vidljivi korisnici, može odabrati jednog od korisnika te ga može izbrisati ili ažurirati otvaranjem iste forme kao i za dodavanje samo što su podaci popunjeni te ih administrator može promijeniti i spremiti. Također može dodati novog korisnika klikom na dodaj korisnika te se otvara forma za dodavanje korisnika. Unosom podataka kreira se novi korisnik u bazi podataka.

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/ad_upr_korisnicima.png)

### Upravljanja artiklima
Dijagram aktivnosti upravljanja artiklima prikazuje 3 načina na koje administrator može upravljati pojedinim artiklom. Putem obrasca za uređivanje artikla može se odabrati opcija za dodavanje novog artikla, opcija za ažuriranje postojećeg te opcija za brisanje odabranog artikla. Ova aktivnost prolazi kroz 2 čvora odluke , prvi kako bi eliminirali opciju za kreiranje ako ju ne želimo te odabiremo željeni artikl i drugi kako bi definirali želimo li izmjeniti ili izbrisati odabrani artikl. Svi ostali atributi i veze između entiteta vidljivi su u nastavku na ERA modelu.

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/ad_upr_artiklima.png)

### Izradu računa
Dijagram aktivnosti zaz izradu računa opisuje proces od unosa narudžbe korisnika do stvaranja računa i pohrane istog u bazu podataka. Korisnik može filtrirate artikle prema tipu artikla. Odabire artikle koje želi staviti na račun. Ukoliko su podaci na računu neispravni, korisnik dodaje ili oduzima količinu artikla na računu, briše artikl sa računa ili stvara novi račun. Ukoliko su svi podaci na računu ispravni korisnik sprema račun te se taj račun sprema zajedno sa svim artiklima na računu u bazu podataka.
 
![](https://github.com/foivz/r20--msakac-brosandic/blob/7051f732077fa8a4bdbb312b21392f6e93e6102d/Documentation/ad_izrada_racuna.png)

### Izvješća prodaje
Otvaranjem taba za prikaz izvješća prodaje tj. računa prikazuju se svi računi od prvog kreiranog računa. Računi se mogu filtrirati prema računu, korisniku i ukupno. Ukliko se odabere neki od filtera, ponovno se prikazuju podatki. Odabirom nekog od računa možemo izbrisati taj račun.

![](https://github.com/foivz/r20--msakac-brosandic/blob/7051f732077fa8a4bdbb312b21392f6e93e6102d/Documentation/ad_izvjesca.png)

### Blagajna
Otvaranjem forme za prikaz blagajne vidljivi su nam računi tekućeg dana. Klikom na neki od računa prikazuju se artikli koji su na navedenom računu.

![](https://github.com/foivz/r20--msakac-brosandic/blob/7051f732077fa8a4bdbb312b21392f6e93e6102d/Documentation/ad_blagajna.png)

## Dijagram klasa
Dijagram klasa pokazuje kako su međusobono povezane sve klase koje se koriste u sustavu. Prilikom uspješne prijave u aplikaciju dohvaća se objekt Korisnik iz klase KorisnikRepository. Klasa KorisnikRepository kao i sve Repository klase koriste klasu Database. Naime, prilikom prvog poziva kreira se instanca klase Database te se ta instanca koristi kod svakog poziva klase Database te je ta klasa dakle singleton. Nadalje, kod prvog poziva klase KorisnikRepository ili kod bilo koje druge Repository klase, ukoliko je Lista objekata(Korisnik, Racun, Artikl, TipArtikl, StavkeRacuna) prazna, poziva se funkcija unutar klase koja dohvaća podatke i kreira iz tih podataka objekte klasa. Sve klase Repository su statičke klase tj. ne mogu se instancirati. Koriste se kako bi mogli raditi operacije pretraživanja, dodavanja, brisanja i ažuriranja nad listama objekata te nad bazom podataka uz klasu Database. Klasa Artikl u sebi sadrži objekt klase TipArtikla kako bi smo mogli raspoznati o kojem se tipu artikla radi. Klasa Račun u sebi sadrži objekt klase Korisnik kako bi znali koji je korisnik izradio račun. Klasa StavkeRačuna koristi objekte klasa Račun i Artikl.

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/dijagram_klasa.png)

## Dizajn arhitekture
Arhitektura ove aplikacije je složena na način da sve funkcionalnosti imamo u jednoj formi i one su odvojene tabovima. Sve funkcionalnosti iz dijagrama možemo vidjeti na samoj formi, a forme za dodavanje artikla i korisnika možemo vidjeti te pritiskom na gumb Dodaj korisnika ili Dodaj artikl.

### Forma za login

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/login.png)

### Tab Izbornik

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/izbornik.png)

### Tab Izrada računa

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/izrada%20racuna.png)

### Tab Skladište

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/skladiste.png)

### Tab Blagajna

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/blagajna_final.PNG)

### Tab Izvješća

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/izvjesca.png)

### Tab Korisnici

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/korisnici.png)

### Tab Artikli

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/artikli.png)

### Tab Help
![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/help.png)

### Forma za dodavanje artikla

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/artikl_dodavanje.png)

### Forma za dodavanje korisnika

![](https://github.com/foivz/r20--msakac-brosandic/blob/master/Documentation/korisnik_dodavanje.png)
