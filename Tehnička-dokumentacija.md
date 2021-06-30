# Tehnička dokumentacija

## Uvod

Tehnička dokumentacija se temelji na vodopadnom modelu koji nam se sastoji  od sljedećih faza: Planiranje, Analiza i specifikacija zahtjeva, Dizajn i oblikovanje, Implementacija i testiranje i Održavanje i poboljšavanje. Nakon što se faza završi ona se testira i ako radi, potvrđuje se i prelazi se na sljedeću fazu.

U izradi tehničke dokumentacije se koristi IEEE std 830-1998. Pomoću navedene konvencije su izrađeni ERA modeli i svi potrebni UML dijagrami za aplikaciju Kindergarten Joy.

_Autor: Ivan Jure Parać_

## Svrha i cilj

Svrha ove dokumentacije je opisati "Kindergarten Software Joy" aplikaciju putem dijagrama i specifikacija funkcionalnosti aplikacije, te opisati sami opseg projekta.

_Autor: Filip Pavliš_

## Opseg projekta

Aplikacija je prenosiva na bilo koji vrtić uz male preinake. Aplikacija Kindergarten Joy omogućava tetama iz vrtića lakše odrađivanje svakodnevnih aktivnosti poput evidencije djece, pregled aktivnosti ili obavijesti o novostima. Na kraju dana obavijesti će također biti poslane u PDF formatu na e-mail. Vlasnicima vrtića aplikacija služi za olakšavanje posla i prikazivanje statistika poslovanja te kao pokazatelj uspješnosti te što je moguće poboljšati u organizaciji. Također korisnici vrtića koriste aplikaciju za jednostavnije praćenje aktivnosti i događaja u vrtiću te aplikacija olakšava kontakt između roditelja i vrtića.

Aplikacija ima osam funkcionalnosti koje su poduže opisane u tablici ispod.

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

_Autori: Svi članovi_


Uz funkcionalnosti također ima i tri nefunkcionalna zahtjeva.

Oznaka | Naziv | Kratki opis
-------|-------|------------
NF01 | Korisničko sučelje | Za aplikaciju je izrađeno korisničko sučelje koje bi na što jednostavniji način trebalo olakšati korištenje i orijentacija aplikacijom.
NF02 | Razina prava korisnika | Odnosi se na prava pristupa dijelovima aplikacija tj. korisnik pristupa samo sadržaju za koja ima prava što znači da će neregistrirani korisnik imati manje prava od registriranog zatim moderator i nakon njega administrator s najviše prava.
NF03 | Ostale funkcionalnosti | Aplikacija omogućava automatsko slanje PDF obavijesti preko e-mail.

_Autor: Ivan Jure Parać_

## O dokumentu i njegovim korisnicima
Ova dokumentacija koja je priložena uz projekt Software Kindergarten Joy sluzi kako bi se opisali dijelovi aplikacije, kako ona radi i kako su implementirane funkcionalnosti. Ovu dokumentaciju mogu koristiti korisnici aplikacije te njeni developeri. Za korisnike ova dokumentacije sluzi kako bi se bolje upoznali s aplikacijom i mogućnostima koje ona nudi. Za developere ova dokumentacija služi kako bi lakše implementirali i izradili aplikaciju prema prije navedenim funkcionalnostima i zahtjevima.

_Autor: Silvio Kovačić_

## Akronimi i kratice
Super admin - je korisnik aplikacije koji ima sve ovlasti nad aplikacijom. Dozvoljeno mu je mijenjati korisnike, brisati ih, verificirati, raditi upite nad bazom podataka, slati obavijesti, gledati razne statističke podatke, uređivati bazu podatka. Super admin je definiran od strane razvojnog tima te nije korisnik koji se može registrirati.
Korisnik – u slučaju ove aplikacije korisnik aplikacije su tete u vrtiću te roditelji, svaki od njih s različitim pravima pristupa određenim dijelovima aplikacije.

_Autor: Silvio Kovačić_

## Reference

Software Engineering Standards Committee (Kolovoz, 1998). IEEE Recommended Practice for Software Requirements Specifications.

_Autor: Filip Pavliš_

## Konvencije

Dokumentacija je bazirana na IEEE std 830-1998.

_Autor: Filip Pavliš_

# Opis Sustava

## Perspektiva proizvoda
Kindergarten Software Joy je aplikacija namijenjena tetama u vrtićima za lakše izvođenje svakodnevnih aktivnosti vrtića. Aplikacija služi roditeljima za upis djece u vrtić, pregled aktivnosti i bilješki o djetetu, te obavijesti o novostima. Tetama služi za evidenciju dolaska djece, dodavanje aktivnosti te lakše kontaktiranje roditelja. Super admin može pristupiti statistici ili raditi izmjene u bazi podataka. Cilj cijele aplikacije je olakšati posao tetama u vrtiću te u isto vrijeme roditeljima povećati nadzor nad svojom djecom te da budu u toku s eventualnim događanjima unutar vrtića bez da su fizički prisutni. Na slici ispod nalazi se dijagram arhitekture sustava koji prikazuje interakcije između korisnika, servera i baze podataka preko računala. Korisnici aplikaciju pokreću i koriste na svojim osobnim računalima.

![](https://cdn.discordapp.com/attachments/818129313505345560/836256430780579880/opis.png)

_Autor: Silvio Kovačić_

## Specifikacija funkcionalnosti Aplikacije

Aplikacija sadrži 8 funkcionalnosti koje se odnose na lakše upravljanjem dječjim vrtićem. Korisnici aplikacije su tete u vrtiću, roditelji i administrator koji korisnicima dodjeljuje uloge. Funkcionalnosti su sljedeće:

_Autor: Filip Pavliš_

**F01 Registracija/Prijava** 

Registracija korisnika u aplikaciju (roditelji/tete/administrator) i pristupanje aplikaciji koristeći korisničko ime i lozinku odabrano pri registraciji.

**F02 Upravljanje ulogama**

Administrator svakom registriranom korisniku dodjeljuje odgovarajuću ulogu, te pojedinim ulogama odgovarajuća prava u aplikaciji. Super admin se ne može registrirati, on je definiran od strane razvojnog tima direktno u bazu.

**F03 Upis/uređivanje/brisanje profila u bazu podataka**

Kreirani korisnik roditelja obavlja upis djeteta sa svim njegovim potrebnim informacijama. Administrator i moderator imaju mogućnost brisanja ili uređivanja svih korisničkih profila, dok običan korisnik ima samo mogućnost izmjene svojih podataka. 

**F04 Evidencija dolaska djece**

Korisnici koji imaju ulogu tete imaju mogućnost evidentiranja dolaska djece u točno određeno vrijeme i grupu kojoj pripada.

**F05 Pregled i dodavanja aktivnosti**

Korisnici koji imaju ulogu tete izrađuju tjedne aktivnosti koje će biti vidljive roditeljima preko aplikacije. Tjedne aktivnosti se šalju u obliku PDF-a ODMAH roditeljima na mail.

**F06 Bilješke**

Korisnici koji imaju ulogu tete imaju mogućnost dodavanja bilješka za svako određeno dijete, te se bilješka šalje u obliku PDF-a NA KRAJU DANA u obliku skupnog izvješća za taj dan na mail.

**F07 Statistika** 

Vlasnici vrtića preko upotrebe statistike mogu vidjeti rad vrtića, te im statistika pokaže kako mogu poboljšati rad vrtića. Statistika je prikazana u obliku grafova, tekstova i tablica.

**F08 Obavijesti**

Obavijesti za događaje poput priredba, izleta i sličnog u obliku foruma. Korisnici koji imaju ulogu roditelja  mogu se pretplatiti na podsjetnik za obavijesti koji ih podsjeća dan prije.

_Autor: Ivan Jure Parać, Filip Pavliš_

## Zahtjevi aplikacije
Za korištenje aplikacije treba imati stolno računalo s ekranom ili laptop te također tipkovnicu i miš.

_Autor: Ivan Jure Parać_

## Ograničenja
Aplikaciju je moguće koristiti samo na stolnom računalu ili laptopu s Windows operacijskim sustavom te aplikacija ne podržava Linux ili Mac OS.

_Autor: Ivan Jure Parać_

## Struktura aplikacije
Struktura aplikacije predočena je uporabom ERA modela, dijagrama slučajeva i dijagrama klasa. Struktura aplikacije nam pobliže objašnjava funkcionalnosti i veze između njih.

_Autor: Ivan Jure Parać_

## ERA model

![](https://cdn.discordapp.com/attachments/818129313505345560/836948453477056552/Kindergarten_Joy.png)


Za aplikaciju “Kindergarten Software Joy” ERA model sastoji se od 11 entiteta i 2 pomoćna koja su nastala pri vezi više-više. To su: Korisnik, Bilješka, Aktivnost, Obavijest, Upis, Dijete, Evidencija, Grupa, Dnevnik, Tip_korisnik, Tip_radnja i dva pomoćna: Se_nalazi, Radi_u. Postoje 3 vrste korisnika koji koriste aplikaciju: administrator, teta i roditelj. Vrsta korisnika se određuje pomoću entiteta tip_korisnika.

Entitet korisnik osim što opisuje vrstu korisnika, ima i atribute: ime, prezime, korisnicko_ime, lozinka, email, telefon i status. Entitet Korisnik sadrži 2 vanjska ključa. To su vanjski ključ na entitet Aktivnost pod imenom aktivnost_id i vanjski ključ na entitet Tip_korisnik pod imenom tip_korisnik_id, aktivnost_id omogućuje korisniku dodavanje aktivnosti, dok tip_korisnik nam omogućuje dodjelu prava korisnicima unutar aplikacije. Veza između entiteta Tip_korisnik i Korisnik  je veza (1:M). Entitet Aktivnost ima vezu prema entitetu Korisnik (1:M) odnosno korisnik teta kreira aktivnost i onda iz entiteta aktivnost imamo povratnu vezu (M:1) prema tablici korisnik tj. roditelju. Tako da nam entitet Aktivnost služi za kreiranje raznih aktivnosti koje roditelji čitaju. 

Entitet Upis nam se nalazi između entiteta Korisnik u našem slučaju roditelj koji obavlja upis i entiteta Dijete koje će biti upisano. Zato entitet Upis sadrži vanjske ključeve korisnik_id i dijete_id uz to bilježi se i datum upisa.

Također imamo entitet Bilješka koji je u sličnoj situaciji kao entitet Upis jer se nalazi između entiteta Korisnik i Dijete kao što se i nalazio entitet Upis, ali za razliku od entiteta Upis koji je koristio korisnika roditelj, entitet Bilješka koristi korisnika teta. Entitet Bilješka sadrži vanjski ključ korisnik_id i dijete_id. Također bilježi se sadržaj i datum bilješke.

Evidencija je entitet koji sadrži vezu (M:M) te se zbog toga radi pomoćni entitet Se_nalazi koja nam sadrži vanjske ključeve evidencija_id i dijete_id iz entiteta Evidencija i Dijete. Entitet Evidencija nam uz to sadrži i datum i vrijeme pod atributom vrijeme_dolaska i vrijeme_odlaska.
Entitet Grupa i entitet Korisnik imaju vezu (M:M) što znači da se ponovno radi pomoćni entitet Radi_u koji ima vanjske ključeve grupa_id i korisnik_id i atribut opis. 

Entitet Radi_u nam zapisuje koji korisnik teta radi u kojoj grupi. Dok entitet Grupa sadrži imena i opise svih grupa u vrtiću. 

Entitet Obavijest sadrži vanjski ključ korisnik_id zbog veze (1:M) te nam služi za objavljivanje raznih obavijesti poput izleta, različitih priredba i slično. U entitet Obavijest može se unijeti naslov, datum_vrijeme i opis te nam vanjski ključ govori koji korisnik tete je objavio obavijest.
Entitet Tip_radnja nam sadrži sve radnje koje bilježimo za statistiku; poput broja prijava, broja upisane djece, prosječna dob upisane dece te opis tih radnja.

Dnevnik je entitet koji sadrži dva vanjska ključa korisnik_id i tip_radnja_id te se entitet Dnevnik koristi za pohranjivanje podataka potrebnih za statistiku te datum i vrijeme unosa. Također u Dnevnik zapisujemo sigurnosna_kopija u obliku SQL skripte.

_Autori: Svi članovi_

## ERA model po funkcionalnostima

U sljedećim odlomcima biti će ERA modeli napravljeni po odgovornostima tj. traženim funkcionalnostima svakog člana tima.

_Autori: Svi članovi_

### ERA - funkcionalnosti: Filip Pavliš

Oznaka | Naziv | Kratki opis | Odgovorni član tima
------ | ----- | ----------- | -------------------
F01 | Registracija/Prijava | Registracija korisnika u aplikaciju (roditelji/tete/administrator) i pristupanje aplikaciji koristeći korisničko ime i lozinku odabrano pri registraciji  | Filip Pavliš
F03 | Upis/uređivanje/brisanje profila u bazu podataka | Kreirani korisnik roditelja obavlja upis djeteta sa svim njegovim potrebnim informacijama. Uređivanje/brisanje tj. izmjena profila napravljenog pri registraciji| Filip Pavliš
F08 | Obavijesti | Obavijesti za događaje poput priredba, izleta i sličnog. Roditelji se mogu pretplatiti na podsjetnik za obavijesti koji ih podsjeća dan prije | Silvio Kovačić, Filip Pavliš


![](https://cdn.discordapp.com/attachments/818129313505345560/836948440960204800/Kindergarten_Joy_-_1.png)

Prva funkcionalnost koju nudi aplikacija je naravno, sama prijava odnosno registracija u nju (F01). Svaki korisnik prije prijave treba se registrirati u aplikaciju. Kasnije ako korisnik želi pristupiti sa svojim korisničkim računom mora koristiti korisničko ime i lozinku obavljenu pri registraciji. Postoje 3 vrste korisnika koje su određene entitetom tip_korisnika (roditelj/teta/administrator). Svaki korisnik ima svoja prava pristupa podacima nakon prijave.

Jedna od osnovnih funkcionalnosti aplikacije je sama upis djece u bazu podataka (F03). Korisnik koji ima ulogu roditelja obavlja upis djeteta sa svim njegovim potrebnim informacijama. Taj profil djeteta se kasnije može uređivati i izmjenjivati, te također i obrisati po potrebi.

Također jedna od funkcionalnosti koji nudi aplikacija je funkcionalnost obavijesti (F08). Tu korisnici koji imaju ulogu tete kreiraju obavijesti za određene događaje poput priredbe, izleta i sličnog. Korisnici roditelji mogu te sve obavijesti mogu pregledavati, te se također mogu pretplatiti na podsjetnik za obavijesti koji ih podsjeća dan prije.

_Autor: Filip Pavliš_

## Detaljna specifikacija - Prijava i registracija

### Dijagram klasa za prijavu i registraciju

![](https://cdn.discordapp.com/attachments/818129313505345560/853990030506983494/Prijava_i_Registracija.vpd.png)

Kada se aplikacija upali, otvori se forma prijava. Prije nego što se svaki korisnik može prijaviti, mora izraditi svoj korisnički račun. To može učiniti ako na formi prijava pritisne gumb, odnosno label “kreiraj račun”. Nakon toga se otvori forma za registraciju, te korisnik tada mora upisati sve podatke potrebne za izradu novog računa. Pri tome treba paziti da validacija registracije bude u redu, odnosno da svi podaci odgovaraju zahtjevima. 

Primjerice, sva polja trebaju biti ispunjena, ime i prezime korisnika treba sadržavati više od dva slova, broj telefona treba sadržavati 6 ili više znamenki itd… ValidacijaRegistracije() metoda vraća string u obliku poruke ako nešto nije dobro uneseno. Ako je sve dobro ta metoda vraća prazan string i tek tada se u bazi stvara novi korisnički račun. Kada korisnik napravi svoj korisnički račun može se prijaviti u aplikaciju. Korisnik mora unijeti svoj email i lozinku na određeno mjesto u formu. 

Nakon toga se radi lista svih mogućih korisničkih računa pomoću metode DohvatiListuKorisnika() u klasi Korisnik. Poslije toga se pomoću metode ProvjeraKorisnickogRacuna() u klasi ValidacijaRegistracija provjerava korisnikova unesena lozinka i email, te se gleda da li se podudara s nekim od korisničkih računa u bazi. Ako da onda se dohvaća taj korisnik pomoću metode DohvatiKorisnika() iz klase Korisnik i pokreće se glavna forma. U suprotnom se ispisuje pogreška o krivom unosu.

_Autor: Filip Pavliš_

### Dijagram aktivnosti za registraciju

![](https://cdn.discordapp.com/attachments/818129313505345560/853990373164318720/Registracija_Activity.vpd.png)

Korisnik prvo pokreće aplikacije te se pojavi forma prijave. Nakon toga korisnik stisne na label “kreiraj račun” te aplikacija pokreće formu registracije. U toj formi korisnik unosi sve podatke potrebne za kreiranje korisničkog računa: korisničko ime, lozinka, ime, prezime, email, broj telefona. Nakon što korisnik sve popuni može stisnuti gumb “registracija”. Taj gumb pokreće sve potrebne metode za validaciju registracije. 

Ako su podaci ispravni, aplikacija šalje bazi upit za dodavanje novog korisnika. Nakon toga se novi korisnički račun dodaje u bazu. Ako su podaci neispravni tada se pomoću metode koja validira registraciju ispisuje poruka ovisno o grešci urađenoj pri unosu podataka. Sva polja moraju biti ispunjena, lozinka mora sadržavati barem jedno veliko slovo, ime i prezime mora sadržavati više od dva slova, broj telefona mora sadržavati više od 6 znamenki, email i korisnički račun ne mogu biti zauzeti, te ime i prezime smije sadržavati samo slova. Ako ti svi zahtjevi nisu ispunjeni, korisnik se ne može registrirati već će se pokazati obavijesti o greški.

_Autor: Filip Pavliš_

## Detaljna specifikacija - Upis Djece

### Dijagram klasa za upis djece

![](https://cdn.discordapp.com/attachments/818129313505345560/853990975282217020/Upis_Djece.vpd.png)

Kada korisnik na glavnoj formi klikne na gumb “Upis Djece” otvara se forma za upis djece. Na toj formi mora unesti sve podatke vezane za upis svoje djece: ime, prezime, spol, oib. Kada korisnik unese sve potrebne informacije o djetetu može kliknuti na gumb “upiši dijete”. Za upis djeteta se pokreće metoda UpisiDijete() iz klase Upis. Ta metoda uzima sve potrebne podatke za upis djeteta i stvara novi upis i novo dijete u bazi. Upis je vezan za roditelja odnosno korisnika koji je upisao svoje dijete.

_Autor: Filip Pavliš_

### Dijagram aktivnosti za upis djece

![](https://cdn.discordapp.com/attachments/818129313505345560/853991252341424158/Upis_Dijeteta.png)

Nakon pritiska gumba “upis djece”, aplikacija otvara formu FormUpisDjece. Korisnik tada može unositi sve potrebne podatke o djetetu. U kojem god bilo trenutku korisnik može stisnuti na gumb “odustani” te se ta forma zatvara i vraća se na glavnu formu. Nakon unosa svih potrebnih podataka o djetetu korisnik može stisnuti gumb “upiši dijete”. Aplikacija tada šalje upit u bazu za dodavanje novog djeteta. Poslije toga se u bazi dodaje novo dijete i tada je završen upis novog djeteta.

_Autor: Filip Pavliš_

### Dijagram slijeda za upis djece

![](https://cdn.discordapp.com/attachments/818129313505345560/853996557766361108/UpisDjece.png)

Korisnik pokreće aplikaciju te mu se pojavljuje forma prijave. Kada unese sve točne podatke o svom računu pokreće se metoda PokreniPrijavu() iz forme prijava. Nakon toga mu se prikaže glavna forma. Na glavnoj formi pritišće gumb “upis djece” te se pokreće metoda PokreniFormUpisDjece(). Pomoću te metode mu se prikazuje forma za upis djece. 

Kada korisnik unese sve podatke o djetetu i stisne gumb “upisi dijete” stvara se novi upis. Pokreće se metoda u kojoj se unose svi podaci djeteta UpisiDijete(ime, prezime spol, datumRođenja, oib) iz klase Upis. U toj metodi se stvara novo dijete te se upisuje u bazu podataka. Nakon toga se i novi upis dodaje u bazu koji sadržava novo dodano dijete i korisnika koji je to dijete instancirao. Ako se sve dobro izvrši korisniku se na povratku vraća povratna informacija da je upis dijetama uspješno obavljen.

_Autor: Filip Pavliš_

## Detaljna specifikacija - Profil Korisnika

### Dijagram klasa za profil korisnika

![](https://cdn.discordapp.com/attachments/818129313505345560/853991790980759592/Profil_Korisnika.png)

Korisnik kada na glavnoj formi stisne na svoje ime ili na ikonicu profila otvara se nova forma koja se zove FormProfilKorisnika. Na toj formi korisnik može vidjeti svoj email, telefon i status pretplate. Te podatke korisnik može mijenjati ako klikne na gumb “uredi profil”. Tada se otvara nova forma za uređivanje profila. Korisnik tada treba unijeti podatke koje želi promijeniti i onda stisnuti na gumb spremi promijene. 

Pomoću metode PromijeniPodatke() u klasi Korisnik, podaci se u bazi mijenjaju za odabranog korisnika. Također na formi profila korisnika, korisnici koji imaju status roditelja mogu stisnuti gumb “moja djeca”. Tada se otvara forma u kojoj korisnik može vidjeti svu svoju upisani djecu. Ta djeca se dohvaćaju pomoću metode DohvatiListuDjece() iz klase dijete. Također se dohvaća i lista upisa pomoću metode DohvatiSveUpise() iz klase upis. 

Na temelju svih upisa možemo vidjeti koja su djeca tog roditelja. Osim što svaki korisnik može vidjeti svu svoju upisani djecu, moguće je ispisati izabrano dijete. Izabrano dijete se dohvaća pomoću metode DohvatiIzabranoDijete(). Pomoću gumba “ispiši dijete” korisnik iz baze briše upisano dijete. 

_Autor: Filip Pavliš_

### Dijagram aktivnosti za profil korisnika

![](https://cdn.discordapp.com/attachments/818129313505345560/853991901010853919/Profil_Korisnika.vpd.png)

Form profil korisnika se otvara kada korisnik klikne na vlastito ime ili na ikonicu profila. Na toj formi korisnik ima gumbove odnosno mogućnosti: “nazad na naslovnicu”, “uredi profil”, “izbriši profil”, “moja djeca”. Kada se pritisne gumb “nazad na naslovnicu”, trenutna forma se zatvara i vraća se na glavnu formu. Ako se pritisne gumb “uredi profil” prikazuje se form FormUrediProfil. Korisnik tada može odustati te se vratiti nazad na prethodni form ili može unesti podatke i kliknuti na gumb “spremi”. 

Aplikacija tada šalje upit u bazu za promjenom podataka korisnika, te se u bazi mijenjaju podaci korisnika. Ako korisnik pritisne na gumb “izbriši profil”, aplikacija šalje upit za brisanjem profila. Profil se briše u bazi i vraća se na formu prijava. Ako korisnik stisne gumb “moja djeca”, aplikacija šalje zahtjev za prikaz sve djece te se iz baze u listu učitavaju sva djeca. Korisnik nakon toga na data grid view-u može vidjeti popis svoje djece.

_Autor: Filip Pavliš_

## Detaljna specifikacija - Obavijesti

### Dijagram klasa za obavijesti
![](https://cdn.discordapp.com/attachments/818129313505345560/853984012728008704/Obavijesti.png)

Kada korisnik na glavnoj formi stisne obavijesti otvara mu se forma obavijesti. Ovisno o tome da li je korisnik teta ili roditelj otvara mu se drugačija forma obavijesti. Korisnik teta može raditi nove obavijesti i pomoću gumba “spremi” te obavijesti se spremaju u bazu podataka. Također se te obavijesti odmah nakon što teta klikne spremi šalju roditeljima na mail ako su pretplaćeni na obavijesti. 

Korisniku roditelj se otvara forma u kojoj može pregledavati obavijesti koje se učitavaju pomoću metode LoadajCijeliDGV. On  se također može i pretplatiti na njih tako da dok teta napravi novu obavijest, stiže mu na mail. Korisnik roditelj isto tako ima i mogućnosti da mu se sve obavijesti pošalju na mail u obliku liste koja sadrži naziv, opis i datum obavijesti. To se ostvaruje pomoću metode PosaljiNaMail() forme FormObavijestiRoditelj.

_Autori: Silvio Kovačić i Filip Pavliš_

### Dijagram aktivnosti za obavijesti - roditelj
![](https://cdn.discordapp.com/attachments/818129313505345560/853989083902115880/Obavijesti.vpd.png)

Kada korisnik roditelj stisne gumb “obavijesti” na glavnoj formi, aplikacija otvara formu FormObavijestiRoditelj. Korisnik kada stisne na neku od obavijesti prikazuju mu se na ekranu naziv obavijesti, opis obavijesti, te datum obavijesti. Aplikacija postavlja upit u bazu da dobije listu u kojoj se nalaze sve obavijesti. Kada korisnik odabere neku obavijest, ta odabrana mu se ispisuje na ekranu. 

Korisnik ima i druge mogućnosti kao što su gumbovi: “nazad na naslovnicu”, “spremi moj izbor” i “pošalji mi obavijesti na mail”. Kada stisne izbor “nazad na naslovnicu” forma se zatvara i vraća se na glavnu formu. Ako stisne “spremi moj izbor”, ovisno o tome da li je prihvatio primanje pretplate ili ne u bazi mu se mijenja stanje pretplate. U slučaju da je korisnik stisnuo gumb “pošalji mi obavijesti na mail”, dobiti će sve obavijesti u obliku pdf-a na mail. 


_Autori: Silvio Kovačić i Filip Pavliš_

### Dijagram slijeda za obavijesti - teta
![](https://cdn.discordapp.com/attachments/818129313505345560/853984010467541012/DijagramSlijedaTeta.png)

Pritiskom na gumb “obavijesti” teta otvara formu instancira novu formu obavijesti i tada joj se ta forma prikaže na ekranu. Kada teta napuni sve informacije o obavijesti (naslov, datum, opis), pritiskom na gumb “dodaj novu obavijest” instancira novu obavijest. Ta nova obavijest se sprema u bazu i vraća joj se poruka o tome kako je obavijest uspješno kreirana. 

_Autori: Silvio Kovačić i Filip Pavliš_

### ERA - funkcionalnosti: Silvio Kovačić

Oznaka | Naziv | Kratki opis | Odgovorni član tima
------ | ----- | ----------- | -------------------
F05 | Pregled i dodavanje aktivnosti | Teta izrađuje tjedne aktivnosti koje će biti vidljive roditeljima preko aplikacije, tjedne aktivnosti se šalju u obliku PDF-a ODMAH roditeljima na mail | Silvio Kovačić
F07 | Statistika | Statistički podaci o radu vrtića i evidenciji djece (grafove, tekst i tablice) | Silvio Kovačić
F08 | Obavijesti | Obavijesti za događaje poput priredba, izleta i sličnog. Roditelji se mogu pretplatiti na podsjetnik za obavijesti koje se onda šalju automatski na mail kada ih teta izradi unutar aplikacije | Silvio Kovačić, Filip Pavliš

![](https://cdn.discordapp.com/attachments/818129313505345560/836948448603013121/Kindergarten_Joy_-_2.png)

Peta funkcionalnost koju nudi aplikacija jest pregled i dodavanje aktivnosti. U ovoj funkcionalnosti teta u vrtiću izrađuje aktivnosti koje su kasnije vidljive roditeljima, u ovoj funkcionalnosti implementira se i funkcija slanja obavijesti o toj tjednoj aktivnosti u PDF obliku na mail od roditelja.

Sedma funkcionalnost jesu statistički podaci o radu vrtića te evidenciji djece, ovdje se mogu vidjeti grafovi, tekstovi i tablice koji će biti izrađeni i prikazani unutar aplikacije klikom na zato predviđene gumbe. 

Osmu funkcionalnost karakteriziraju obavijesti za događaje koje organiziraju tete u vrtiću, npr. izleti, priredbe i slično. Roditelji ovdje imaju mogućnost da se prijave na te obavijesti kao na forumu, kako bi primali obavijesti, odnosno podsjetnike za te aktivnosti.

_Autor: Silvio Kovačić_

## Detaljna specifikacija - Pregled i izrada aktivnosti

### Dijagram klasa za pregled i izradu aktivnosti
![](https://cdn.discordapp.com/attachments/818129313505345560/853984014900920390/Pregled_i_izrada_aktivnosti.png)

Na dijagramu klasa za pregled i izradu aktivnosti ima 2 klase koje vuku iz baze podatke te 4 forme koje služe za kao prezentacijski sloj. Sve započinje na glavnoj formi, sa koje se OdabraniKorisnik šalje dalje po aplikaciji i koristi za različite aktivnosti. 

FormaGlavna je katalizator za sve ostale forme, te ta forma je zapravo kompozcijska forma, jer bez nje nijedna druga forma se ne bi instancirala. FormaGlavna kako bi se pregledale aktivnosti instancira formu PregledajAktivnosti i u isto vrijeme koristi klasu Korisnik. Forma PregledajAktivnost je isto kazalizator za formu IzradiAktivnost, jer se preko forme PregledajAktivnosti korisnici koji za OdabraniKorisnik.tip_korisnik_id imaju vrijednost 2 mogu praviti nove aktivnosti. U bazi podataka vrijednost 2 za tip_korisnika označava da taj korisnik je teta u vrtiću. 

Tete u vrtiću mogu stvarati aktivnosti. Ova klasa još i koristi Email atribut klase Korisnik jer se aktivnosti nakon što se izrade i pregledaju mogu exportati u PDF i slati svim korisnicima aplikacije. 

Forma IzradiAktivnost isto je kompozicijska forma kao i forme iznad nje, jer nakon što se na formi zapravo i izradi aktivnost, instancira se i forma FormAktivnostDodana koja obaviješta korisnika teta da je aktivnost uspiješno dodana u bazu. 
Kako bi aktivnost i forma IzradiAktivnost i zapravo stvorila koristi klasu Aktivnost, odnosno ona je kompozitna forma, jer klasa Aktivnost bez ove forme ne bi nikada bila instancirana.

_Autor: Silvio Kovačić_

### Dijagram aktivnosti za aktivnosti
![](https://cdn.discordapp.com/attachments/818129313505345560/853984009557114900/DijagramAktivnosti_za_aktivnosti.png)

Aktivnost stvarnja aktivnosti započinje tako što se na FormaGlavna klikne na gumb "Aktivnosti". Kada kliknemo na taj gumb instancira se forma Pregledaj Aktivnosti, te forma šalje upit bazi da popuni DataGridView kontrolu na formi sa aktivnostima koje su zapisane u bazi podataka. Nakon što se to učinilo sada je kontrola opet predana korisniku. 

Ako smo ulogirani kao roditelj na ovoj formi više ništa ne možemo napraviti osim kliknuti nazad na naslovnicu. No u slučaju da smo ulogirani kao korisnik teta, ovdje imamo multiple choice mogućnost. 

Možemo kliknuti na formi gumb Dodaj Aktivnost pomoću kojeg pokrećemo novu formu zvanu IzradiAktivnost, na ovoj formi opet imamo 2 odabira. Možemo odustati od izrade nove aktivnosti ili možemo popuniti polja naziva, opisa i datum_vrijeme kad je izrađena aktivnost. Ako smo odlučili spremiti aktivnost, aktivnost se sprema u bazu i ovdje završava ova mogućnost. 

Opet vratimo se na formu PregledajAktivnosti i sada možemo ako želimo obrisati neku aktivnost iz baze ako ju selectiramo unutar DataGridView-a, te tu i ova aktivnost završava. 

Nadalje ostale su nam još dvije opcije. To je kliknuti da exportamo aktivnosti iz baze u PDF oblik i spremimo na naše računalo te tu završava tu aktivnost. Zadnja opcija što nam je ostala da taj exportani dokument pošaljemo na mail svim korisnicima aplikacije, te tu završava ova aktivnost.

_Autor: Silvio Kovačić_

## Detaljna specifikacija - Statistika

### Dijagram klasa za statistiku
![](https://cdn.discordapp.com/attachments/818129313505345560/853984016998465536/Statistika.png)

Dijagram klasa za funkcionalnost statistike koristi samo 2 forme te 3 vanjske klase. FormaGlavna ovdje vrlo slično kao i na prijašnjem dijagramu klasa za aktivnost. 

Isto se radi o kompoziciji odnosno FormaGlavna preuzima OdabranogKorisnika i ako je korisnik tipa teta, klikom na gumb Statistika stvara novu instancu klase/forme FormStatistika. Ova klasa ne agregira niti ima kakvih drugih kompozicija, već ona jednostavno koristi druge klase kako bi prikazala svoje podatke. 

Klasa FormStatistika koristi klase Aktivnost, Dijete i Korisnik. Ona povlači instance ovih klasa iz baze te ih pokazuje unutar jednog DataGridView objekta.

_Autor: Silvio Kovačić_

### Dijagram aktivnosti za statistiku
![](https://cdn.discordapp.com/attachments/818129313505345560/853984007591034910/DijagramAktivnosti_Statistika.png)

Dijagram aktivnosti za statistiku opisuje aktivnosti koje se u funkcionalnosti statistika mogu odvijati. 

Cijela aktivnost zapravo započinje kada korisnik teta klikne na FormaGlavna gumb “Statistika”. Klikom na ovaj gumb otvara se nova form zvana FormStatistika. Nakon što se učita nova forma nudi nam nekoliko mogućnosti. 

Prva mogućnost koja je nam se nudi je da kliknemo na gumb prikaži djecu iz baze. Odabirom ove opcije aplikacija kontaktira bazu, baza dohvaća svu djecu koja postoje u bazi te vraća nazad i puni DataGridView objekt sa selektiranim podacima i pokazuje ih korisniku, te ovdje ova aktivnost završava.

Sljedeća aktivnost koju ovdje možemo napraviti jest kliknuti na gumb prikaži korisnike iz baze. Ovaj gumb isto tako kontaktira bazu, radi sql – select upit nad bazom i baza nam nazad dohvaća sve korisnike koji postoje u bazi podataka i prikazuje u DataGridView-u. Time završava i ova aktivnost. 

Sljedeća mogućnost je kliknuti gumb prikaži aktivnosti iz baze. Slično kao i ostale aktivnosti dosad, šalje se sql upit u bazu, ona dohvaća sve instance aktivnosti koje se nalaze u bazi i prikazuje korisniku u DataGridView-u, te time završava i ova aktivnost. 

Zadnja aktivnost koja je ostala je kliknuti na gumb statistika pretplatnika na obavijesti. Ova aktivnost je drugačija od ostalih jer na ovoj aktivnosti na temelju podataka u bazi sql upit vraća broj korisnika u bazi koji imaju korisnik.pretplata atribut jedanak „da“ i „ne“. Na temelju tih podataka aplikacija stvara objekt Chart koji nam interaktivno prikazuje omjer broja korisnika u bazi koji su pretplaćeni, a koji nisu. Time završava i ova aktivnost.

_Autor: Silvio Kovačić_

### Dijagram slijeda za statistiku
![](https://cdn.discordapp.com/attachments/818129313505345560/853984009679536148/DijagramSlijedaRoditelj.png)

Učesnik/actor Teta u dijagramu slijeda za statistiku klikom na glavnoj formi FormaGlavna, klikom na button Statistika pokreće aktivaciju odnosno instanciranje forme FormStatistika. 

Kada se ta forma instancira na njoj se prikažu gumbi i koje možemo slijedno onda stiskati. Klikom na gumb Prikaži djecu iz baze, aplikacija iz baze dohvaća podatke i vraća ih u FormStatistika gdje ih onda prikazuje nazad učesniku Teta. 

Isto tako učesnik Teta može pristisnuti nadalje drugi gumb Prikaži korisnike iz baze, forma onda pravi upit nad bazom i dohvaća podatke o korisnicima te ih opet prikazuje nazad učesniku Teta.

Na identičan način funkcionira i sljedeća aktivnost isto se klikne na formi na gumb Prikaži aktivnosti iz baze, te nad bazom se vrši upit koji vraća sve podatke o aktivnostima i prikazuje učesniku. 

Učesnik još može i kliknuti na gumb Statistika pretplatnika na obavijesti koji opet dohvaća podatke iz baze, prikazuje ih učesniku i ovdje se terminira životna linija FormStatistika i završava dijagram slijeda statistika.

_Autor: Silvio Kovačić_

## Detaljna specifikacija - Obavijesti

### Dijagram klasa za obavijesti
![](https://cdn.discordapp.com/attachments/818129313505345560/853984012728008704/Obavijesti.png)

Dijagram klasa obavijesti se sastoji od 4 forme i 2 vanjske klase. Prva forma je naravno FormGlavna koja sadrži OdabranogKorisnika. Ovaj atribut nam je bitan kako bi klase kompozicije koje su dvije mogle funkcionirati.

Te dvije klase kompozicije koje ovise i instanciraju se u klasi FormGlavna su FormObavijesti i FormObavijestiRoditelj. FormGlavna naravno koristi i klasu Korisnik. FormaObavijesti se istancira kada je OdabraniKorisnik.tip_korisnik_id == 2. Ova forma onda služi kako bi se kreirale nove obavijesti te je kompozicija za druge dvije klase a to su klasa Obavijest koju instancira svaki puta kada stvara novu obavijest i isto tako FormObavijestDodana koja je klasa/forma koja služi samo radi obavijesti korisnika da je obavijest uspiješno upisana.

Ako je OdabraniKorisnik.tip_korisnik_id == 1. FormaGlavna instancira FormObavijestiRoditelj te je kompozicijski ova forma vezana za FormGlavna. FormaObavijestiRoditelj komunicira sa dvije vanjske klase, a to so klasa Obavijest i klasa Korisnik. FormObavijestiRoditelj prikazuje sve obavijesti iz baze i prikazuje ih korisniku te mu omogućava da si obavijesti koje trenutno postoje u bazi si pošalje na mail koristeći vanjski dll koji je uključen u projekt zvan ItextSharp.dll

_Autori: Silvio Kovačić i Filip Pavliš_

### Dijagram aktivnosti za obavijesti - roditelj
![](https://cdn.discordapp.com/attachments/818129313505345560/853989083902115880/Obavijesti.vpd.png)

Dijagram aktivnosti za obavijesti za slučaj roditelja započinje kada na FormGlavna korisnik roditelj klikne na gumb Obavijesti. To onda kontrolu prebacuje aplikaciji koja instancira formu FormObavijestiRoditelj. Na ovoj novoj formi korisnik roditelj može kliknuti na jednu od obavijesti koje mu se nude unutar DataGridView-a. Kada korisnik klikne na jednu od obavijesti aplikacija dohvaća sve obavijesti iz baze i prikazuje ih.

Ovdje se korisniku nude 3 nove mogućnosti. Prva mogućnost je da klikne gumb Nazad na naslovnicu koji bi onda zatvorio formu i vratio korisnika na FormGlavna te bi time završila ova aktivnost. 

Druga mogućnost je da korisnik Spremi moj izbor, gdje sprema da li želi biti pretplaćen na obavijesti ili ne. Klikom na taj gumb aplikacija postavlja upit za promjenu korisničkog atributa „pretplata“. Šalje se zahtjev bazi za promjenom(update) te se provjerava koji je RadioButton označen. Ako je označen rdNe onda se sprema u bazi „N“ za pretplatu i ispisuje poruka „pretplata otkazana“. Ako je označen rdDa onda se u bazu sprema „D“ i ispisuje poruka pretplata dodana i ovdje završava i ova aktivnost.

Zadnja mogućnost koja je ostala je mogućnost klika na gumb pošalji mi obavijesti na mail gdje onda aplikacija dohvaća sve obavijesti iz baze i šalje u PDF obliku sve te obavijesti na mail od korisnika koji je to i zatražio. Time završava i ova aktivnost.

_Autori: Silvio Kovačić i Filip Pavliš_

### Dijagram slijeda za obavijesti - teta
![](https://cdn.discordapp.com/attachments/818129313505345560/853984010467541012/DijagramSlijedaTeta.png)

Dijagram slijeda za obavijesti za slučaj teta započinje na način da se FormGlavna instancira kada učesnik teta klikne na gumb Obavijesti. Nakon toga na formi FormObavijest se stvara nova instanca klase Obavijest. Ta se obavijest onda unosi u bazu podataka i tu završava lifeline Obavijesti.

Na FormObavijest se još i stvara instanca klase FormObavijestDodana koja samo učesnika obavještava da je Obavijest uspješno dodana u bazu podataka i njen lifeline isto ovdje završava. Povratna informacija se onda vraća sve do korisnika gdje je onda i kraj ovog dijagrama slijeda.

_Autori: Silvio Kovačić i Filip Pavliš_

### ERA - funkcionalnosti: Ivan Jure Parać


Oznaka | Naziv | Kratki opis | Odgovorni član tima
------ | ----- | ----------- | -------------------
FO2 | Upravljanje ulogama | To znači da admin svakom registriranom korisniku dodjeljuje odgovarajuću ulogu, te pojedinim ulogama odgovarajuća prava u aplikaciji. Super admin se ne može registrirati, on je definiran od strane razvojnog tima direktno u bazu. |Ivan Jure Parać
F04 | Evidencija dolaska djece | Evidencija dolaska djece u točno određeno vrijeme i grupu kojoj pripada | Ivan Jure Parać
F06 | Bilješke | Mogućnost dodavanja bilješka od strane teta za svako određeno dijete, te se bilješka šalje u obliku PDF-a NA KRAJU DANA u obliku skupnog izvješća za taj dan dobije na mail| Ivan Jure Parać


![](https://cdn.discordapp.com/attachments/818129313505345560/836948450754822175/Kindergarten_Joy_-_3.png)

Funckionalnost F02 je upraljanje ulogama u kojemu administrator može korisniku dodjeliti ulogu, te samim time i prava. Ta funkcionalnost je naknadno proširena entitetom Grupe koje će se dodjeljivati tip_korsnika teta, te će ta grupa govoriti sa u kojoj grupi teta radi i sa kojom djecom. Tako da između entiteta korisnik i grupa se nalazi veza više naprema više (M:M) te zbog toga se radi dodatna tablica Radi_u koja nam sadržava dva vanjska ključa, korisnik_id i grupa_id i atribut opis, te nam se iz te tablice jasno vidi koja teta pripada kojoj grupi.

Funkcionalnost F04 je evidencija dolaska djece što se nadovezuje na prethodno objašnjenu funckionalnost F02 te entitet evidencija sadrži vanjski ključ grupa_id koji nam govori za koju grupu je izrađena evidencija. Također između entiteta dijete i evidencija se opet nalazi veza više naprema više (M:M) te se radi nova tablica Se_nalazi koja sadržava dva vanjska kljuća evidencija_id i dijete_id te nam entitet Se_nalazi govori nalazi li se dijete na određenoj evidenciji.

Funkcionalnost F06 su bilješke koje unosi teta za dijete. Entitet Bilješka sadrži u sebi dva vanjska kljuća iz entiteta Dijete i Korisnik gdje nam je Tip_korisnik teta. Vanjski kljućevi su korisnik_id i dijete_id i po tome se može lagano dokučiti informacija o tome koja teta je napravila bilješku za koje dijete. Uz to u bilješku se može unjeti sadržaj i datum unosa.

_Autor: Ivan Jure Parać_


## Detaljna specifikacija - Upravljanje ulogama




### Dijagram klasa za upravljanje ulogama

![](https://raw.githubusercontent.com/foivz/pi21-skovacic2-fpavlis-iparac/master/Documentation/DijagramKlasaUpravljanjeUlogama.png?token=ARIYUDTML5M2X4LQDTTTPS3A4QP7Y)

Dijagram klasa za upravljanje ulogama jednu klasu iz koje se podaci iz baze vuku i update-aju. Te se sastoji od dvije forme: FormGlavna I FormUpravljanjeUlogama.  FormGlavna je kako su i prije kolege pisale forma koja pokreće sve druge forme odnosno ona agregira druge forme. Tako i u ovom slučaju FormGlavna stvara formu FormUpravljanjeUlogama. FormGlavna koristi klasu korisnik kako bi znali koji korisnik je ulogiran u aplikaciju i dali da dopusti tom korisniku da uopće može kliknuti na button UpravljanjeUlogama. 
Ako je korisnik koji je ulogiran ima atribut tip_korisnik_id == 8. Tada znači da je taj korisnik hardkodirani superadmin. To je važno jer samo superadmin može upravljati ostalim ulogama.

Na FormUpravljanjeUlogama korisnik koji je superadmin ima mogučnosti upravljanja ulogama svim ostalim korisnicima. Znači da superadmin može mijenjati drugim korisnicima njihove uloge. Može mijenjati tri moguće uloge, a to su Teta, Roditelj, Admin, što se može i vidjeti na dijagramu klasa.
Kako bi se funkcionalnost forme FormUpravljanjeUlogama mogla izvoditi forma koristi klasu Korisnik, kako bi u bazi updateali postojeći entiteti.


_Autor: Ivan Jure Parać_

### Dijagram aktivnosti za upravljanje ulogama

![](https://raw.githubusercontent.com/foivz/pi21-skovacic2-fpavlis-iparac/master/Documentation/DijagramAktivnostiUpravljanjeUlogama.vpd.png?token=ARIYUDSWP6L27GBYEYA7TWDA4QRN2)

Dijagram aktivnosti za upravljanje ulogama započinje kada korisnik klikne gumb Upravljanje ulogama na FormGlavna. Gumb može kliknuti samo super korisnik, tj. korisnik sa tip_korisnika_id == 8, te gumb ne mogu kliknuti ostali korisnici. Nakon toga prikazuje se FormUpravljanjeUlogama koja ispisuje sve trenutne korisnike iz baze podataka te neke od njihovih važnih informacija. Zatim korisnik ima dvije mogućnosti, klik na gumb Natrag na naslovnicu će ga vratiti na naslovnicu i druga mogućnost je klik na korisnika koji se želi izmjeniti te odabiranje uloge iz comboboxa (roditelj, teta, admin).

Nakon toga klikom na gumb Izmjeni ulogu ovisno o odabranoj ulozi se odabranom korisniku dodjeljuje tip_korisnik_id (admin = 1, teta = 2, roditelj = 3). Zatim se tip_korisnika_id izmjeni u bazi te se promjene pokažu u aplikaciji.


_Autor: Ivan Jure Parać_

### Dijagram slijeda za upravljanje ulogama

![](https://raw.githubusercontent.com/foivz/pi21-skovacic2-fpavlis-iparac/master/Documentation/DijagramSlijedaUpravljanjeUlogama.png?token=ARIYUDU2SNUV7MEL7JWDPV3A4QRRC)

Super Admin može upravljati ulogama svih korisnika. Prvo se treba prijaviti u aplikaciju i zatim na glavnoj formi kliknuti gumb Upravljanje ulogama. Na toj formi se dohvaća lista korisnika pomoću metode DohvatiListuKorisnika() iz klase Korisnik, te se ta lista prikazuje na data grid view-u. Super Admin odabire korisnika kome želi promijeniti ulogu, te odabire ulogu u koju ga želi staviti. Postoje 3 uloge koje se svakom korisniku mogu dati: Roditelj, Teta i Admin. 

Nakon što super admin odabere korisnika i ulogu u koju ga misli staviti, treba kliknuti na gumb Promjeni ulogu. Nakon toga se iz baze dohvaća odabraniKorisnik, te mu se tip_korisnika_id mijenja po potrebi. Broj 1 znači Admin, broj 2 znači Teta i broj 3 je Roditelj. Kada se promijeni u bazi tip_korisnika_id refresha se data grid view pomoću metode RefreshGUI i tada možemo vidjeti napravljenu promjenu. Znači metoda RefreshGUI vraća novu listu korisnika iz baze i prikazuje ju na data grid view-u.

_Autor: Ivan Jure Parać_

## Detaljna specifikacija - Evidencija


_Autor: Ivan Jure Parać_
### Dijagram klasa za evidenciju

![](https://raw.githubusercontent.com/foivz/pi21-skovacic2-fpavlis-iparac/master/Documentation/DijagramKlasaEvidencija.png?token=ARIYUDSMS3OCS2BVNIMWMEDA4QQHW)

Dijagram klasa za evidenciju je nešto kompleksniji od ostalih jer se ovdje koriste 3 forme, te čak 4 vanjske klase. FormGlavna opet agregira sada novu formu FormEvidencija. Kako je i prije objašnjeno klasa Korisnik je ovdje korištena kako bi glavna forma znala koje buttone da dopusti ulogiranom korisniku za pokretanje.

Agregirana forma FormEvidencija, sadrži nekoliko buttona i glavni DataGridView objekt, na kojem se može vidjeti popis sve djece iz baze, te odabire jednog za kojeg želi napraviti evidenciju. Klikom na gumb Evidentiraj pokreće se nova forma FormEvidentiraj na kojoj se zapravo vrši evidencija.
Nakon što je forma pokrenuta, teta iz combo-boxa odabire grupu u koju želi upisati dijete, te zato je tu vanjska klasa Grupa, jer se iz nje vuku podaci o grupama za combobox.

Nakon što su svi podaci ispunjeni, klikom na button btnSpremi forma stvara novi entitet tipa Evidencija. Taj entitet preuzima sve informacije koje smo zapisali u formi i sprema taj novi entitet u bazu podataka.

_Autor: Ivan Jure Parać_

### Dijagram aktivnosti za evidenciju
![](https://raw.githubusercontent.com/foivz/pi21-skovacic2-fpavlis-iparac/master/Documentation/DijagramAktivnostiEvidencija.png?token=ARIYUDSO66D4YTHNSXED55LA4QRIS)

Korisnik na glavnoj formi kada klikne gumb Evidencija otvori se forma evidencija. Pojavljuje se data grid view koji u sebi sadrži listu sve djece dohvaćenom metodom DohvatiListuDjece(). Korisnik može u bilo kojem trenutku prekinutu radnju i vratiti se na naslovnu formu s gumbom Nazad na naslovnicu. 

Svako dijete se evidentira na način da korisnik prvo odabere željeno dijete koje želi evidentirati te klikne na gumb Evidentiraj. Nakon toga otvara se forma FormEvidentiraj. Zatim se treba odabrati datum evidencije i grupa u koje dijete pripada. Na kraju se treba kliknuti na gumb Evidentiraj kako bi se u bazu evidentiralo odabrano dijete. Poslije toga se otvara nova forma koja nam prikazuje poruku o uspješnoj evidenciji.

_Autor: Ivan Jure Parać_

### Dijagram slijeda za evidenciju

![](https://raw.githubusercontent.com/foivz/pi21-skovacic2-fpavlis-iparac/master/Documentation/DijagramSlijedaEvidencija.png?token=ARIYUDTS67IWZQ35MQUC3R3A4QRPE)


Korisnik s ulogom Teta prijavljuje se u aplikaciju. Kada se prijavi na glavnoj formi treba kliknuti na gumb Evidencija. Nakon toga se otvara forma FormEvidencija. Na toj formi postoji data grid view koji prikazuje svu djecu pomoću metode DohvatiListuDjece() iz klase dijete. Ta metoda vraća svu listu djece koju dobiva iz baze. 

Kada se ta forma učita, Teta treba iz data grid viewa odabrati određeno dijete koje želi evidentirati, te kliknuti na gumb Evidentiraj. Poslije toga otvara se nova forma pod nazivom FormEvidentiraj. U toj novoj formi teta treba odabrati datum evidencije te grupu u koju dijete pripada. Postoje 3 grupe: znalci, genijalci i majstori. Kada sve to teta odabere može kliknuti na gumb Evidentiraj. Pomoću toga se poziva metoda koja u bazu sprema novu evidenciju za to određeno dijete i spremaju se sve promijene. Naravno, kada se uspješno odradi evidencija, otvara se nova forma koja nam prikazuje poruku o uspješnoj evidenciji.

_Autor: Ivan Jure Parać_




## Detaljna specifikacija - Bilješke

### Dijagram klasa za bilješke 

![](https://raw.githubusercontent.com/foivz/pi21-skovacic2-fpavlis-iparac/master/Documentation/DijagramKlasaBiljeske.png?token=ARIYUDVD5MCIGXA5XYMXUF3A4QQLS)

Dijagram klasa za bilješke koristi čak 4 forme i 3 vanjske klase. Forme su redom FormGlavna, FormBIlješke, FormBIlješkaSpremljena, FormBilješkePoslane. Glavna forma stvara formu FormBilješke na temelju button click eventa i pod uvjetom da je pravilni korisnik ulogiran u aplikaciju, za što koristi vanjsku klasu Korisnik.

FormBilješke je vrlo kompleksna forma, jer radi više stvari odjednom. Koristi klase Dijete i klasu Korisnik kako bi dohvatili sve roditelje i njihovu djecu. Dijete korisnik teta može odabrati u comboboxu i za njega napisati sadržaj bilješke. Kada teta klikne na gumb spremi bilješku dvije stvari se dogode.

Prvo se instancira nova instance klase Bilješka u kojoj se zapišu navedeni podaci, te se nakon što je taj entitet instanciran, entitet se zapiše u bazu. Druga stvar koja se dogodi je da se pokrene nova forma zvana FormBilješkaSpremljena koja obavješta korisnika da je bilješka zapisana u bazu.
Uz to sve teti se ovdje nudi i drugi button. Taj button je “pošalji bilješke za današnji dan na mail”. Ovaj button ima vrlo kompleksnu logiku u sebi. Nakon klika na taj button stvara se mail sa pdf attachmentom. U tom pdfu se šalju informacije za svakog roditelja, samo za njegovu djecu i samo na današnji dan.

Nakon što se funkcionalnost buttona odradi, pokrene se nova forma FormBilješkePoslane koja obavještava korisnika da su mailovi poslani.

_Autor: Ivan Jure Parać_

### Dijagram aktivnosti za bilješke 

![](https://raw.githubusercontent.com/foivz/pi21-skovacic2-fpavlis-iparac/master/Documentation/DijagramAktivnostiBiljeske.vpd.png?token=ARIYUDSAZMWFJELQOXFZRTLA4QQNQ)


Dijagram aktivnosti za bilješke započinje kada korisnik na glavnoj formi stisne na gumb Bilješke, gdje kontrolu preuzima aplikacija i otvara formu FormBilješke, ta forma u isto vrijeme šalje upit bazi da dohvati svu djecu kako bi mogla ih zapisati u svoj DataGridView objekt. Dalje se tu kontrola opet predaje Korisniku. 

Korisnik sada popunjava podatke odnosno odabire dijete kojem želi upisati bilješku i naravno upisuje sadržaj bilješke. Nakon što je korisnik to upisao pred njim stoji odluka. Korisnik može spremiti bilješku u bazu podataka ili može kliknuti da pošalje bilješke za današnji dan.

Odabirom opcije spremi bilješku u bazu opet se kontrola predaje aplikaciji. Aplikacija ovdje šalje upit bazi da zapiše podatke o bilješci. Nakon što je to spremljeno u bazu pokreće se forma FormBilješkaSpremljena na kojoj korisnik može odabrati da se vrati nazad na glavnu formu i ovdje završava ovaj dio aktivnosti.

Ako je korisnik odabrao opciju za slanje bilješki, aplikacija preuzima kontrolu i šalje upit bazi da odabere sve bilješke iz baze koje imaju atribut datum == današnji dan. Nakon što je to dohvaćeno iz baze, aplikacija šalje te bilješke korisnicima roditeljima. Nakon poslanog maila otvara se nova forma FormBiljeskePoslane.

Ta forma sadrži button Vrati se nazad koji vraća korisnika na glavnu formu i obavještava ga da su mailovi poslani. Nakon toga i ovaj dio funkcionlanosti završava i zapravo završava i cijela aktivnost.

_Autor: Ivan Jure Parać_

### Dijagram slijeda za bilješke 

![](https://raw.githubusercontent.com/foivz/pi21-skovacic2-fpavlis-iparac/master/Documentation/DijagramSlijedaBijeske.png?token=ARIYUDVF6DDVAQI5YE4UZSDA4QQQA)

Actor teta klikom na gumb Bilješke koji se nalazi na glavnoj formi FormGlavna pokreće aktivaciju tj. instanciranje forme FormBilješka.

Kada se forma instancira na njoj se prikaže FormBilješka koja sadrži combobox sa imenima djece te se upisuje sadržaj. Zatim klikom na Spremi bilješku bilješka će se spremiti u bazu podataka.

Klikom na Pošalji bilješke za današnji dan na mail, bilješke će biti poslane na email roditelja čije dijete ima napravljenu bilješku na današnji dan. Također otvoriti će se nova FormBilješkaPoslana koja ispisuje poruku da je mail uspješno poslan te FormBilješkaPoslana ima samo gumb Vrati se natrag koji služi za povratak.


_Autor: Ivan Jure Parać_



### Dijagram slučajeva korištenja

![](https://github.com/foivz/pi21-skovacic2-fpavlis-iparac/blob/master/Documentation/Dijagram%20Slucejevi%20Koristenja.vpd.png?raw=true) 

Dijagram slučajeva korištenja obuhvača svih osam funkcionalnosti za sve vrste korisnika koji su prisutni u našoj aplikaciji. Svaka od funkcionalnosti će biti prikazana na dijagramima slučajeva korištenja svakog pojedinog člana tima.

_Autori: Svi članovi_

### Dijagram slučajeva korištenja - funkcionalnosti: Filip Pavliš 

![](https://github.com/foivz/pi21-skovacic2-fpavlis-iparac/blob/master/Documentation/Filip%20Slucajevi.png?raw=true)

U priloženom dijagramu slučajeva korištenja može se vidjeti funkcionalnosti koje svaki korisnik može obaviti. Svaki korisnik prije korištenja aplikacije mora se prijaviti sa svojom lozinkom i korisničkim imenom, odnosno mora se registrirati ako već nije. Svaku registraciju autorizira korisnik koji ima ulogu administratora. 

Korisnik roditelj, kada napravi svoj korisnički račun, odnosno kada se registrira i prijavi, može prijaviti svoju djecu u vrtić pomoću funkcionalnosti upiši dijete. Također korisnik roditelj može  pregledavati profil svoga djeteta kojeg je upisao te određene stavke može i urediti. Korisnik roditelj ima i mogućnost primanja odnosno pogleda na sve nadolazeće obavijesti koji korisnik s ulogom tete objavljuje. 

Jedino korisnici tete imaju pravu dodavati odnosno izmjenjivati obavijesti te ih kreirati kako bi obavijestili korisnike roditelje  o određenom događaju ili drugim stvarima. 

_Autor: Filip Pavliš_

### Dijagram slučajeva korištenja - funkcionalnosti: Silvio Kovačić

![](https://github.com/foivz/pi21-skovacic2-fpavlis-iparac/blob/master/Documentation/Silvio%20Slucajevi.png?raw=true)

U dijagramu slučajeva korištenja mojih funkcionalnosti isto većinski izvršava tip korisnika teta, no dio izvršava roditelj te administrator. Korisnik teta u mome slučaju pregledava i izmjenjuje podatke o evidencijama ako to želi. Isto tako korisnik teta može evidentirati dolaske djece svaki dan u aplikaciji. Uz sve to korisnik teta može i dodavati bilješke svakom djetetu za koje je nadležna, naravno može i uređivati profile te izmjenjivati bilješke koje je prije napisala. Administrator u slučaju mojih funkcionalnosti može samo dodjeljivati uloge drugim registriranim korisnicima. Zadnji korisnik kojeg još obuhvaćaju moje funkcionalnosti jest Roditelj. Roditelj može jedino pregledavati evidencije svojeg djetata/djece.

_Autor: Silvio Kovačić_

### Dijagram slučajeva korištenja - funkcionalnosti: Ivan Jure Parać

![](https://github.com/foivz/pi21-skovacic2-fpavlis-iparac/blob/master/Documentation/Ivan%20Slucajevi.png?raw=true)

U dijagramu slučajeva korištenja moje funkcionalnosti odvija većinski tip_korisnika teta, te mali dio tip_korisnika roditelj ili administrator. Tako da administrator obavlja funkcionalnost dodavanja uloga te se dodavanje uloga sprema u bazu podataka. Roditelj može pročitati podatke evidencije koje je teta prethodno napravila, te se to čita iz baze. Teta kreira evidenciju dolaska djece, te također može pregledati/izmjeniti podatke evidencije. Također teta može dodati bilješku za svako dijete te se samim time uređuje profil tog djeteta koje je prije upisano, podaci se upisuju u bazu podataka. Također može izmjeniti bilješke djeteta koje se čitaju te zatim zapisuju u bazu podataka. 

_Autor: Ivan Jure Parać_

## Dijagram klasa

![](https://github.com/foivz/pi21-skovacic2-fpavlis-iparac/blob/master/Documentation/DijagramKlasaProjekt.png?raw=true)

_Autori: Svi članovi_