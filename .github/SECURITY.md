# Sigurnost

Titlo radi bez servera i bez naloga: video i tekst ostaju na uređaju. Zato je najveći dio
sigurnosne površine u samoj aplikaciji — učitavanje medija, izvoz i WebView.

## Podržane verzije

Popravke idu samo u **zadnju betu**. Starije verzije se ne krpe; instaliraj novu:

- web: [ermin1990.github.io/Titlo/app](https://ermin1990.github.io/Titlo/app/)
- Android: [`titlo-beta.apk`](https://github.com/ermin1990/Titlo/releases/download/beta/titlo-beta.apk)

| Verzija | Podržana |
| --- | --- |
| zadnja `beta` | ✅ |
| starije | ❌ |

## Kako prijaviti ranjivost

**Ne otvaraj javni issue sa detaljima ranjivosti.** Koristi privatnu prijavu na GitHubu:

1. Otvori [Security → Report a vulnerability](https://github.com/ermin1990/Titlo/security/advisories/new).
2. Napiši šta se dešava, na kojoj platformi (web, Android, iPhone) i kako se ponavlja.

Ako privatna prijava nije dostupna, piši na [`ermin1990`](https://github.com/ermin1990) preko
GitHub poruke.

## Šta uključiti u prijavu

- verzija aplikacije (`0.1.0-beta.N`) i platforma,
- koraci koji dovode do problema,
- šta napadač može da uradi (npr. pročita lokalni projekat, izvrši kod, preuzme fajl),
- po potrebi mali dokaz (fajl ili snimak) — **bez ličnog sadržaja**.

## Šta možemo da obećamo

- Potvrda prijema u roku od **7 dana**.
- Procjena i plan popravke u roku od **14 dana**.
- Javna zahvalnica u popravci, ako to želiš.

## Van opsega

- Napadi koji traže pristup samom uređaju ili root/administrator prava.
- Sadržaj koji korisnik sam učita (npr. zlonamjeran video) ako ne prelazi granice pregledača ili
  WebView-a.
- Rezultati skenera bez objašnjenog scenarija zloupotrebe.
