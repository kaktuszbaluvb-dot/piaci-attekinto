# Piaci áttekintő

Egyoldalas, statikus műszerfal részvénykereskedőknek. A célja, hogy egy pillantással látsszon, mennyire kedvező a környezet a trendkövető, emelkedésre játszó swing kereskedéshez. Az oldal magyar nyelvű, világos és sötét témával, és GitHub Pagesre telepíthető. Nincs szerver és nincs előfizetés. A böngésző nem használ API-kulcsot. A FRED-adatokhoz a munkafolyamat a `FRED_API_KEY` repótitkot használhatja; ha a titok hiányzik, a nyilvános CSV a tartalék.

Az oldal tetején a kereskedési pontszám áll, közvetlenül alatta a napi hírek (összefoglaló és a legnagyobb elmozdulások), majd a Nasdaq trendszűrő és a fő indexek, a piaci szélesség, a volatilitás és a hangulat, a kamatok és a hitelkockázat, a szektorok, végül a vélemény, ha van friss szöveg.

Az oldalon szereplő adatok tájékoztató jellegűek, nem minősülnek befektetési tanácsnak. Az adatok késleltetettek, harmadik féltől származnak, és hibát tartalmazhatnak. Kereskedés előtt az elsődleges forrás a mérvadó.

## Mit jelent az egyes mutató

**Kereskedési pontszám.** 0-tól 100-ig tartó szám. Azt méri, mennyire kedvező a környezet a trendkövető long swinghez. Nem fordított jelzés: az extrém félelem rontja, nem javítja. Öt részpont súlyozott átlaga. Minden rész önmagában is 0–100. Ha egy résznek nincs adata, a súlya a megmaradó részekre oszlik, és a felület kiírja, melyik hiányzik. Ha egy rész elavult adat miatt marad ki, a felület ezt külön kiírja, az utolsó ismert nappal.

| Rész | Súly | Számítás |
| --- | --- | --- |
| Nasdaq-trend | 35% | A Nasdaq Composite záróára a 9 és 20 napos exponenciális, valamint az 50 és 200 napos egyszerű átlaghoz képest. Mind a négy felett 100. Vegyes helyzet 50, és ehhez +10 jár, ha az utolsó 5 kereskedési napon a 9 napos EMA alulról keresztezte a 20 naposat. A 20 napos alatt: 0. |
| Piaci szélesség | 25% | Az S&P 500 és a Nasdaq-100 50 és 200 napos átlag feletti arányának átlaga. 15% → 0 pont, 80% → 100 pont, közte lineáris. Ha a négy arányból valamelyik hiányzik, a többi átlaga számít. |
| Volatilitás | 20% | VIX: 15 vagy alatta 100, 30 vagy felette 0, közte lineáris. Ha a VIX a 3 hónapos VIX felett van, 20 pont levonás. Ha a VIX3M hiányzik, a levonás kimarad, és ez a felületen látszik. |
| Hitelkockázat | 10% | A bóvli felár szintje (3% vagy alatta 100, 8% vagy felette 0) adja a rész 60%-át. A 20 megfigyeléses változás (−0,5 százalékpont vagy jobb 100, +0,5 vagy rosszabb 0) adja a 40%-át. Emelkedő felár ront. Ha a változás nincs meg, csak a szint számít. |
| Hangulat | 10% | CNN Fear & Greed: alap 30 pont plusz az index fele. 10 alatt a nagyon erős félelem plusz pontot kap a visszapattanás esélyéért (0 → 50 pont), 80 felett a nagyon erős kapzsiság pontot veszít (100 → 40 pont). 10-nél 35 pont, 80-nál 70 pont. |

Sávok: 0–39 „Nem érdemes kereskedni”, 40–59 „Óvatosan / fél kockázat”, 60–79 „Kedvező”, 80–100 „Erős piac”. A kijelzett szám a súlyozott átlag egészre kerekítve. A kész végösszeget a Nasdaq záróára még keretezheti: az 50 napos átlag alatt legfeljebb 39, az 50 napos felett de a 20 napos alatt legfeljebb 59 (a 9 napos felett legalább 40), a 9, a 20 és az 50 napos felett nincs felső határ és a pont legalább 40. Az utolsó 60 kereskedési nap pontszáma kis görbén látszik a nagy szám alatt. A részpontok és a keret a „Hogyan számolunk?” lenyílóban, a `trading_score.gate` mezőben a JSON-ban is megvan.

**Nasdaq trendszűrő.** A Nasdaq Composite (^IXIC) záróára négy átlaghoz képest. A 9 és a 20 napos átlag exponenciális (EMA), az 50 és a 200 napos egyszerű (SMA). A felület mind a négyhez kiírja az átlag értékét, a záróár távolságát százalékban, és hogy az ár felette vagy alatta van.

- Záróár mind a négy átlag felett: „Teljes kockázat”. A rövid és a hosszú trend együtt emelkedik.
- Záróár a 9 napos EMA alatt, de a 20 napos EMA felett: „Fél kockázat”.
- Záróár a 20 napos EMA alatt: „Nincs kereskedés”.
- Záróár a 9 és a 20 napos EMA felett, de az 50 vagy a 200 napos SMA alatt: „Fél kockázat”, azzal a megjegyzéssel, hogy a hosszabb távú átlag alatt van.

Ha a 9 napos EMA az utolsó 5 kereskedési napon alulról keresztezte a 20 naposat, kiemelt jelzés jelenik meg a keresztezés napjával. Különben az utolsó felfelé és az utolsó lefelé keresztezés napja látszik.

**Piaci szélesség.** Az S&P 500 és a Nasdaq-100 összetevői közül hány százalék zár a saját 50 és 200 napos mozgóátlaga felett. Magas érték széles emelkedést jelent, alacsony érték azt, hogy a részvények többsége gyenge, még ha az indexet néhány nagy papír tartja is. Az oldalon négy gyűrű mutatja az aktuális százalékot: 20% alatt piros, 20–80% között zöld, 80% felett arany, vékony jelölővel a 20% és 80% határnál. Alatta az 5 kereskedési nappal korábbihoz mért változás látszik. Ha van emelkedő és csökkenő darabszám, az osztott sávként jelenik meg. Vonalgrafikon nincs; a történet a JSON-ban megmarad.

**VIX.** Az S&P 500 opciókból számolt, 30 napos implikált volatilitása. 15 alatt nyugodt a piac, 20–30 között emelkedett a bizonytalanság, 30 felett már félelem.

**VIX lejárati szerkezet.** A 9 napos, a 30 napos (VIX) és a 3 hónapos volatilitás egymáshoz képest. Ha a hosszabb lejárat drágább (contango), a piac nem áraz közeli sokkot. Ha a rövid lejárat a drágább (backwardation), a közeli félelem magasabb: ez stresszes környezet.

**CNN Fear & Greed.** 0-tól 100-ig tartó összesített hangulatindex. Az alacsony érték félelmet, a magas kapzsiságot jelent. Önmagában nem kereskedési jelzés.

**AAII bika/medve felmérés.** Az amerikai kisbefektetők heti szavazata arról, merre várják a piacot a következő hat hónapban. A bika és a medve arányának különbsége a lényeg. A nagyon magas medve-arányt sokan túlzott pesszimizmusként olvassák.

**Put/call arány.** A CBOE részvényopciós put és call forgalmának 5 napos átlaga. 0,7 alatt kevés a védelmi vétel, 1 felett a putok vannak többségben.

**Bóvli kötvényfelár.** Az amerikai gyenge besorolású vállalati kötvények hozamtöbblete az állampapír felett (ICE BofA OAS). Táguló felár kockázatkerülést, szűkülő felár kockázatvállalást jelez.

**Indexek.** Az S&P 500, a Nasdaq-100, a Nasdaq Composite, a Dow Jones, a Russell 2000, a DAX és a BUX záróára, napi változása, valamint a távolsága a saját 50 és 200 napos átlagától. A pozitív távolság azt jelenti, hogy az index az átlag felett van.

**Amerikai hozamok.** A 3 hónapos, 2 éves, 10 éves és 30 éves állampapír hozama, valamint a 10 éves és a 2 éves hozam különbsége. A negatív különbség fordított görbe: a piac gyakran lassulásként olvassa.

**Szektorok.** Az S&P 500 tizenegy GICS szektora SPDR ETF-eken (XLK, XLF, XLV, XLY, XLP, XLE, XLI, XLB, XLU, XLRE, XLC), magyar névvel. Az elsődleges sor az utolsó 5 kereskedési nap hozama, a legerősebbtől a leggyengébbig. Mellette az 1 hónap (21 kereskedési nap), az év eleje óta mért hozam, és a különbség az S&P 500 ETF-hez (SPY) képest ugyanazon a héten. A pozitív különbség felülteljesítés. A három legerősebb és a három leggyengébb ki van emelve.

**A nap legfontosabb eseményei.** Felül egy kézzel írt, magyar napi összefoglaló, alatta az S&P 500 és a Nasdaq-100 öt legnagyobb emelkedője és öt legnagyobb esője az utolsó kereskedési napon: ticker, cégnév, százalékos változás. Mindkét index nagy kapitalizációjú, ezért törpepapír nem kerül a listára. Ha egy szűrt hírügynökségi cím említi a papírt vagy a céget, a sor alatt kis hivatkozás jelenik meg. Az összefoglaló nem a lekérő scriptből készül.

### Napi összefoglaló (`web/data/news_summary.json`)

Ezt egy külső folyamat írja, hétköznap reggel, a `main` ágra. A `scripts/fetch_data.py` nem olvassa felül és nem írja. A fájl commitja a `main` ágon újraindítja a közzétételt.

Ha az `items` tömb üres, vagy a `date` három napnál régebbi (Európa/Budapest szerint), az oldal a „Nincs friss összefoglaló” megjegyzést mutatja a számok helyett.

```json
{
  "date": "YYYY-MM-DD",
  "updated_at": "ISO8601 időzóna-eltolással",
  "headline": "Egy mondatos magyar tanulság a napról.",
  "items": [
    {
      "title": "Rövid magyar cím",
      "summary": "Egy-két mondatos magyar összefoglaló.",
      "impact": "pozitív",
      "tickers": ["NVDA"],
      "source": "Reuters",
      "url": "https://..."
    }
  ]
}
```

| Mező | Jelentés |
| --- | --- |
| `date` | A kereskedési nap, `YYYY-MM-DD`. Három napnál régebbi fájl nem jelenik meg. |
| `updated_at` | Az írás ideje, ISO-8601, eltolással (például `2026-11-02T07:30:00+01:00`). |
| `headline` | Egy mondatos magyar tanulság. |
| `items` | 3–5 elem. Üres tömbnél az oldal nem mutat összefoglalót. |
| `items[].title` | Rövid magyar cím. |
| `items[].summary` | Egy-két mondatos magyar kifejtés. |
| `items[].impact` | `pozitív`, `negatív` vagy `semleges`. |
| `items[].tickers` | Érintett tickerek, lehet üres tömb. |
| `items[].source` | A forrás neve. |
| `items[].url` | A forrásra mutató `http` vagy `https` cím. |
| `opinion` | Nem kötelező. Ha hiányzik, üres, vagy a frissessége lejárt, a Vélemény szekció nem jelenik meg. |

### Vélemény (`opinion` a `news_summary.json` fájlban)

Ugyanaz a külső folyamat írhatja, mint a napi összefoglalót. A `scripts/fetch_data.py` ezt a mezőt sem olvassa felül. A szekció a lap végén van, a többi rész után. A navigációban a Vélemény link csak akkor látszik, ha a kártya megjelenik.

A frissesség ugyanaz, mint az összefoglalóé: az `updated_at` (vagy ha az nincs, a `date`) naptári napja Európa/Budapest szerint legfeljebb három napos lehet. Régebbi, hiányzó vagy üres szövegnél a szekció rejtve marad. A felület minden szöveget escapel. A figyelőlista jegyei nagybetűvel kezdődnek, és csak betűt, számot, pontot, kötőjelet vagy egyenlőségjelet tartalmazhatnak, legfeljebb 13 karakteren. Az érvénytelen jegy kimarad. Legfeljebb öt jegy jelenik meg.

```json
{
  "opinion": {
    "text": "Öt mondat körüli magyar vélemény a heti swingről.",
    "watchlist": [
      {"ticker": "NVDA", "note": "Rövid magyar megjegyzés."}
    ],
    "updated_at": "2026-12-15T05:50:00+01:00"
  }
}
```

| Mező | Jelentés |
| --- | --- |
| `opinion.text` | Rövid magyar szöveg, körülbelül öt mondat. Üresen a szekció nem jelenik meg. |
| `opinion.watchlist` | 3–5 jegy a szokásos írásban. Lehet üres tömb: akkor csak a szöveg látszik. |
| `opinion.watchlist[].ticker` | Jegy, például `NVDA`. Érvénytelen alak nem jelenik meg. |
| `opinion.watchlist[].note` | Egy rövid magyar mondat a jegyhez. |
| `opinion.updated_at` | Az írás ideje, ISO-8601, eltolással. Ebből számoljuk a három napos frissességet. |

A kártya alján mindig ez a sor áll: „Az asszisztens véleménye az oldal adatai és a hírek alapján. Nem minősül befektetési tanácsnak.”

**Dollárindex, arany, WTI olaj, bitcoin.** A részvényeken kívüli, gyakran együtt figyelt piacok.

Ha egy forrás nem válaszol, a kártya nem ürül ki: az utolsó sikeres érték marad, a dátumával és „utolsó ismert adat” jelzéssel. Ha még sosem sikerült a lekérés, a kártya „nem elérhető”.

## Megjelenés

A felület rendszer-betűt használ, a számok táblázatosak. A világos és a sötét téma külön van megtervezve. Az alapértelmezés a böngésző `prefers-color-scheme` beállítását követi; a fejléc kapcsolója után a választás a `localStorage`-ban megmarad (`piaci-theme`). A téma a betöltés előtt beáll, hogy ne villanjon fel a rossz változat. A grafikonok a témával együtt színeződnek át.

## Adatforrások

| Mutató | Forrás |
| --- | --- |
| S&P 500 és Nasdaq-100 összetevők | Angol Wikipedia. A listák a `cache/` mappában is megvannak. Ha a Wikipedia nem elérhető, a gyorsítótár marad. |
| Szélesség | Saját számítás. Az összetevők osztalékkal és felosztással igazított napi záróárából (Yahoo Finance, `yfinance`) készül a 50 és 200 napos átlag, majd a felett záró papírok aránya. |
| Indexek, VIX, VIX9D, VIX3M, dollárindex, arany, olaj, bitcoin, szektor ETF-ek, SPY | Yahoo Finance, kulcs nélkül. |
| BUX | A Budapesti Értéktőzsde ingyenes historikus letöltése. |
| Állampapír hozamok és a 10 év−2 év spread | FRED: először a hivatalos API (`api.stlouisfed.org/fred/series/observations`, `file_type=json`, sorozatok: `DGS3MO`, `DGS2`, `DGS10`, `DGS30`, `T10Y2Y`), a `FRED_API_KEY` környezeti változóból. Ha a titok hiányzik vagy az API nem válaszol, a nyilvános CSV (`fred.stlouisfed.org`) a tartalék. Ha az sem, az amerikai pénzügyminisztérium napi hozamgörbéje; a 10 év−2 év különbséget ilyenkor a két hozam különbségeként számoljuk. |
| Bóvli kötvényfelár | Ugyanaz a FRED-út, sorozat: `BAMLH0A0HYM2` (ICE BofA US High Yield OAS). Ennek nincs Treasury-megfelelője: ha mindkét FRED-út elbukik, az utolsó ismert érték marad. |
| Fear & Greed és put/call | A CNN nyilvános Fear & Greed végpontja. |
| AAII | Az [AAII Sentiment Survey](https://www.aaii.com/sentimentsurvey) nyilvánosan kiírt heti eredményei. |
| Napi összefoglaló | Kézi `web/data/news_summary.json`. A lekérés nem írja felül. |
| Napi elmozdulás | A már letöltött S&P 500 és Nasdaq-100 záróárak. Ha egy cím említi a papírt, a hivatkozás CNBC, MarketWatch, Bloomberg vagy Reuters RSS-ből jön. A CNBC elsődleges címe a `www.cnbc.com` eszköz-RSS, a `search.cnbc.com` csak tartalék: a keresőcím a Actions-gépről néha nem hírfolyamot ad. Az AP saját RSS-e kulcs nélkül nem elérhető. A CNBC hiánya a napi elmozdulást nem állítja meg, csak a papír melletti hivatkozásból maradhat ki. |
| Kereskedési pontszám és Nasdaq trendszűrő | Származtatott. A `scripts/fetch_data.py` a már letöltött adatokból számolja. |

A `fred.stlouisfed.org` CSV a GitHub Actions gépről gyakran megnyílik, de a törzs nem érkezik meg, ezért a hosszú újrapróbálás csak késleltette a futást, és a régi bóvli felár maradt bent. A lekérés ezért először a hivatalos FRED API-t hívja, rövid időkorláttal, egy próbálkozással útonként. A kulcs a `FRED_API_KEY` repótitok, a munkafolyamat környezeti változóként adja át. A kulcs nem kerül a repóba és nem a naplóba. Ha a titok hiányzik, a napló ezt kiírja, és a CSV a tartalék. Ha egy forrás így is elbukik, a futás zöld marad, de a napló `FIGYELMEZTETÉS` sorral jelzi, és elavult adatnál a kereskedési pontszám kiírja, melyik rész maradt ki.

A CBOE régi, nyilvános put/call CSV-je 2019 októbere óta nem frissül, a teljes történet pedig fizetős. Ezért a put/call a CNN által közölt 5 napos átlag. Az AAII 1987-ig visszanyúló teljes táblája csak tagnak tölthető le; az oldal a nyilvános heteket gyűjti.

A szélesség, a VIX és az indexek története minden futáskor újraszámolható körülbelül három év napi árból. A hozamokból öt év marad a fájlban. Ahol a forrás csak az utolsó elemeket adja (AAII, hírek), a korábbi pontok a `web/data/dashboard.json` fájlban megmaradnak, a híreknél csak az időablakon belüliek.

## Hogyan lesz élő az oldal

A munkafolyamat fájljának a `main` ágon kell lennie, különben az ütemezés nem indul. Először tehát ezt a pull requestet be kell olvasztani.

1. **Olvaszd be a pull requestet a `main` ágba.** A repóban van mintaadat, az oldal ezzel is kirajzolódik.
2. **Engedélyezd, hogy a munkafolyamat visszaírhasson a repóba.**  
   Settings → Actions → General → Workflow permissions → **Read and write permissions**.
3. **Kapcsold be a GitHub Pagest.**  
   Settings → Pages → Build and deployment → Source: **GitHub Actions**.
4. **Add hozzá a FRED kulcsot.**  
   Settings → Secrets and variables → Actions → New repository secret → név: `FRED_API_KEY`. Ingyenes kulcs kérhető a [FRED-től](https://fred.stlouisfed.org/docs/api/api_key.html). A kulcs értéke nem kerül a repóba. Kulcs nélkül a frissítés a nyilvános CSV-re és a hozamoknál a Treasury tartalékra áll.
5. **Indítsd el kézzel az első futást.**  
   Actions → **Adatfrissítés és közzététel** → Run workflow → Branch: `main` → Run workflow.  
   A „FRED útvonalak diagnosztikája” négyzet csak a két FRED-utat próbálja, és kiírja, melyik válaszolt. Nem frissít adatot, nem commitol, és nem teszi közzé az oldalt. A kulcs ekkor sem kerül a naplóba. A négyzet nélkül a szokásos frissítés fut. Közzététel csak a `main` ágról történik.
6. Az oldal címe: <https://piac.trademe.hu/>  
   A korábbi cím, <https://kaktuszbaluvb-dot.github.io/piaci-attekinto/>, a saját domainre irányít át. A `web/CNAME` fájl a szándékot rögzíti; a domaint a Pages beállításaiban kell megadni.

A közzététel a css, js és vendor fájlok címéhez egy rövid commit-azonosítót ír (`?v=`), és a JSON-t a böngésző nem tárolja. Így egy új felület nem keveredik a régi, gyorsítótárazott stílussal.

Ezután a munkafolyamat hétfőtől péntekig kétszer fut: 23:30 UTC-kor (amerikai zárás után; télen 18:30, nyáron 19:30 New York-i idő) és 05:30 UTC-kor (európai reggel; télen 06:30, nyáron 07:30 Budapest). Kézzel is indítható. A `web/data/news_summary.json` módosítása a `main` ágon szintén elindítja, így a reggeli összefoglaló kikerül az oldalra. A futás a saját adatcommitja előtt `rebase`-eli magát a távoli ágra, és csak a `cache/` mappát meg a `web/data/dashboard.json` fájlt commitolja, a kézi összefoglalót nem. A `github-actions` bot push-a nem indít új kört. Egyidejű futások ugyanabba a sorba állnak. Amerikai ünnepen is elindul, de ilyenkor a piaci dátum az előző kereskedési nap marad. Egy forrás hibája nem állítja meg a többit, és nem teszi sikertelenné a közzétételt. Az „Utolsó frissítés” mindig Európa/Budapest időzónában látszik, a „piaci nap” pedig az utolsó S&P 500 zárás napja.

## Helyi megtekintés és kézi frissítés

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python scripts/fetch_data.py
python -m http.server -d web 8080
```

Nyisd meg a <http://127.0.0.1:8080> címet. A `file://` megnyitás nem tölti be a JSON-t, kell a helyi szerver.

A `scripts/fetch_data.py` újra letölti a forrásokat, újraszámolja a szélességet, a szektorokat és a híreket, és összefésüli a történetet a meglévő `web/data/dashboard.json` fájllal. Egy forrás hibája nem állítja meg a többit.
