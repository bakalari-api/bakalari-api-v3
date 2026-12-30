# Bakaláři API verze 3

Analýza třetí verze API školního systému Bakaláři.

Toto rozhraní (tedy API) primárně slouží ke komunikaci mezi mobilní aplikací
_Bakaláři OnLine_ a servery jednotlivých škol.

## URL

Všechny adresy [v seznamu endpointů](endpoints.md) začínají lomítkem. Část před
lomítkem se pro každou školu liší, odpovídá umístění webové aplikace Bakaláři.

**Příklad:** Pokud je přihlášení do Bakalářů na adrese
`https://www.example.com:444/login`, pak bude „část před lomítkem“ odpovídat
`https://www.example.com:444`. Adresa modulu marks tedy bude
`https://www.example.com:444/api/3/marks`.

## Hlavičky

Každý požadavek na API (kromě [`/api/login`](login.md)) potřebuje hlavičku
`Authorization` s hodnotou `Bearer $ACCESS_TOKEN`.

Všechny požadavky POST s tělem (body) musí navíc obsahovat hlavičku
`Content-Type` nastavenou na `application/json` nebo
`application/x-www-form-urlencoded`. Fungují obě hodnoty (pravděpodobně i jiné),
ale oficiální aplikace používá `application/json`, proto doporučuji použít právě
tuto variantu.

## Aplikace postavené na Bakaláři API verze 3

- BakaLite – jednoduchý klient s vylepšeným rozhraním. Nabízí téměř všechny
  funkce oficiální aplikace, podporuje offline režim a lze jej nainstalovat jako
  PWA: [Web](https://baka.ttomf.cc), [GitHub](https://github.com/ttomf/bakalite)
- Průměr Známek – aplikace pro výpočet váženého průměru s možností předvídání
  známek (funkční offline):
  [Průměr Známek na Google Play](https://play.google.com/store/apps/details?id=cz.fely.weightedaverage)
- Lepší Rozvrh – rychlejší klient pro rozvrh (funguje i offline).
  [Google Play](https://play.google.com/store/apps/details?id=cz.vitskalicky.lepsirozvrh&utm_source=bakalari-api),
  [GitLab](https://gitlab.com/vitSkalicky/lepsi-rozvrh/)
- Pain - další "lepší rozvrh", ale na míru jen pro pár škol:
  [Web](https://pain.qery.cz), [GitHub](https://github.com/czQery/pain)
- Online token generator – jednoduchý generátor tokenů pro API v1 i v3:
  https://ondrovywebovky.cz/token/
- Java wrapper pro API v3: https://github.com/PanJohnny/Baka4J
- [Plochý rozvrh](https://github.com/Tomsanik/plochy-rozvrh) – snadno dostupný,
  přehledný a aktuální rozvrh jako součást tapety plochy.
- Asynchronní API k Bakalářům
  [async-bakalari-api3](https://github.com/schizza/async-bakalari-api3)
  ([dokumentace](https://async-bakalari-api.schizza.cz))

## Kam dál?

- [**Přihlášení (login)**](login.md)
- [**Endpointy**](endpoints.md)
- [**Příklady**](priklady)
- [Seznam škol](schools_list.md)
- [Bakaláři API v1](https://github.com/bakalari-api/bakalari-api)
- [GitHub organizace Bakaláři API](https://github.com/bakalari-api)
