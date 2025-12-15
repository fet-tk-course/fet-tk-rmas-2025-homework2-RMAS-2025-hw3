# Zadaća 3B — API sa korisničkim unosom + slike (napredna verzija)

## Cilj

Cilj zadatka je provjeriti razumijevanje:
- integracije REST API-ja pomoću Retrofit-a,
- korištenja ViewModel-a za poslovnu logiku,
- upravljanja UI stanjem aplikacije,
- korištenja korisničkog unosa za dinamičko učitavanje podataka,
- učitavanja slika koje dolaze direktno iz API odgovora.

---

## Kontekst

Potrebno je kreirati ekran mobilne aplikacije koji omogućava korisniku da unese određenu vrijednost (npr. ID, naziv, korisničko ime), na osnovu koje se učitavaju podaci sa REST API-ja.

Aplikacija mora reagovati na korisnički unos i ažurirati prikaz u skladu sa dobijenim rezultatima.

---

## Obavezne komponente

### 1) Korisnički unos

Na ekranu mora postojati:
- TextField za unos vrijednosti,
- dugme za pokretanje učitavanja podataka.

Aplikacija mora izvršiti osnovnu validaciju:
- ako je unos prazan, API poziv se ne izvršava i korisniku se prikazuje poruka.

---

### 2) API poziv zasnovan na unosu

API poziv mora zavisiti od korisničkog unosa, na primjer:
- korištenje ID-a u putanji endpointa,
- korištenje query parametra.

Student bira API, ali unos mora direktno uticati na poziv.

---

### 3) ViewModel i stanje aplikacije

- API poziv se izvršava iz ViewModel-a.
- ViewModel mora upravljati stanjem aplikacije:
  - učitavanje,
  - uspjeh,
  - greška.
- UI mora reagovati na svaku promjenu stanja.

---

### 4) Prikaz rezultata i slika

Rezultat API poziva može biti:
- lista podataka ili
- detaljan prikaz jednog objekta.

Prikaz mora:
- sadržavati više informacija iz API odgovora,
- **učitavati najmanje jednu sliku koja dolazi direktno iz API-ja pomoću Coil-a**.

Slike preuzete sa statičkog URL-a **nisu dovoljne** za verziju B.

---

## Pravila

- Retrofit pozivi nisu dozvoljeni u Composable funkcijama.
- Nije dozvoljeno korištenje repository sloja.
- State aplikacije mora biti jasno definisan u ViewModel-u.
- Kod mora biti stabilan, čitljiv i funkcionalan.

---

## README (obavezno)

README datoteka mora sadržavati:

1. Kratak opis zadatka (verzija B – API + korisnički unos).
2. Naziv i dokumentaciju korištenog API-ja.
3. Objašnjenje kako korisnički unos utiče na API poziv.
4. Objašnjenje kako se slike dobijaju iz API-ja i učitavaju pomoću Coil-a.
5. Screenshot ekrana (preporučeno).
6. Informaciju o eventualnoj upotrebi AI alata.

---

## Pravila o AI i provjeri znanja

- Dozvoljena je upotreba AI alata za pomoć pri razumijevanju koncepata.
- Tokom provjere znanja student mora samostalno objasniti rješenje.
- Student mora biti sposoban napraviti izmjenu zadatka bez AI pomoći.
- Zadaća ne nosi bodove bez uspješne odbrane.
