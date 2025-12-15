# Zadaća 3A — API Lista + slika (osnovna verzija)

## Cilj

Cilj zadatka je provjeriti razumijevanje:
- osnovne integracije REST API-ja pomoću Retrofit-a,
- korištenja ViewModel-a za upravljanje podacima,
- upravljanja UI stanjem aplikacije,
- prikaza liste podataka i slika u Jetpack Compose-u.

---

## Kontekst

Potrebno je kreirati ekran mobilne aplikacije koji učitava podatke sa javnog REST API-ja i prikazuje ih u obliku liste.

Aplikacija ne zahtijeva korisnički unos — podaci se učitavaju automatski (npr. pri pokretanju aplikacije ili klikom na dugme).

---

## Obavezne komponente

### 1) Učitavanje podataka sa API-ja

Aplikacija treba:
- koristiti javni REST API po izboru studenta,
- učitati listu podataka sa API-ja,
- mapirati odgovor API-ja u odgovarajuće data klase.

Poziv API-ja mora biti realizovan pomoću Retrofit-a.

---

### 2) ViewModel i upravljanje stanjem

Podaci se moraju učitavati kroz ViewModel.

ViewModel mora upravljati stanjem aplikacije i obuhvatiti najmanje sljedeća stanja:
- stanje učitavanja podataka,
- stanje uspješnog učitavanja,
- stanje greške u slučaju neuspješnog poziva.

UI mora reagovati na promjenu stanja.

---

### 3) Prikaz liste podataka

Podaci dobijeni sa API-ja moraju biti prikazani u:
- LazyColumn ili
- LazyVerticalGrid.

Svaka stavka u listi mora prikazivati:
- najmanje dvije informacije iz API odgovora,
- **najmanje jednu sliku učitanu pomoću Coil-a**.

Slika može biti:
- dio API odgovora, ili
- preuzeta sa statičkog URL-a (npr. placeholder slika).

---

### 4) Prikaz stanja aplikacije

Aplikacija mora imati:
- jasan indikator da se podaci učitavaju,
- poruku o grešci ako dođe do problema prilikom učitavanja podataka.

---

## Pravila

- Retrofit pozivi ne smiju biti direktno u Composable funkcijama.
- Pozivi API-ja moraju se izvršavati unutar ViewModel-a.
- State aplikacije mora biti jasno definisan i povezan sa UI-jem.
- Kod treba biti organizovan, čitljiv i funkcionalan.

---

## README (obavezno)

README datoteka mora sadržavati:

1. Kratak opis zadatka (verzija A – API lista).
2. Naziv i link ka API dokumentaciji.
3. Opis endpointa koji se koristi.
4. Objašnjenje kako se učitava slika (Coil).
5. Screenshot ekrana (preporučeno).
6. Informaciju o eventualnoj upotrebi AI alata.

---

## Pravila o AI i provjeri znanja

- Dozvoljena je upotreba AI alata za objašnjenje grešaka i koncepata, uz navođenje u README-u.
- Nije dozvoljeno koristiti AI za kompletno rješenje bez razumijevanja.
- Tokom provjere nije dozvoljena upotreba AI alata.
- Student mora biti sposoban objasniti svoj kod i napraviti manju izmjenu na licu mjesta.
- Zadaća ne nosi bodove bez uspješne odbrane.
