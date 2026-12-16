# Ivana Radović — UI/UX portfolio

Statički sajt (HTML, CSS, JavaScript) koji se postavlja na GitHub Pages. Ne treba ga instalirati niti „buildovati”: šta je u ovom folderu, to se objavljuje.

## Sadržaj foldera

| Fajl | Šta je |
|---|---|
| `index.html` | Početna: hero, Projekti, Kako radim, O meni, Kontakt |
| `velo.html`, `spendo.html`, `fittrack.html`, `easytraveling.html` | Studije slučaja |
| `404.html` | Stranica za pogrešnu adresu |
| `style.css` | Sav izgled (desktop + mobilni, prelom na 760px) |
| `main.js` | SR/EN prekidač, meni, navigacija, harmonike, galerije |
| `images/` | Sve slike (jedini folder) |
| `favicon.svg` | Ikonica „IR” u tabu pregledača |
| `.nojekyll` | Kaže GitHubu da objavi fajlove onakve kakvi jesu (ne brisati) |

## Objava na GitHub Pages (prvi put)

1. Napravite nalog na github.com, ako ga nemate. Korisničko ime postaje deo adrese sajta.
2. Kliknite **New repository**. Za naziv upišite tačno `korisnickoime.github.io` (vaše korisničko ime umesto „korisnickoime”). Repozitorijum mora biti **Public**. Kliknite **Create repository**.
3. Na stranici novog repozitorijuma kliknite **uploading an existing file**.
4. Otvorite ovaj folder na računaru, označite **sve što je u njemu**, i fajlove i folder `images` (ne sam glavni folder), i prevucite u prozor pregledača. Sačekajte da se otpreme svi fajlovi, pa kliknite **Commit changes**. Folder `images` mora da ostane folder: ako ga pregledač ne prenese (npr. Safari), otpremite ga posebno ili koristite Chrome.
   - `.nojekyll` je skriven fajl. Na Macu ga prikažete sa Cmd + Shift + tačka, a na Windowsu kroz View → Hidden items. Ako ga ne prenesete, sajt će i dalje raditi.
5. Idite na **Settings → Pages**. Pod „Build and deployment” izaberite **Deploy from a branch**, branch **main**, folder **/(root)**, pa **Save**.
6. Posle minut-dva sajt je na adresi `https://korisnickoime.github.io`.

## Izmene kasnije

Otvorite fajl na GitHubu, kliknite olovku (Edit), izmenite i kliknite **Commit changes**. Tekst menjate direktno u `.html` fajlovima (srpski je u blokovima `data-l="sr"`, engleski u `data-l="en"`). Za novu sliku: otvorite folder `images`, pa **Add file → Upload files**. Promena je vidljiva za minut-dva.

## Jedna stvar posle objave

Pregled linka (slika i naslov kad link nalepite u mejl ili na LinkedIn) traži punu adresu slike. Kad znate adresu sajta, u svih 6 HTML fajlova zamenite:

```
<meta property="og:image" content="images/og-image.jpg">
```

sa

```
<meta property="og:image" content="https://korisnickoime.github.io/images/og-image.jpg">
```

## Jezik

Sajt se otvara na srpskom i pamti izbor posetioca. Link koji se otvara direktno na engleskom: `https://korisnickoime.github.io/?lang=en`.
