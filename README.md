# Zadaća br. 3 — Razvoj mobilnih aplikacija i servisa 2025/26

# Zadaća 3 — Retrofit API + ViewModel + UI State

Predmet: Razvoj mobilnih aplikacija i servisa  
Semestar: 2025/2026  
Način predaje: putem GitHub Classroom platforme  
Okruženje: Android Studio + Jetpack Compose + Retrofit + Coil

---

## Uvod

Cilj ove zadaće je da studenti primijene znanja iz oblasti:
- komunikacije sa REST API-jima pomoću Retrofit-a,
- korištenja ViewModel-a za upravljanje podacima,
- upravljanja UI stanjem aplikacije,
- prikaza mrežnih podataka i slika u Jetpack Compose-u.

Zadaća je podijeljena u dvije verzije različite težine.  
Student bira i radi **samo jednu verziju** (A ili B).

---

## Pregled verzija

| Verzija | Tema | Cilj | Težina |
|--------|------|------|--------|
| A | API Lista + slika | Lista podataka + osnovni prikaz slike | ⭐⭐⭐☆☆ |
| B | API + korisnički unos + slika | Dinamički API poziv + slike iz API-ja | ⭐⭐⭐⭐⭐ |

Detaljan opis svake verzije dostupan je u dokumentima:

- A.md  
- B.md  

---

## Zadaci

1. Otvorite datoteku A.md ili B.md unutar repozitorija.
2. Pažljivo pročitajte detaljan opis zadatka, funkcionalne zahtjeve i tehničke smjernice.
3. Implementirajte aplikaciju koristeći Jetpack Compose, Retrofit i Coil.
4. Retrofit pozivi moraju biti realizovani kroz ViewModel (bez repository sloja).

---

## Način rada i predaje

### 1. Prihvatite GitHub Classroom poziv

Nakon prihvatanja poziva, automatski će vam biti kreiran vlastiti repozitorij, npr:  
`rmas-zadaca3-imeprezime`.

Nemojte koristiti repozitorije koje ste ranije samostalno kreirali.

---

### 2. Implementacija aplikacije

- Kreirajte Compose aplikaciju u Android Studiju.
- Implementirajte **verziju A ili B** prema specifikaciji.
- API pozivi moraju biti u ViewModel-u.
- UI mora reagovati na promjene stanja (loading, success, error).
- Kod treba biti uredan, čitljiv i logički organizovan.

**Rad sa slikama (obavezno):**
- Verzija A mora prikazati **najmanje jednu sliku** koristeći Coil  
  (slika može biti statički URL ili dio API odgovora).
- Verzija B mora prikazivati **slike koje dolaze direktno iz API odgovora**  
  (npr. avatar, fotografija, thumbnail, ikona).

---

### 3. Dokumentacija (README u vašem repozitoriju)

Vaš lični README mora sadržavati:

- kratak opis implementirane verzije zadatka  
- naziv i link ka API dokumentaciji  
- opis korištenog endpointa  
- objašnjenje odakle dolazi slika i kako se učitava (Coil)  
- screenshot aplikacije (preporučeno)  
- objašnjenje gdje je i kako korišten AI (ako jeste)

---

### 4. Predaja

- napravite commit + push svih datoteka  
- otvorite Pull Request (PR) prema `main` grani  
- naziv PR-a: **Zadaća 3 – Ime Prezime**

Asistent će pregledati i bodovati PR.

---

## Provjera zadaće (odbrana)

Kao i kod prethodnih zadaća:

- student tokom odbrane dobija manju izmjenu zadatka,
- izmjena se mora implementirati bez AI alata,
- student mora razumjeti i objasniti vlastiti kod.

Zadaća koja ne prođe odbranu neće biti bodovana.

---

## Pravila o korištenju AI alata

Dozvoljeno je:
- pojašnjenje Retrofit, Coil i Compose koncepata,
- pomoć pri razumijevanju grešaka,
- generisanje manjih dijelova koda uz razumijevanje.

Zabranjeno je:
- generisanje kompletne aplikacije bez razumijevanja,
- copy–paste rješenja bez objašnjenja,
- prikrivanje ili lažno navođenje korištenja AI alata.

Upotreba AI alata mora biti jasno navedena u README-u.  
Nepravilna ili prekomjerna upotreba AI-a može rezultirati ocjenom 0.

---

## Rok i napomene

- Rok za predaju: **22.12.2025 15:59**  
- Zakašnjele predaje neće biti prihvaćene.  
- Kod koji se ne može build-ati ili generiše greške neće biti bodovan.
