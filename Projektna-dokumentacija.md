# Projektna dokumentacija
## Uvod 

Cilj je napraviti projekt koji će imati funkcionalnosti potrebne za dječje vrtiće diljem Hrvatske. Aplikacija bi se primarno koristila za olakšavanje rada i interakcije između korisnika i zaposlenika dječjih vrtića. 

Glavne mogućnosti aplikacije su dodavanje djece i njihov upis u bazu podataka tj. u vrtić, evidencija dolaska djece, mogućnost dodavanja tjednih aktivnosti od strane zaposlenika vrtića koje će biti vidljive roditeljima preko aplikacije i koje će biti slane u obliku PDF-a roditeljima na mail.

Također omogućuje zaposlenicima dodavanje bilježaka za svako dijete te se taj dnevni izvještaj šalje na mail roditelja u obliku PDF-a.

Aplikacija još omogućuje i statistički pregled podataka o radu vrtića i evidencije djece u obliku grafova, tekstova, tablica i sl. 

Te na kraju aplikacija omogućuje korisnicima pretplaćivanje na podsjetnik za obavijesti koji ih obavještava za nadolazeće događaje poput priredba, izleta i sl.

_Autori: Svi članovi tima_

## Projektni plan

Projekt smo podijelili u dva veća dijela. Prvi dio je izrade dokumentacije i planiranje, dok je druga faza izrada aplikacije prema prethodno napravljenoj dokumentaciji i planovima iz prve faza.

_Autori: Svi članovi tima_

## Projektni tim

Ime i prezime | E-mail adresa (FOI) |    JMBAG   | Github korisničko ime
------------  | ------------------- | ---------- | ---------------------
Ime i prezime | fpavlis@foi.hr      | 0016131315 | FilipPavlis
Ime i prezime | iparac@foi.hr       | 0016131913 | iparac
Ime i prezime | skovacic2@foi.hr    | 0016133848 | skovacic98

_Autori: Svi članovi tima_

## Opis domene
Tetama iz vrtića je potrebna aplikacija za lakše izvođenje svakodnevnih aktivnosti vrtića. Aplikacija služi roditeljima za upis djece u vrtić, pregled aktivnosti i bilješki o djetetu, te obavijesti o novostima. Tetama služi za evidenciju dolaska djece, dodavanje aktivnosti te lakše kontaktiranje roditelja. Administrator može pristupiti statistici ili raditi izmjene u bazi podataka.

_Autori: Svi članovi tima_

## Specifikacija projekta

Oznaka | Naziv | Kratki opis | Odgovorni član tima
------ | ----- | ----------- | -------------------
F01 | Registracija/Prijava | Registracija korisnika u aplikaciju (roditelji/tete/administrator) i pristupanje aplikaciji koristeći korisničko ime i lozinku odabrano pri registraciji  | Filip Pavliš
FO2 | Upravljanje ulogama | To znači da admin svakom registriranom korisniku dodjeljuje odgovarajuću ulogu, te pojedinim ulogama odgovarajuća prava u aplikaciji. Super admin se ne može registrirati, on je definiran od strane razvojnog tima direktno u bazu. |Ivan Jure Parać
F03 | Upis/uređivanje/brisanje profila u bazu podataka | Kreirani korisnik roditelja obavlja upis djeteta sa svim njegovim potrebnim informacijama. Uređivanje/brisanje tj. izmjena profila napravljenog pri registraciji| Filip Pavliš
F04 | Evidencija dolaska djece | Evidencija dolaska djece u točno određeno vrijeme i grupu kojoj pripada | Ivan Jure Parać
F05 | Pregled i dodavanje aktivnosti | Teta izrađuje tjedne aktivnosti koje će biti vidljive roditeljima preko aplikacije, tjedne aktivnosti se šalju u obliku PDF-a ODMAH roditeljima na mail | Silvio Kovačić
F06 | Bilješke | Mogućnost dodavanja bilješka od strane teta za svako određeno dijete, te se bilješka šalje u obliku PDF-a NA KRAJU DANA u obliku skupnog izvješća za taj dan dobije na mail| Ivan Jure Parać
F07 | Statistika | Statistički podaci o radu vrtića i evidenciji djece (grafove, tekst i tablice) | Silvio Kovačić
F08 | Obavijesti | Obavijesti za događaje poput priredba, izleta i sličnog. Roditelji se mogu pretplatiti na podsjetnik za obavijesti koji ih podsjeća dan prije | Silvio Kovačić, Filip Pavliš

_Autori: Svi članovi tima_

## Tehnologije i oprema

U projektu korišten je veliki broj različitih tehnologija

1. MySQL
2. .NET
3. GitHub
4. Photoshop
5. Draw.io
6. Word
7. Visual Paradigm
8. MySQL Workbench
9. https://www.freelogodesign.org/
10. MsProject 2013

## Metodika projekta
Kako bi razvili našu aplikaciju, moramo koristiti određeni razvojni pristup, odnosno metodiku rada. Metodika rada koju mi smatramo najboljom za naš određeni projekt jest vodopadni model. Ovaj model smo odabrali zato jer najbolje prati razvoj našega projekta, vrlo je jednostavan za razumjeti, te nam omogućava da jasno podijelimo opterećenja i poslove na članove tima, definiramo rokove za razvoj funkcionalnosti te da vršimo kontrolu nad cijelim procesom razvoja.

_Autor: Silvio Kovačić_

## Vodopadni model
Vodopadni model sastoji se od 5 faza koje slijede jedna za drugom. Znači da svaka faza kreće nakon što prethodna faza završi. Tih 5 faza su redom:  planiranje, analiza i specifikacija zahtjeva, dizajn i oblikovanje, implementacija i testiranje, održavanje i poboljšavanje.

![Vodopadni model](https://cdn.discordapp.com/attachments/818129313505345560/835846848798261288/vodopadni.png)

_Autor: Filip Pavliš_

Prva faza kao što smo ranije naveli i u dijagramu pokazali jest faza planiranja. U fazi planiranja definiramo početne funkcionalnosti koje naša aplikacija treba implementirati te definiramo rokove do kada bi se koja faza trebala dovršiti i uvjete prelaska iz faze u fazu. 

Druga faza je faza analize. U fazi analize sagledavamo početni problem za koji razvijamo programsko rješenje odnosno gledamo pravi sustav i analiziramo ga kako bi sve zahtjeve i funkcionalnosti obuhvatili. Isto tako u ovoj fazi analiziramo i procjenjujemo koliko je cijeli projekt provediv te koliko su funkcionalnosti isplative. 

Sljedeća faza jest faza dizajna i oblikovanja. U ovoj fazi razrađujemo dizajn cijele aplikacije, kako će se kroz nju kretati, kako će grafički izgledati, kako će elementi biti posloženi, te dizajniramo cijelu arhitekturu na kojoj će aplikacija postojati, serveri i slično. 

Sljedeća faza je faza implementacije i testiranja. U ovoj fazi svaki član tima implementira programski kod za svoje vlastite funkcionalnosti koje smo prethodno definirali u fazi planiranja. Isto tako u ovoj fazi nakon implementacije koda cijela aplikacija se funkcijski testira da kako bi utvrdili da li su sve funkcionalnosti obuhvaćene i da li sve radi kako je originalno planirano. U slučaju pogrešaka u testiranju to isto u ovoj fazi ispravljamo. 

Nakon ove faza ide zadnja faza a to je faza održavanja i poboljšavanja. U ovoj fazi se aplikacija isporučuje naručitelju, te se tim fokusira na ispravljanje mogućih još grešaka koje su se potkrale i nisu bile uočene u fazi testiranja, ali za vrijeme korištenja aplikacije od strane korisnika eventualni bugovi koji su prijavljeni sada se rješavaju. Isto tako u komunikaciji sa naručiteljem tim i dalje poboljšava programski proizvod prema eventualnim novim zahtjevima naručitelja.

_Autor: Silvio Kovačić_

## Izrada projektnog plana

Alat koji je korišten za izradu projektnog plana je MS Project 2013. Na sljedećoj slici nalazi se plan opterećenja članova tima. Za izradu ovog plana koristio se vodopadni model koji se sastoji od planiranja, analize i specifikacije zahtjeva, dizajna i oblikovanja, implementacije i testiranja, te održavanja i poboljšavanja.

Početak projekta je 14. travanj 2020. godine sa sastankom tima. Završetak projekta bi trebao biti 10. lipnja 2020. godine. 

Po principu vodopadnog modela, svaka sljedeća faza počinje tek kada prethodna faza završi što se vidi i na gantogramu. Svaka faza je podijeljena na manje faze odnosno na manje dijelove, te svaka faza koristi određene materijalne i ljudske resurse po potrebi.

_Autor: Filip Pavliš_

![](https://cdn.discordapp.com/attachments/818129313505345560/835874585940852796/GantogramPIPROJEKT.png)

_Autor: Silvio Kovačić_


## Budžet projekta

Predviđeni buđet projekta je 200.000,00 kuna. U buđetu su uračunati svi predviđeni troškovi te ujedno i procjenu nepredviđenih troškova potrebnih za izradu aplikacije.

_Autor: Ivan Jure Parać_

## Troškovnik

Izrada aplikacije Kindergarten Joy je posao koji zahtjeva rad puno članova te puno i koraka i uloženog vremena te svaki od koraka košta. Najveći trošak je sam dio izrade programskog rješenja dok planiranje i održavanje košaju dosta manje. U troškovniku prikazani su sve cijene, te ukupna cijena projekta sa i bez PDV-a.

![](https://cdn.discordapp.com/attachments/818129313505345560/835863629491470446/unknown.png)

_Autor: Ivan Jure Parać_

## Ponuda naručitelju

Ponuda naručitelju sadrži informacije o izradi aplikacije odnosno informacije o cijeni projekta i pripadajuće dokumentacije.

Ponuda: Izrada aplikacije i pripadajuće dokumentacije za dječji vrtić “Kindergarten Software Joy”

![Joy](https://i.imgur.com/KXvZAKU.png)

Kontakt info:

Naziv firme: Joy d.o.o

Adresa: Ulica Ljudevita Gaja 15, 42000 Varaždin

E-mail: joysoftwarecompany@gmail.com

Tel : 095 271 3019

Faks: 043 303 931

Cijena izrade : Ukupna cijena izrade ovog projekta iznosi 157.450,00 kn. bez PDV-a. Ako u tu cijenu uključimo PDV od 25% dobijemo konačni iznos od 196.812,50 kn.

Očekujemo uspješan dogovor i uspješnu suradnju,

Hvala unaprijed!

Filip Pavliš, predstavnik ponuditelja.

_Autor: Filip Pavliš_


## Praćenje provedbe projekta

Sredinom ožujka sastali su se svi članovi tima te smo se grupno dogovorili oko tema projekta. Izradom projekta smo započeli nekoliko dana nakon povratne informacije mentora. Najviše vremena smo uložili u osmišljavanje strukture projekta te na raspodjelu zadataka po članovima te odabiru metodike koju ćemo koristiti. Nakon toga započeli smo sa izradom buđeta i gantograma. Uz to kontaktirali smo dječji vrtić od kojeg smo dobili povratne infomacije što je potrebno za aplikaciju rada u vrtiću. Nakon toga imali smo prikupljene sve infomacije za projektnu dokumentaciju, te je ona u cijelosti raspisana.

Nakon projektne dokumentacije, krećemo sa prikupljanjem informacija i planiranje za tehničku dokumentaciju. Te smo započeli sa izradom ERA modela. Nakon izrađenog ERA modela izdravili smo sve potrebne dijagrame i time prikupili sve potrebne informacije te smo raspisali tehničku dokumentaciju.

Nakon tehničke dokumentacije započeli smo sa implementacijom programskog rješenja. Prije programiranja sastali su se svi članovi te smo se dogovorili oko dizajna i strukture korisničkog sučelja. Zatim po napravljenom ERA modelu izradili smo bazu podataka u MySQL Workbench-u, te svaki član projekta može krenuti sa programiranjem svojih funkcionalnosti.

_Autor: Ivan Jure Parać_
