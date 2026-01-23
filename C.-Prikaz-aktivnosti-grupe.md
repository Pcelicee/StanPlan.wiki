TO DO 

#Dnevnik sastajanja
_**Kontinuirano osvježavanje**_

1. sastanak (online)
* Datum: 17. listopada 2025.
* Prisustvovali: D.Topić, B.Pleše, L.Sever, D.Agejev, V.Gašparac, A.Novalić, D.Vukelić
* Teme sastanka:
> * opis prve teme
>> * LOŠE praćenje i kašnjenje tjednih aktivnosti na projektu
>> * BOLJE dogovoren sastanak uživo za tri dana radi boljeg planiranja projekta
> * opis druge teme
> * potrebno dodati asistenta i demosa na projekt te postaviti i urediti wiki


2. sastanak
* Datum: 20. listopada 2025.
* Prisustvovali: D.Topić, B.Pleše, L.Sever, D.Agejev, V.Gašparac, A.Novalić, D.Vukelić
* Teme sastanka:
> * opis prve teme
>> * raspodjela posla
> * opis druge teme
>> * tehnologija i razvoj aplikacije

3. sastanak
* Datum: 18. prosinca 2025.
* Prisustvovali: D.Topić, B.Pleše, L.Sever, D.Agejev, V.Gašparac, A.Novalić, D.Vukelić
* Teme sastanka:
> * opis prve teme
>> * poboljšanje raspodjele posla
> * opis druge teme
>> * dogovor oko konkretne implementacije 
> * opis treće teme
>> * plan pisanja dokumentacije 

# Plan rada

| Tjedan | Aktivnost                        | Sudionici (akronimi) |
|--------|----------------------------------|----------------------|
| 1.     | Analiza zahtjeva i planiranje    | LS, DT, BP, DA, VG, AN, DV |
| 2.     | Izrada arhitekture i baze        | DT, DA, DV           |
| 3.     | Postavljanje repozitorija i CI/CD| DV, LS               |
| 4.     | Backend inicijalna implementacija| BP, VG, DT           |
| 5.     | Frontend inicijalna implementacija| LS, AN, DV           |
| 6.     | Spajanje backend i baze          | BP, VG, DT           |
| 7.     | Razvoj korisničkog sučelja       | LS, AN, DV           |
| 8.     | Implementacija autentikacije     | BP, VG, LS           |
| 9.     | Integracija s vanjskim servisima | BP, VG, DT       |
| 10.    | Testiranje i QA                  | DA, LS           |
| 11.    | Priprema dokumentacije           | DA, DV               |
| 12.    | Deploy i završna provjera        | DT, DA           |

Legenda akronima: DT - Dominik Topić, BP - Bruno Pleše, LS - Luka Sever, DA - Diana Agejev, VG - Vito Gašparac, AN - Amalija Novalić, DV - Dora Vukelić

# Tablica aktivnosti

_**Kontinuirano osvježavanje**_

Napomena: Doprinose u aktivnostima treba navesti u satima po članovima grupe po
aktivnosti. Potrebno je navesti koliko je sati koja osoba uložila u pojedinu komponentu, možete oblikovati tablicu ili ispisati za svaku osobu.

| Zadaci                               |Luka Sever |Dominik Topić | Bruno Pleše | Diana Agejev |Vito Gašparac | Amalija Novalić | Dora Vukelić |
|------------------------------------  |:---:|:----:|:----:|:-----:|:-----:|:-----:|:--------:|
| Upravljanje projektom                |  12   |      |      |    8   |       |       |          |
| Opis projektnog zadatka              |     |      |   2   |    1   |       |       |          |
| Funkcionalni zahtjevi                |   4  |      |      |   3  |       |       |   1      |
| Opis pojedinih obrazaca              |     |      |      |    4  |       |       |   4      |
| Dijagram obrazaca                    |     |      |      |    2  |       |       |   3      |
| Sekvencijski dijagrami               |     |      |      |   4   |       |       |   4      |
| Opis ostalih zahtjeva                |     |      |      |   1   |       |       |   2      |
| Arhitektura i dizajn sustava         |   4  |   10   |      |   6   |       |       |          |
| Baza podataka                        |     |   12   |      |       |       |       |          |
| Dijagram razreda                     |     |      |      |    1   |       |       |          |
| Dijagram stanja                      |     |      |      |   2   |       |       |          |
| Dijagram aktivnosti                  |     |      |      |   2   |       |       |          |
| Dijagram komponenti                  |     |      |      |   2   |       |       |          |
| Korištene tehnologije i alati        |   5  |      |      |   2   |       |       |          |
| Ispitivanje programskog rješenja     |   1  |   4   |      |       |   3    |       |    3     |
| Dijagram razmještaja                 |     |      |      |       |       |       |          |
| Upute za puštanje u pogon            |   2  |   10   |      |       |       |       |          |
| Sastanci                             |  3  |   3  |   3  |    3  |   3   |  3    |     3     |
| Zaključak i budući rad               |     |      |      |    1  |       |       |          |
| Popis literature                     |     |      |      |   1   |       |       |          |
| Izrada početne stranice              |  2   |      |      |       |       |   3   |          |
| Izrada baze podataka                 |     |   6   |      |       |       |       |          |
| Spajanje s bazom podataka            |     |   4   |      |       |       |       |          |
| Izrada prezentacije                  |     |      |      |       |       |       |          |
| Dizaj korisničkog sučelja            |     |      |      |       |       |       |   9      |
| Izrada korisničkog sučelja           |  1   |      |   5   |   2   |       |   15   |   7      |
| Izrada programske potpore            |  4   |   8   |   45   |   1   |   40    |  10   |    10     |



# Dijagram pregleda promjena 

Prenijeti dijagram pregleda promjena nad datotekama projekta. Potrebno je na kraju
projekta generirane grafove s githuba prenijeti u ovo poglavlje dokumentacije. Dijagrami
za vlastiti projekt se mogu preuzeti s github.com stranice, u izborniku Repository, pritiskom
na stavku Contributors.

# Kjučni izazovi i rješenja


Tijekom razvoja projekta StanPlan suočili smo se s nekoliko ključnih izazova:

**1. Kašnjenje u razvoju i raspodjela zadataka**
	- Zbog opsežnosti zadatka i paralelnog rada na backendu i frontendu, došlo je do kašnjenja u implementaciji nekih funkcionalnosti (npr. kreiranje sastanaka i zgrade). Raspodjela posla je povremeno bila neujednačena, što je utjecalo na dinamiku tima.
    - Nismo ostavili dovoljno vremena za deploy prije prve predaje jer nismo znali opseg posla.
	- *Rješenje:* Bolje smo raspodjelili poslove i pojačali komunikaciju u grupi. Zapamtili smo da treba na vrijeme istražiti koliko vremena je potrebno za odredenu aktivnost.

**2. Tehnički izazovi u integraciji i implementaciji**
	- Integracija s vanjskim servisima (StanBlog) i implementacija e-mail notifikacija pokazali su se zahtjevnima zbog ograničenih resursa i vremena. Dio funkcionalnosti je ostao djelomično implementiran (npr. povezivanje točaka s diskusijama, potpuna automatizacija notifikacija).
	- *Rješenje:* Fokusirali smo se na stabilnu osnovnu funkcionalnost i ostavili napredne mogućnosti za budući rad. Dokumentirali smo ograničenja i planove za proširenje.

**3. Upravljanje bazom podataka i migracijama**
	- Prilagodba aplikacije za rad s H2 i PostgreSQL bazom zahtijevala je dodatno testiranje i prilagodbu SQL shema. Dio migracija je pisan ručno, što je povećalo mogućnost grešaka.
	- *Rješenje:* Uveli smo jasne procedure za testiranje migracija i redovito provjeravali konzistentnost između entiteta i baze.

**4. Testiranje i pokrivenost rubnih slučajeva**
	- Nisu svi rubni slučajevi i neimplementirane funkcionalnosti pokriveni testovima.
	- *Rješenje:* Testirali smo osnovne funkcionalnosti, a za napredne mogućnosti ostavili prijedloge za buduće testove.

**Naučene lekcije:**
- Važnost rane i jasne podjele zadataka te kontinuirane komunikacije u timu.
- Potreba za realnim planiranjem opsega posla i pravovremenim prepoznavanjem ograničenja.
- Dokumentiranje djelomično implementiranih i neimplementiranih funkcionalnosti olakšava budući razvoj i održavanje.


