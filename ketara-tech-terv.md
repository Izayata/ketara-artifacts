# Ketara — Tech terv (alfa) v0.10

*Élő dokumentum. Helyben frissül, ahogy a döntések megszületnek.*
*Alapja: PRD v1.10, Folyamatok és képernyők v0.28, UX-terv v0.20, prototípus v1.1.*
*Utolsó frissítés: 2026-12-26 (5.1, 5.5, 7.2, 8.1, 8.4, 10.: vonalkód, backlog E15). Előtte 2026-12-12 (7.6: a túra 7. lépése, `replay`, és a kihagyás utáni buborék, S13.7). Előtte 2026-11-15 (2. betűtípus: rendszerbetű; 8.1 a megoldó workerje is előre gyorsítótárban, a ketara-app PR #14 szerint; 8.3: az iOS-tipp minden iOS-böngészőben és az első Kereten is, PR #15; 2026-11-21: 5.4, 7.2, 7.6, 14.: interaktív bevezető, backlog E14; 2026-11-28: alapja frissítve, S13.1 a tech tervet nem érinti; 2026-11-29: alapja frissítve, S13.2 a tech tervet nem érinti; 2026-12-11: 7.2, 7.6: az E14 kódjának eltérései, ketara-app PR #19; 2026-12-12: alapja frissítve, S13.4 a tech tervet nem érinti; 2026-12-12: 6.4, 7., 7.6: a „Kész" megszűnik, a `done` csak régi adatból olvasva, S13.5)*

---

## 1. Mit épít az alfa

Az alfa a PRD v1.2 teljes v1-es scope-ja (PRD 4.), **szerver nélkül**: egy statikus
weboldal, amely a böngészőben fut, és minden adatot az eszközön tárol. Nincs fiók,
belépés, szinkron, adatbázis, analitika és export (PRD 5.).

Kinek: a projektgazda és néhány más ketogén étrendet követő tesztelő (PRD 8.1/3). Az
alfa célja kideríteni, van-e igény a terméken túl a projektgazda körén.

**Nem célja:** pénzt keresni. A PRD szerint a v1 ingyenes. Ha a termék beindul és
fizetőssé válik, az új döntés; a terv ehhez kilépési utat tart nyitva (12.).

## 2. Döntések egy helyen

| Téma | Döntés | Ki döntötte |
|---|---|---|
| Hosztolás | **GitHub Pages**, közvetlenül a privát `Izayata/ketara-app` repóból (**GitHub Pro** előfizetés kell hozzá) | felhasználó, 2026-11-13 |
| Kód | **React + TypeScript**, Vite | felhasználó |
| Repó | `Izayata/ketara-app`, **privát** marad (a termék később pénzt hozhat) | felhasználó, 2026-11-13 |
| Alapanyaglista | **JSON fájl**; kötelező mezők: id, név, kcal, fehérje, zsír, szénhidrát (+ a PRD által megkövetelt mezők, 5.) | felhasználó |
| kcal | A kcal-sáv **mindenhol 4/4/9-cel** számol (PRD 6.1 változatlan). A JSON kcal-értéke csak **ellenőrző adat** | felhasználó, 2026-11-13 |
| A lista összeállítása | A **felhasználó** állítja össze; a terv a formátumot és az ellenőrző szkriptet adja | felhasználó, 2026-11-13 |
| iOS adatvesztés | **Egyszeri, bezárható tipp** minden iOS-böngészőben (az alkalmazásba építettek kivételével): tedd a kezdőképernyőre (8.3) | felhasználó, 2026-11-13; 2026-11-15 |
| Nyelv | Tervek és felület magyarul; kód, azonosítók, commitok angolul | felhasználó, 2026-11-13 |
| Helyi tárolás | `localStorage`, verziózott séma, migrációk (7.) | terv |
| Offline | Telepíthető PWA, service worker (8.) | terv (PRD 6.6 követeli) |
| Útvonalak | Hash-alapú (`#/tanyerjaim`), mert a Pages nem tud SPA-átirányítást (9.) | terv |
| Megoldó | A prototípus `solver.js`-ének TS-portja, saját szimplex, külső LP-könyvtár nélkül (6.) | terv (a 2026-10-26-i tervből átvéve) |
| Tesztek | Vitest; a PRD példái és a prototípus mint orákulum (6.4) | terv |
| CI/CD | GitHub Actions: ellenőrzés minden PR-on, deploy a `main`-ről (11.) | terv |

A 2026-10-26-i tech tervből (Cloudflare Workers, D1, Dexie, saját belépés, titkosítás,
analitika) a scope-vágás után csak a Vite, a PWA, a megoldó portja és a CI marad meg.

## 3. Architektúra

```
┌──────────────────────── böngésző (telefon) ────────────────────────┐
│                                                                     │
│  UI (React)  ──►  állapot (reducer)  ──►  tárolás (localStorage)    │
│      │                  │                                           │
│      │                  ▼                                           │
│      │          tartomány: megoldó, szabályok, szövegek             │
│      │                  ▲                                           │
│      └──── gondozott lista + konfiguráció (JSON, a buildbe fordítva)│
│                                                                     │
│  service worker: minden fájl gyorsítótárban → offline működés       │
└─────────────────────────────────────────────────────────────────────┘
                 ▲  egyszer letöltve, utána csak frissítéskor
        GitHub Pages (statikus fájlok, HTTPS)
```

Azure-hasonlattal: olyan, mint egy **Azure Static Web App API nélkül**. Nincs Functions,
nincs Cosmos DB: a „backend" a böngésző maga. A GitHub Pages a Static Web Apps statikus
hosztolásának felel meg, a GitHub Actions a deploy pipeline.

**Rétegek, és ki mit importálhat:**

| Réteg | Mappa | Függ |
|---|---|---|
| Megoldó | `src/solver/` | semmitől (tiszta TS, nincs React, nincs böngésző-API) |
| Tartomány | `src/domain/` | megoldó, adattípusok (referencia-forrás, ⚠-tippek, mentési szabályok, Keret-ellenőrzés) |
| Adat | `src/data/` | gondozott lista és konfiguráció betöltése, típusai |
| Tárolás | `src/storage/` | tartomány típusai; csak ez a réteg nyúl a `localStorage`-hoz |
| Állapot | `src/state/` | tartomány, adat, tárolás típusai; tiszta reducer, nincs React, nincs böngésző-API; a megoldót egy helyen hívja (`computePlateView`) |
| Szövegek | `src/texts/hu.ts` | — |
| UI | `src/ui/` | minden fenti |

A megoldó és a tartomány **nem ismeri a Reactot**, így Node-ban tesztelhető, és ha egyszer
szerver vagy natív app kell, változatlanul átvihető. Ezt egy ESLint import-szabály őrzi.

## 4. Repó és eszközök

`Izayata/ketara-app` (privát), egyetlen csomag:

```
data/ingredients.json        gondozott alapanyaglista (5.)
data/config.json             kategóriák, alapértékek, Keret-küszöbök (5.4)
scripts/validate-data.ts     a két JSON ellenőrzése (5.5)
src/solver/                  simplex.ts, evaluate.ts, stages.ts, rounding.ts, solvePlate.ts
src/domain/                  reference.ts, hints.ts, keret.ts, plates.ts, format.ts
src/storage/                 schema.ts, migrations.ts, store.ts
src/texts/hu.ts              minden felületi szöveg (Folyamatok 7.)
src/ui/                      screens/, sheets/, components/
public/                      ikonok, manifest, betűtípusok
tests/                       megoldó- és tartománytesztek, PRD-példák, orákulum
.github/workflows/           ci.yml, deploy.yml
```

| Eszköz | Választás | Miért |
|---|---|---|
| Nyelv | TypeScript, `strict` | a felhasználó döntése |
| Build | Vite | gyors, statikus kimenet, a React alapértelmezett eszköze |
| UI | React 19 | a felhasználó döntése |
| Állapot | `useReducer` + context, egy store | kevés képernyő, kevés adat; nincs Redux |
| Stílus | sima CSS változókkal (a prototípus tokenjei), CSS Modules | nincs futásidejű CSS-könyvtár |
| Betűtípus | **Rendszerbetű** (SF Pro / Roboto, UX 9.); nincs betűfájl | felhasználó, 2026-11-15 (T11.5.1); a prototípus Google Fonts-a offline és adatvédelem miatt nem maradhatott |
| Tesztek | Vitest, fast-check (tulajdonság-alapú), Playwright (néhány végponttól végpontig teszt) | |
| Csomagkezelő | pnpm | |
| Minőség | ESLint, Prettier, `tsc --noEmit` | |
| Függőségek | Dependabot, havonta | |

## 5. Az alapanyaglista (JSON)

### 5.1 Mezők

A felhasználó által kért hat mező mellé a PRD további mezőket követel meg:

| Mező | Típus | Kötelező | Honnan jön a kötelezettség |
|---|---|---|---|
| `id` | string, `kebab-case`, pl. `tojas` | igen | felhasználó |
| `name` | string, magyar név, pl. „Tojás" | igen | felhasználó |
| `kcal` | szám, 100 g-ra, nyersen | igen | felhasználó (csak ellenőrző adat, 5.3) |
| `protein` | szám, g / 100 g, nyersen | igen | felhasználó |
| `fat` | szám, g / 100 g, nyersen | igen | felhasználó |
| `carbohydrate` | szám, g / 100 g, nyersen, **rosttal együtt** (5.1) | igen | felhasználó |
| `category` | a hat kategória-azonosító egyike (5.4) | igen | PRD 4.2, 6.3: minden alapanyag pontosan egy kategóriába tartozik; a csere és az alapérték ebből jön |
| `accusative` | string, a név tárgyesete, pl. „tojást" | alap tételnél igen | a mondatok („137 g tojást", Folyamatok 7.) helyes magyarsága; a prototípus is tárolja |
| `defaultGrams` | szám, opcionális | nem | PRD 6.3: egyedi (gondozói) alapérték-felülírás, pl. saláta 50 g |
| `sample` | `true`, opcionális | kategóriánként pontosan egy | PRD 6.4: kategóriánként egy mintaalapanyag a rögzítés nélküli ⚠-tippekhez |
| `brand` | string, opcionális, pl. „A márka" | nem | PRD 6.2: a név mellett látszik; a `name` + `brand` pár egyedi |
| `barcodes` | string-lista, pl. `["5991234567890"]`, opcionális | nem | PRD 6.2: 8 vagy 13 számjegy, **szövegként** (a kezdő 0 számít); egy sornak több is lehet, ha ugyanannak a terméknek több kiszerelése van |
| `source` | `{ "db": "usda-fdc", "fdcId": 171287 }` vagy `{ "db": "label", "carbohydrate": 1.5, "fibre": 0.5, "checked": "2026-12-26" }` | igen | PRD 4.2: minden szám visszakereshető. USDA: nyers értékek. `label`: a csomagolás szénhidrátja és rostja külön, ahogy oda van írva, és az ellenőrzés napja; ha a címkén nincs rost, `fibre: null`, és 0-val számolunk |
| `retired` | `true`, opcionális | nem | 5.2: kivezetett tétel, a választóban nem jelenik meg |

A szénhidrát **rosttal együtt** értendő, mert az orvos / dietetikus a rosttal együtti
szénhidrátot nézi (a felhasználó döntése, 2026-11-13). A listába ezért az USDA
**„Carbohydrate, by difference"** értéke kerül változatlanul (ez a rostot tartalmazza).

Címkéről felvett sornál (`source.db: "label"`) a `carbohydrate` a címke szénhidrátjának és
rostjának összege, mert az EU-s címke rost nélkül adja meg (E15).

**Figyelem, saját alapanyag:** a magyar és az EU-s csomagolásokon a „Szénhidrát" sor
**rost nélkül** szerepel, a rost (ha fel van tüntetve) külön sorban. Ha a felhasználó a
csomagolásról a szénhidrátot írja be, a saját alapanyag kevesebb CH-t kap, mint a
valóság. Ezért a Saját alapanyag lapon a szénhidrát mező alatt egy emlékeztető sor áll
(Folyamatok 6.2); külön Rost mező nincs (15./4).

### 5.2 A fájl szerkezete és verziózása

```json
{
  "version": 3,
  "updated": "2026-11-20",
  "items": [
    {
      "id": "tojas",
      "name": "Tojás",
      "accusative": "tojást",
      "category": "protein",
      "kcal": 143,
      "protein": 12.6,
      "fat": 9.5,
      "carbohydrate": 0.7,
      "sample": true,
      "source": { "db": "usda-fdc", "fdcId": 171287 }
    }
  ]
}
```

*(A számok a formátumot mutatják; a végleges értékeket a felhasználó tölti ki.)*

Szabályok, mert a felhasználó tányérjai és „legutóbb használt" értékei **id szerint**
hivatkoznak a gondozott tételekre:

- Az `id` **soha nem változik és soha nem használható újra.** Átnevezés csak a `name`-et
  érinti.
- Tétel **nem törölhető** a fájlból, csak `retired: true` lesz. Kivezetett tétel a
  választóban és a cserében nem jelenik meg, de a már mentett tányérban működik tovább.
- Tápérték-javítás szabad: a következő számolás már az új értékkel fut, a mentett tányér
  ettől eltérhet, és a „{Név} frissítése" gomb megjelenik (PRD 6.5 erre fel van készítve).
- Minden változás növeli a `version` számot. A Keret alján kiírjuk: „Alapanyaglista:
  3. változat".

A fájl **a buildbe fordul** (`import`), nem futásidőben töltődik le: így a service worker
a többi fájllal együtt gyorsítótárazza, és nincs külön „még nem töltődött le" állapot.

### 5.3 A kcal-mező szerepe

A kcal-sáv mindenhol `4 × CH + 4 × fehérje + 9 × zsír` szerint számol (PRD 6.1), a
gondozott és a saját alapanyagnál egyaránt. A JSON `kcal` mezője ezért nem kerül a
megoldóba. Arra való, hogy az ellenőrző szkript **elírást fogjon**: ha a 4/4/9-es érték
15%-nál jobban eltér a tárolt kcal-tól, figyelmeztet (az USDA saját szorzói miatt
néhány százalék eltérés normális). Saját alapanyagnál nincs kcal-mező (PRD 6.5
változatlan).

### 5.4 Konfiguráció (`data/config.json`)

Ami nem alapanyag, de a gondozó vagy a dietetikus állítja:

- a hat kategória: `protein` (Fehérjeforrás), `grain` (Gabonaköret), `vegetable`
  (Zöldség), `fat` (Zsiradék), `fruit` (Gyümölcs), `dairy` (Tejtermék), mindegyik
  magyar névvel és alapértékkel (100 / 10 / 100 / 30 / 50 / 50 g, PRD 6.3);
- a Keret gyanús-érték küszöbei (1200 kcal, 50 g fehérje, 10%, PRD 6.1);
- a zsír–fehérje arány alapértéke (2 : 1) és a tányéronkénti maximum (8);
- a bevezető mintatányér-jelöltjei (`tour.candidates`, 7.6): sorrendben, mindegyik három
  alapanyag-id és a rögzítendő fehérjeforrás id-ja; az első `tojas`, `brokkoli`, `olaj`. Az
  ellenőrző szkript (5.5) megnézi, hogy minden id létezik és nincs kivezetve, hogy egy jelölt
  három id-ja különböző, hogy a rögzítendő id a három egyike, és hogy annak az alapanyagnak van
  fehérjéje. Ez a két fájlt együtt nézi, ezért új ellenőrzés kell a `validateConfig` mellé.

A PRD 6.1 szerint a küszöbök „alkalmazásfrissítés nélkül" cserélhetők. Statikus oldalon
ez **egy JSON-módosítás és egy automatikus deploy** (11.): a felhasználónak nem kell
semmit telepítenie, a következő megnyitáskor már az új érték él. Kódot nem kell hozzá
írni.

### 5.5 Ellenőrző szkript

`pnpm validate-data`, a CI is futtatja, és hibánál megállítja a buildet:

- minden kötelező mező megvan, a számok 0 és 100 között vannak;
- `carbohydrate + protein + fat ≤ 100` (ugyanaz a szabály, mint a saját alapanyagnál, PRD 7.);
- az `id`-k egyediek, `kebab-case`-ek, és **egy korábbi változatban szereplő id nem tűnt
  el** (a szkript a `main` ág fájljával veti össze);
- a kategória létezik; kategóriánként pontosan egy nem kivezetett `sample`;
- a név a márkával együtt egyedi (kis- és nagybetűtől függetlenül; E15);
- vonalkód (E15): csak számjegy, 8 vagy 13 jegy, jó ellenőrző szám, nem 02 / 20–29 kezdetű 13
  jegyű (kimért áru), és egy kód csak egy sorban szerepel, a kivezetetteket is beleértve;
- `label` forrásnál a `carbohydrate` = címke szénhidrátja + rostja (0,05 g tűréssel);
- figyelmeztetés (nem hiba): kcal-eltérés 15% és 12 kcal fölött (`label` sornál a rost 2 kcal/g-mal, ahogy
  az EU-s címke számol); 100 alatti vagy 200 feletti tételszám.

## 6. A megoldó

### 6.1 Port

A prototípus `solver.js`-e (kétfázisú szimplex, Bland-szabály; sávon belüli LP, a kcal
mint puha feltétel, a ⚠ ág a 0 g-os halmazokkal, ±1 / ±2 g-os kerekítés, egyenkénti és
teljes feloldás) a végfelhasználó által elfogadott működés. Viselkedést **nem
változtatunk**, csak szerkezetet:

| Modul | Tartalom |
|---|---|
| `simplex.ts` | általános kétfázisú szimplex (`minimize c·x`, `≤ / ≥ / =` sorok) |
| `evaluate.ts` | makrók, kilógás, arány, kcal egy adott grammkiosztásra |
| `stages.ts` | sávon belüli LP (kcal-lal és nélküle), ⚠ ág a 0 g-os halmazokkal |
| `rounding.ts` | egész grammra kerekítés, ±1 majd ±2 g-os keresés |
| `solvePlate.ts` | a teljes futás: kevés alapanyag, minden rögzítve, feloldás-előzetesek |
| `compare.ts` | a 6.3-as ⚠-sorrend kulcsa (arány → kilógás → 0 g-os sorok → sávon belül: kcal → referencia → sorrend) |
| `mealTarget.ts` | étkezési cél: napi sáv ÷ étkezésszám, pontos értékkel (PRD 6.1) |

A tippek (PRD 6.4: melyik kategóriát ajánlja, melyik sort cserélné) a prototípusban az
`app.html`-ben vannak; az alfában a `src/domain/hints.ts`-be kerülnek, mert ezek is
szabályok, nem megjelenítés.

A bemenet tiszta adat (`items`: id, makrók 100 g-ra, referencia, rögzítés; `keret`), a
kimenet is (grammok, kiértékelés, státusz, feloldás-javaslat). Nincs globális állapot.

### 6.2 Számábrázolás

`number` (64 bites lebegőpontos), a prototípus tűréseivel (`1e-9`). A kijelzés és a
✓/⚠ mindig a **kerekített egész grammokon** számol (PRD 6.3), így a lebegőpontos zaj nem
látszik. Egy tizedesre formázás `Intl.NumberFormat('hu-HU')`-val („6,6 g").

### 6.3 Teljesítmény

Legfeljebb 8 alapanyag, így a ⚠ ág legfeljebb 2⁸ = 256 kis LP-t futtat, a feloldás-előzetes
rögzítésenként még egy kört, a kategória-tipp hat próbafutást. Cél: **egy teljes
újraszámolás 50 ms alatt** egy középkategóriás telefonon. A CI egy benchmark-teszttel méri a
legrosszabb esetet (8 alapanyag, több rögzítés, ⚠). Ha a cél nem teljesül, a megoldó egy
**Web Workerbe** kerül (a tiszta bemenet–kimenet miatt ez egy burkoló, nem átírás).

### 6.4 Tesztek

1. **A PRD példái** mint rögzített tesztek: a 6.4-es ✓ példa (137 / 100 / 31 g) és a ⚠
   példa (240 g rögzített tojás → 48 g brokkoli / 39 g olaj, fehérje 6,6 g-mal fölötte), a
   Folyamatok minden számszerű példája, és a 7. peremesetek közül minden, ami számot ad.
2. **Modulonkénti egységtesztek:** a 6.1 minden modulja (`simplex`, `evaluate`, `compare`,
   `stages`, `rounding`, `solvePlate`, `mealTarget`) saját tesztfájlt kap, amely a modult
   közvetlenül hívja, kis, kézzel ellenőrizhető bemenetekkel: szélső esetek (nem megoldható,
   nem korlátos, `1e-9` alatti zaj), Bland-szabály holtversenynél, a döntetlen-szabályok
   (sorrend, egyforma feloldások). A tesztek elég erősek: a `pnpm mutate:solver` rögzített
   listájának minden szándékos egysoros hibáját legalább egy egységteszt elkapja, és az
   eredmény a PR-ba kerül. Részletek: backlog T2.2.1–T2.2.8.
3. **Orákulum-teszt:** a prototípus `solver.js`-e bekerül a tesztek közé, és több ezer
   véletlen tányéron (3–8 alapanyag, véletlen keret, rögzítések) a TS-port eredményének
   grammra pontosan egyeznie kell vele. Ez bizonyítja, hogy a port nem változtatott a
   végfelhasználó által elfogadott viselkedésen.
4. **Tulajdonságok** (fast-check): ✓ esetén minden makró és az arány a sávon belül van a
   kiírt grammokon; sávon belül minden szabad sor ≥ 1 g; nincs negatív gramm; a rögzített
   gramm nem változik; ugyanarra a bemenetre ugyanaz a kimenet (determinizmus, PRD 6.5).
   Hogy a sorok sorrendjének felcserélése csak a döntetlen-szabály szerint hat, azt
   kézzel választott egységtesztek ellenőrzik (2., backlog T2.2.3 és T2.2.6), nem
   tulajdonság-teszt, mert véletlen tányéron a döntetlen ritka és nehezen jósolható.
5. **Tartomány:** referencia-forrás sorrendje, „legutóbb használt" frissítése (csak mentés;
   0 g nem írja felül, az új tányér sem), Keret-ellenőrzés, saját alapanyag törlése
   tányérokból, mentett tányér eltérés-vizsgálata.
6. **Végponttól végpontig** (Playwright, mobil nézet): első indítás → Keret → a bevezető
   túra (egy teszt végigmegy rajta, a többi `Kihagyom`-mal lép át, backlog T14.4.9) → 3
   alapanyag → ✓ → mentés → `+ Új tányér` → újranyitás; ⚠ rögzítéssel és feloldással;
   offline újranyitás.

## 7. Tárolás az eszközön

### 7.1 Választás: `localStorage`

Az adat kicsi: egy keret, néhány tucat saját alapanyag, néhány tucat tányér, legfeljebb
pár száz „legutóbb használt" érték, összesen jóval 100 KB alatt (a böngésző kb. 5 MB-ot
enged). A `localStorage` szinkron, egyszerű, és a prototípus is ezt használja.

Az IndexedDB (Dexie) a 2026-10-26-i tervben a szinkron-sor és a nagyobb adatmennyiség
miatt kellett. Szinkron nélkül ez az indok megszűnt. A tárolás egy saját interfész
(`src/storage/store.ts`) mögött van, így ha a fiók és a szinkron visszatér, csere, nem
átírás.

### 7.2 Séma

Egyetlen kulcs, `ketara`:

```ts
type StoredState = {
  schemaVersion: 1;
  keret: Keret | null;              // sávok, étkezésszám, arány, kcal-sáv
  customIngredients: CustomIngredient[]; // id: "u-" + crypto.randomUUID()
  plates: Plate[];                  // id, név, sorok: { ingredientId, grams }, usedAt
  lastUsed: Record<string, { grams: number; at: number }>; // ingredientId → gramm + mikor
  currentPlate: CurrentPlate | null;// sorok rögzítéssel, honnan indult, régi Kész-állapot
  ui: { iosInstallHintDismissed: boolean };
};
```

**v2 (backlog E14, 7.6):** `schemaVersion: 2`; a `ui` kiegészül a `tourDone: boolean` és a
`tipsSeen: TipId[]` mezővel. A v1 → v2 migráció mindenkinél `tourDone: false`, `tipsSeen: []`
értéket ad, kivéve, hogy akinek van mentett tányérja vagy „legutóbb használt" értéke (tehát
használta már az appot), annál a `tipsSeen` az 1., 2. és 3. tippet már tartalmazza; a 4–6.
megmarad. Az üres kezdőállapot (új felhasználó) `tourDone: false`, `tipsSeen: []`. A
sérült-adat szabály (fent) rájuk is áll: a nem logikai `tourDone` `true` lesz
(inkább maradjon el a túra, mint hogy újra és újra induljon); a **hiányzó** `tourDone` viszont,
mint minden hiányzó mező, az üres állapot értékét kapja (`false`), hogy egy nem olvasható
rekord helyén is új felhasználó, túrával induljon (ketara-app PR #19), a `tipsSeen`-ből kiesik minden
ismeretlen vagy nem szöveges elem, és az ismétlődések is.

**v3 (backlog E15):** `schemaVersion: 3`; a `CustomIngredient` opcionális `barcode: string`
(8 vagy 13 számjegy) és `brand: string` mezőt kap. A v2 → v3 migráció nem ír át adatot. A verzió azért nő, mert egy nyitva
maradt régi app különben csendben eldobná a vonalkódokat és a márkákat a következő írásnál. Hibás `barcode`
betöltéskor kiesik, az alapanyag marad.

- **Időbélyegek:** a „legutóbb használt" értékek és a tányérok azt is tárolják, mikor
  használták őket utoljára (`at`, `usedAt`, epoch ms). A választó „Legutóbb használt"
  chipjei és a Tányérjaim lista ez alapján rendeződik (UX 5., 7.).
- **Az aktuális tányér** a sorokat és a rögzítéseket tárolja, a számolt grammokat nem: a
  megoldó determinisztikus, újraszámolja őket. A `done` a megszűnt Kész utáni állapot (PRD
  6.6): a séma nem változik, az app már nem ír `true`-t, de a régi adatban talált `done:
  true` betöltéskor még egyszer üres tányért ad (backlog S13.5).
- **Sérült adat:** csak a hibás rész esik ki (egy sor, egy tányér, egy bejegyzés); a keret
  egészben marad vagy egészben kiesik. A sérült szöveg felülírás előtt a `ketara-damaged`
  kulcsra másolódik.

- **Migrációk:** minden sémaváltozás új `schemaVersion` és egy migrációs függvény. Betöltéskor
  a régi adat sorban végigmegy rajtuk. Visszafelé nem migrálunk. **Újabb verziójú adatot
  (pl. frissítés után még nyitva maradt régi app) soha nem írunk felül:** a régi app
  megmutatja, amit el tud olvasni, de csak a memóriában fut. Ugyanígy, ha egy migráció hibát dob.
- **Írás:** minden állapotváltozás után, egyben. A visszavonható törlés (PRD 6.6) a memóriában
  vár ~5 mp-ig, és csak utána íródik ki.
- **Saját alapanyag id-ja** `u-`-val kezdődik, így soha nem ütközik gondozott id-val.
- **Hivatkozás eltűnt alapanyagra** (pl. kivezetett vagy hibásan törölt): a sor kimarad, a
  tányér a PRD 6.5 szerinti hiányos állapotban nyílik.

### 7.3 Két nyitott lap

Ha a felhasználó két fülön nyitja meg az appot, a `storage` esemény jelzi a másik fülnek a
változást, és az újratölti az állapotot. Az utolsó írás nyer; egy embernél ez elég.

### 7.4 Ha a tárolás nem elérhető

Privát böngészés vagy letiltott tárolás esetén az írás hibát dob. Az app ilyenkor működik
tovább a memóriában, és egy sávban kiírja: „Ebben a böngészőben nem tudok adatot menteni.
Bezáráskor minden elveszik." (Új szöveg, a Folyamatok 7.-be kerül.)

### 7.5 Tartós tárolás

Első indításkor az app kéri: `navigator.storage.persist()`. Androidon és asztalon ez
megvédi az adatot attól, hogy a böngésző helyhiány miatt törölje. iOS-en nem elég (8.3).

### 7.6 A bevezető állapota (PRD 6.8)

- **A mintatányér csak a memóriában él.** Az app-állapot (`src/state/`) egy új, **nem tárolt**
  `tour` mezőt kap a `currentPlate` mellett: `{ step, plate: CurrentPlate, candidate, pinGrams,
  short } | null`. A tárolóba csak a `persistedData(state)` kerül (`reducer.ts`), amely a
  `state.data`-t vagy a visszavonás pillanatképét adja, így a `tour` mezőt nem látja.
  - **Egy burkoló a reducer előtt** (`tourReducer`): amíg a `tour` nem `null`, a
    műveleteket három csoportba sorolja (új művelet felvételekor a csoportját is meg kell adni;
    egy kimerítő `switch` a típusellenőrzővel kikényszeríti).
  - **A mintatányéron futók:** `addRows`, `removeRow`, `pin` (a gramm beírása is ez), `unpin`,
    `unpinAll`, `swap`. Ezek úgy futnak le a meglévő `appReducer`-en, hogy a bemenetben a
    `data.currentPlate` helyén a `tour.plate` áll. Az eredmény `currentPlate`-je lesz az új
    `tour.plate`, a `refs` visszakerül rá (a `withRows` eldobná), az `addRows` után a sorai a
    jelölt (`config.json`) sorrendjébe rendeződnek, hogy a képernyő ugyanazt a sorrendet
    számolja, amelyet a választás ellenőrzött (a pipálás sorrendje nem számít), a kimenő `data`
    pedig a bemenő marad: a felhasználó `currentPlate`-je, a „legutóbb használt" értékek és a
    tányérok nem változnak, tárolói írás nincs. A belső eredmény `notice`-a (és benne a
    visszavonás pillanatképe, amely a mintatányért tartalmazná) eldobódik; a burkoló a bemenő
    `notice`-t és `noticeSeq`-et adja vissza, így a felhasználó nyitott visszavonása sem
    záródik le csendben, és a mintatányér halasztott írással sem kerülhet a tárolóba. A burkoló
    a `tour` mezőt minden nem záró ágon visszateszi.
  - **Átengedettek** (a valódi adaton futnak):
    - `commitNotice` és `dismissIosHint`: a szokásos `appReducer`-en, a `tour` megmarad.
    - `external` (a másik fül adata): a szokásos `appReducer`-en; ha az új Keret **értékben**
      (minden mezője összevetve) eltér a művelet előtti `state.data.keret`-től, utána a `tour`
      `null` lesz (lent), különben megmarad. (A túra alatt a Keret csak így változhat, mert a
      `saveKeret` a túrát zárja; ezért a túra indulásakori Keretet nem kell külön tárolni.)
    - `saveKeret`: a szokásos `appReducer`-en, utána a `tour` `null` lesz.
    - A túra saját műveleteit (`tourStart` a `tourDone: true` írással, `tourStep`, `tourEnd`)
      maga a burkoló kezeli, nem az `appReducer`; a `tourEnd` a `tour`-t `null`-ra állítja.
  - **Tiltottak** (a túra alatt a felület nem kínálja őket; ha mégis érkeznek, a burkoló
    változatlanul adja vissza az állapotot): `newPlate`, `openPlate`, `savePlate`,
    `updatePlate`, `renamePlate`, `deletePlate`, `addCustomIngredient`,
    `updateCustomIngredient`, `deleteCustomIngredient`, `undo`.
  - Így a felhasználó `currentPlate`-je a tárolóban és az állapotban is érintetlen marad, csak a
    túra alatt nem látszik; a túra után ugyanúgy ott van.
- **Számolás:** a Tányér a nézetét ugyanúgy a `computePlateView`-val, a workerben kapja, csak a
  bemenetben a `currentPlate` helyén a `tour.plate` áll, amíg a túra fut. Egyszerre egy tányér
  látszik, ezért a worker „csak a legutolsó kérés" sora (`plateComputer.ts`) itt elég. A túra
  kezdete és vége **tányérváltás**: a `continues` ilyenkor `false` (a bemenet egy `tour`
  jelzőt is hordoz), így a régi válasz nem marad a képernyőn, és a felhasználó soraira nem
  kerülnek egy pillanatra a minta grammjai (és fordítva).
- **Referenciák rögzítése:** a túra induláskor **minden jelölt** alapanyagához kiszámolja a
  referenciákat (`refFor`, a „legutóbb használt" értékekkel), mert a jelölt ekkor még nincs
  kiválasztva; ezekkel fut a választás, és a választott jelölt soraié kerül a
  `tour.plate.refs`-be. A `candidate` és a `pinGrams` a worker válaszáig `null`.
  A burkoló (fent) minden művelet után visszateszi őket, mert a reducer minden tányér-változásnál
  `refs` nélkül építi újra a tányért. Így egy másik fülről érkező „legutóbb használt"-változás
  nem mozdítja el a grammokat a túra közben.
- **Indulás:** `keret !== null && !ui.tourDone && !notice?.undo`, és nincs nyitott lap
  (`openLayerCount() === 0`) → a Tányéron indul, és **az indulással egy írásban** `tourDone:
  true` kerül a tárolóba. A Keret első mentése után ez magától teljesül; a v1 → v2 migráció
  miatt a meglévő felhasználóknál is egyszer. Ha az app másik útvonalon nyílik (pl.
  `#/tanyerjaim`, `#/keret`), a túra akkor indul, amikor a felhasználó először a Tányérra ér.
  **Nyitott visszavonás-sáv alatt nem indul** (pl. a Tányérjaimban törölt tányér után, az ~5
  mp-es ablakban): a halasztott írás miatt a `tourDone: true` ilyenkor nem kerülne ki, a
  visszavonás visszahozná a `false`-t, és a sáv a fátyol alá kerülne. A túra akkor indul,
  amikor a sáv lezárult (`commitNotice` vagy `undo`), és a felhasználó még a Tányéron van.
  **Nyitott lap fölött sem indul:** ha a sáv lezárulásakor lap van nyitva (a választó, egy sor
  csere- vagy törlés-lapja, a mentés lapja), a túra a lap bezárása után indul, ha a felhasználó
  még a Tányéron van. Hogy a lap bezárása ezt kiváltsa, a `history.ts` egy
  **réteg-feliratkozást** kap (`subscribeLayers`, a `subscribeRoute` mintájára), amelyet a túra
  indító feltétele `useSyncExternalStore`-ral olvas; az `openLayerCount()` önmagában nem jelez
  változást. Különben a túra rétege a lapé fölé kerülne (a vissza a túrát zárná, nem a lapot),
  a `+ Alapanyag` a lap alatt `inert` lenne, és a választó pipái a mintatányérra mennének. Ha
  az induló `tourDone: true` írása nem sikerül (betelt tárhely), a túra a következő
  megnyitáskor újra indulhat; ez vállalt, a `Kihagyom` mindig működik, és a mentés-hiba sáv a
  túra után látszik. A `Bevezető újra` csak memóriában indítja újra (a `tourDone` már `true`);
  nyitott visszavonás-sáv alatt a gomb halvány és nem koppintható (UX 8.1), így nincs függőben
  lévő újraindítás.
- **Vége** (`Kezdjük`, `Kihagyom`, vissza-gomb): a `tour` `null` lesz, a Tányér a felhasználó
  saját tányérját mutatja. Tárolói írás nincs. `Kezdjük` és `Kihagyom` esetén a túra a saját
  history-rétegét is leveszi (az `openLayer` visszaadott záró függvényével), hogy a következő
  vissza ne egy halott rétegen akadjon el. **Ha a túra nyitott lapnál ér véget** (1. lépés a
  választóban: `Kihagyom`, vagy a Keret másik fülről változik), előbb a lap zárul a saját záró
  függvényével (a pipák a mintatányérral együtt elvesznek, a lap helyi állapota is), és csak
  utána veszi le a túra a saját rétegét. A lap rétege a túráé fölött van; fordított sorrendben
  a `history.ts` a túra rétegével együtt a lapét is levágná a `onPop` hívása nélkül, és a lap
  history-bejegyzés nélkül nyitva ragadna, a pipái pedig már a felhasználó tányérjára hatnának.
- **Hol indítható újra (S13.7):** a `TourStep` új utolsó értéke `replay` (az `end` után; a
  rövid túrán `add`, `result`, `end`, `replay`). A `Kihagyom` és a rendszer-visszalépés után a
  „hol indítható újra" buborék a Tányér képernyő helyi állapota (nem a reducer `tour`-ja, nincs
  tárolói írás): a `tour` már `null`, a felhasználó tányérja látszik, a buborék a túra
  rétegével (`TourLayer`) az „Étkezési cél" sávra mutat, és saját history-réteget tesz le,
  amelyet az `Értem` vagy a vissza vesz le (a túra rétegének leszedése után nyílik, nem
  ugyanabban a `popstate`-ben, különben az a pop ezt is levágná). A `replay` lépésen a vissza
  olyan, mint a `Kezdjük`: nincs utána buborék. A túra más okból (`external` új Kerettel) ért
  vége után sincs buborék.
- **Bezárás a túra közben:** mivel a `tourDone` már `true`, újranyitáskor nem indul túra, és a
  felhasználó tányérja ott van, ahol hagyta. Ez a kihagyással egyenértékű.
- **Két fül (7.3):** a másik fül a `storage` eseményből vagy betöltéskor `tourDone: true`-t
  lát, ezért nem indít második túrát, és a felhasználó tányérját mutatja. A túra fülén a másik
  fül tányér-változásai a túra után látszanak (a `currentPlate` újratöltése a szokásos módon).
  Ha a frissítéskor két fül már nyitva van, vagy a böngésző egyszerre állít vissza kettőt,
  mindkettő a v1-es adatból migrál, és mindkettőn elindulhat a túra; ez vállalt (csak
  memóriában fut, semmit nem ír a `tourDone: true`-n túl).
- **A Keret a túra közben megváltozik** (másik fülről, `storage` esemény): a túra véget ér,
  mint a `Kihagyom`, mert a mintatányér, a jelölt és a beírandó gramm a régi Kerethez készült.
- **Mintatányér-választás:** `src/state/tour.ts` (`chooseTourPlate`; a kódban a `state`
  rétegben, mert a `computePlateView` kell hozzá; a tiszta segédek, `tourPinGrams` és
  `tourWarnFits`, a `src/domain/tour.ts`-ben vannak, ketara-app PR #19), tiszta, szinkron
  függvény a Keretből, a
  `config.json` jelöltjeiből és a rögzített referenciákból (fent). Minden próbát a
  **`computePlateView`**-val számol, ugyanazzal, amit a képernyő mutat, így a feltételek a
  megjelenő szövegre vonatkoznak. A túra indulásakor egyszer fut, a workerben, egy **külön
  üzenettípuson és külön várakozó helyen** (nem a tányér „csak a legutolsó" során), így egy
  közben érkező tányér-kérés nem dobja el. Csak gondozott alapanyag lehet jelölt, saját nem.
  Amíg a válasz nem jön meg (jellemzően a választó megnyitása előtt), az 1. lépés buboréka
  rendesen látszik, és a `+ Alapanyag` koppintható; a választó „Bevezető" sora csak a válasz
  után jelenik meg, addig a lap a szokásos választót mutatja halványan. Ha nincs worker (pl.
  komponens-tesztben), vagy a worker hibát ad, a választás a fő szálon fut, ugyanúgy, ahogy a
  tányér is a fő szálra esik vissza (`plateComputer.ts`); a túra nem vész el.
  - A rögzítendő gramm a legkisebb 10-zel osztható érték, amellyel a fehérjeforrás egyedül
    legalább 3 g-mal a fehérjesáv teteje fölé visz. Ha ez nagyobb a beírható maximumnál
    (`MAX_TYPED_GRAMS`, 5000 g), a jelölt kiesik, mert a 3. lépésben nem lehetne beírni.
  - A jelölt akkor jó, ha (a) rögzítés nélkül ✓, és (b) a fehérjeforrás e grammal rögzítve
    olyan ⚠-t ad, amelynek ⚠-sorai között nincs arány-, 0 g- és kerekítés-sor, az első sor
    (`warningLines()[0]`) a fehérje „fölött" sora, és a `pinCause` a rögzített alapanyagot
    egymagában nevezi meg okként. **A kcal-sor nem zár ki jelöltet:** a kcal-sáv puha
    (PRD 6.1), a sora a ⚠-sorrend végén áll, és a 4. lépés buboréka a címsort és az okot
    magyarázza. (A feloldás előzetese ilyenkor maga az (a) tányér, ezért külön feltétel nem
    kell.)
  - Szűk zsírsávnál a megoldó az arány miatt olajat ad, és a zsír lóghat ki jobban, mint a
    fehérje; ekkor a (b) nem teljesül. Nagyobb gramm ezen nem segít (a szükséges zsír a
    fehérje {min}-szeresével nő, a Keret arány-mezője szerint), ezért ilyenkor a következő
    jelölt jön, végül a rövid túra.
  - **Rövid túra:** mindig az **első** jelölt három alapanyagával, rögzítés nélkül fut,
    ugyanazokkal a referenciákkal; a 2. lépés azt magyarázza, ami a képernyőn van (✓ vagy ⚠).
    Így a választás minden Kerethez és „legutóbb használt" értékhez determinisztikus.
- **Tippek:** `src/domain/tips.ts` dönti el a Tányér, a választó és a ⚠ állapotából, melyik
  tipp esedékes (egyszerre egy, a PRD 6.8 sorrendjében, futó túra alatt egyik sem); a
  `tipsSeen` tárolja a látottakat.
- **UI-réteg** (UX 8.3):
  - A túra rétege a `<body>` közvetlen gyereke `data-modal-keep` jelöléssel, így a nyitott lap
    (`modal.ts`) nem teszi inertté; z-sorrendben a lap fölött van.
  - A **tipp-buborék** annak a rétegnek a része, amelyben a célelem van: lapon belüli célnál
    (a 4. tipp a választóban) a lap DOM-jában jelenik meg, így a `modal.ts` nem teszi inertté,
    és az `Értem` koppintható; a Tányér célelemeinél a Tányér tartalmában.
  - A kiemelés a célelem ős-láncán a **testvéreket** teszi `inert`-té, nem egész részfákat
    (egy `inert` ős a célelemet is megölné); a választóban így a „Bevezető" sor élő marad, a
    kereső és a kategóriák nem.
  - Az `inert` gazdája: a túra a saját `inert`-jeit külön tartja nyilván, nem a `modal.ts`
    mentett állapotára hagyatkozik (az a lap zárásakor a nyitáskori értékeket állítja vissza),
    és minden lépésváltáskor, valamint minden lap nyitása és zárása után újraszámolja őket.
  - A túra induláskor egy history-réteget tesz le (`openLayer`), **a Tányérra lépés után**,
    mert a `navigate()` minden nyitott réteget levesz (pl. a `Bevezető újra` a Keretről). Ha a
    rendszer-visszalépés ezt veszi le, a túra véget ér, mint a `Kihagyom`. A túra alatt nyitott
    lap a saját rétegét a túráé fölé teszi, így a vissza előbb a lapot zárja.

## 8. Offline és telepíthetőség (PWA)

### 8.1 Service worker

`vite-plugin-pwa` (Workbox): a build **minden fájlját** (HTML, JS, CSS, ikonok, a megoldó workerje,
alapanyaglista) előre gyorsítótárba teszi. Az első betöltés után az app hálózat nélkül
indul és működik (PRD 6.6). Futás közben nincs hálózati kérés.

### 8.2 Frissítés

Új verziónál a service worker a háttérben letölti az új fájlokat, és **a következő
megnyitáskor** vált. Főzés közben nem frissít, nem kérdez rá, és nem tölti újra a
képernyőt. A tárolt adat a 7.2-es migrációkon megy át.

### 8.3 Telepítés és az iOS-tipp

`manifest.webmanifest`: név „Ketara", `lang: hu`, `display: standalone`, álló tájolás,
ikonok (192, 512, maskable). Így a kezdőképernyőről appként nyílik (UX 2.).

**Miért kell iOS-tipp:** az iOS Safari egy weboldal tárolt adatait **7 nap használat
nélkül törli**, ha az oldal nincs a kezdőképernyőre téve. A kezdőképernyőről nyitott
appnál ez nem történik meg. Export nincs (PRD 6.6), ezért egy egyhetes szünet után a
Keret, a tányérok és a saját alapanyagok elveszhetnének.

**Működés** (`shouldShowInstallTip` a `src/ui/device.ts`-ben). A sáv akkor jelenik meg, ha
mind a három igaz:
- **iOS:** a user agentben iPhone, iPad vagy iPod van, vagy `MacIntel` érintőképernyővel
  (iPad asztali módban).
- **Böngésző, amely a kezdőképernyőre tud tenni:** a user agentben `Safari/` van, és nincs
  benne alkalmazásba épített böngésző jele (Facebook, Instagram, LinkedIn, Line, WeChat,
  Snapchat, TikTok, X, Pinterest, Google app). iOS 16.4 óta a Chrome, az Edge, a Firefox és
  a többi böngésző is a kezdőképernyőre tud tenni ugyanazzal a Megosztás menüvel.
- **Nem telepített:** sem `navigator.standalone`, sem `display-mode: standalone`.

Hol: a Tányér tetején, és az **első indítás Keretén** a mezők fölött (közös
`InstallTip` komponens). Az első Keret azért kell, mert a kezdőképernyőről nyitott app
iOS-en saját, üres tárolóval indul. Bezárás után egyik helyen sem jön vissza
(`ui.iosInstallHintDismissed`). Androidon és asztalon nem jelenik meg. Szöveg
(Folyamatok 7.):

> Tedd a kezdőképernyőre, különben az iPhone egy hét szünet után törölheti az adataidat.
> Megosztás → Főképernyőhöz adás.
> [ Értem ]

### 8.4 Vonalkód-olvasó (E15)

- **Dekóder:** `zxing-wasm` (MIT), csak az olvasó rész, a buildbe csomagolva. A böngészők saját
  `BarcodeDetector`-a nem elég: iOS-en alapból ki van kapcsolva. Minden eszközön ugyanaz a dekóder
  fut, így a viselkedés is ugyanaz.
- **Méret:** a 3.1.9-es verzió olvasója 959 kB (gzip 416 kB). Csak a kamera első nyitásakor
  töltődik a memóriába, de a service worker előre gyorsítótárazza (a `globPatterns` kiegészül a
  `wasm`-mal), hogy hálózat nélkül is menjen.
- **Saját címről:** a csomag alapból egy CDN-ről töltené a `.wasm`-ot; a `locateFile` felülírásával
  a build saját fájlját kapja, különben a CSP tiltja.
- **CSP:** a `script-src` a `'wasm-unsafe-eval'`-lal bővül. Ez csak a WebAssembly fordítását
  engedi, a JavaScript `eval`-t nem.
- **Kamera:** `getUserMedia`, hátsó kamera, csak koppintásra; bezáráskor és háttérbe kerüléskor
  minden sáv leáll. Kép nem tárolódik és nem megy sehova.
- **Tiszta logika** a `src/domain/barcode.ts`-ben (normalizálás, ellenőrző szám, kimért áru), a
  keresés a `src/state/picker.ts`-ben; ugyanazt használja a beolvasás, a beírás, az űrlap és a
  `validate-data`.
- **Kockázat:** a kezdőképernyőre tett iOS-appban a kamera korábban többször hibázott (WebKit 185448,
  215884: útvonalváltás után újra engedélyt kért). Ezért az első lépés egy próba valódi telefonon.

## 9. Útvonalak és navigáció

A GitHub Pages nem tud minden útvonalat az `index.html`-re irányítani, ezért egy
`/ketara-app/tanyerjaim` közvetlen megnyitása 404 lenne. Megoldás: **hash-alapú
útvonalak**, a szerveren mindig csak az `index.html` van.

| Útvonal | Képernyő (UX 3.) |
|---|---|
| `#/` | Tányér (gyökér) |
| `#/tanyerjaim` | Tányérjaim |
| `#/keret` | Keret |
| `#/sajat` , `#/sajat/:id` | Saját alapanyag (új, szerkesztés) |

Az **alsó lapok** (választó, sor-műveletek, csere, mentés) nem útvonalak, de megnyitáskor
egy history-bejegyzést tesznek le, így az Android vissza-gombja a lapot zárja be, nem az
appot (UX 2.: rendszer-visszalépés). Router: **saját, kis megoldás** (`src/ui/navigation/`,
ketara-app PR #7), mert a lapok history-kezelése (egymásra nyíló lapok, lapról képernyőre
lépés, újratöltés lappal) úgyis saját kód lett volna a `react-router` mellett.

A Vite `base` beállítása `/ketara-app/` (a Pages alútvonala). Saját domainnél `/` (12.).

## 10. Felület

- **Szövegek:** minden felületi szöveg egy helyen, `src/texts/hu.ts`, a Folyamatok 7.
  táblázatával egyező kulcsokkal. Nincs i18n-könyvtár (csak magyar, PRD 5.), de így egy
  későbbi fordítás egy fájl.
- **Magyar formázás:** tizedesvessző, `Intl.NumberFormat('hu-HU')`; a „(nyersen)"
  szabályai (PRD 7.) egy közös formázó függvényben.
- **Keresés a választóban:** ékezet- és kisbetű-független („tur" → „Túró"),
  `localeCompare(…, 'hu')` szerinti rendezés.
- **Számbevitel:** `inputmode="decimal"`, vessző és pont is elfogadott.
- **Akadálymentesség:** valódi gombok és címkék, a ✓/⚠ nem csak színnel jelezve, 44 px-es
  érintési célok.
- **Biztonság:** nincs külső szkript, betűtípus vagy hívás; `Content-Security-Policy`
  meta-tag `default-src 'self'`-fel (a vonalkód-olvasó kiegészítése: 8.4).
- A vizuális irány, a tokenek és a komponensek a UX 9. és a prototípus szerint.

## 11. Build, CI és deploy

**Minden PR-on** (`ci.yml`): `pnpm install` → `tsc --noEmit` → ESLint → `validate-data` →
Vitest (benne az orákulum- és a benchmark-teszt) → `vite build` → Playwright a buildelt
appon. Ha bármelyik elbukik, a PR nem merge-elhető (branch-védelem a `main`-en).

**Merge után a `main`-re** (`deploy.yml`): ugyanaz a build, majd
`actions/upload-pages-artifact` + `actions/deploy-pages`. Azure-hasonlattal: mint egy
Static Web Apps deploy workflow, csak a GitHub saját Pages-környezetébe.

**Előnézet PR-onként:** a Pages ezt nem tudja (egy repó, egy oldal). Az alfában a PR-t a
CI tesztjei és egy helyi `pnpm preview` ellenőrzi. Ha később kell, a hosztváltással (12.)
jön.

**Verziók:** az app verziója a `package.json`-ban (`0.x` az alfában), a build beleírja a
commit rövid hash-ét. A Keret alján: „Ketara 0.3.0 (a1b2c3d) · Alapanyaglista: 3.
változat". Hibabejelentésnél ebből látszik, mi fut.

**Előfeltételek a felhasználótól:** GitHub Pro előfizetés; a repó beállításaiban
*Pages → Source: GitHub Actions*. A Pages oldal **nyilvános URL-en** érhető el akkor is,
ha a repó privát (privát Pages-oldal csak Enterprise csomagban van); a forráskód privát
marad, a böngészőbe kerülő, minifikált JS viszont bármely hosztnál olvasható.

## 12. Domain és kilépési út

**Az adat a domainhez kötött.** A `localStorage` az oldal címéhez (origin) tartozik. Ha
az app egyszer `izayata.github.io/ketara-app` címen fut, és később átköltözik
`ketara.hu`-ra, a felhasználók adatai a régi címen maradnak, az új cím üresen indul. Export
nincs, tehát nincs átvitel.

Ezért **javaslat:** a saját domain még a külső tesztelők előtt legyen beállítva a Pages-en
(a Pages ingyen kezel saját domaint és HTTPS-t). Onnantól a hoszt cseréje (pl. Azure Static
Web Apps vagy Cloudflare Pages) csak DNS-átállítás, a cím és vele az adat marad.

**Ha a termék pénzt hoz:** a GitHub Pages feltételei nem engedik, hogy főként kereskedelmi
célú oldal fusson rajta. Fizetős működés előtt a hosztot cserélni kell. Mivel a build
statikus fájlok halmaza, ez a `deploy.yml` cseréje és egy DNS-módosítás; az app kódja nem
változik. A fizetés maga (és ami hozzá kell: fiók, szerver) új PRD-döntés.

## 13. A termékdokumentumok változásai ebben a körben

- **PRD 6.6:** új szabály az iOS-tippről és a tartós tárolás kéréséről; döntésnapló-sor.
- **Folyamatok 7.:** az iOS-tipp és a „nem tudok menteni" szövege.
- **UX 2.:** az iOS-tipp helye és viselkedése.
- **`ketara-app` README:** még a félretett Cloudflare-tervet írja le; az első kód-PR
  ezzel a tervvel cseréli le.

## 14. Munkasorrend

| # | Lépés | Kész, ha |
|---|---|---|
| 0 | Repó-alap: Vite + React + TS, lint, Vitest, CI, deploy egy üres oldallal | a Pages URL-en megnyílik egy „Ketara" oldal |
| 1 | Megoldó-port + PRD-példák + orákulum + benchmark | minden teszt zöld, az orákulum egyezik |
| 2 | JSON-formátum, `config.json`, ellenőrző szkript, a prototípus 40 tétele átírva kiindulásnak | a CI ellenőrzi a fájlt; **a felhasználó** elkezdheti a végleges listát |
| 3 | Tárolás: séma, migrációk, store, több fül | tárolási tesztek zöldek |
| 4 | Keret képernyő + első indítás + Keret-ellenőrzés | Keret mentése és újranyitása működik |
| 5 | Tányér: választó, sorok, élő számolás, rögzítés, csere, ✓ | a 6.4 ✓ példa a képernyőn |
| 6 | ⚠ panel: sorrend, feloldás-előzetes, tippek, zsákutca | a 6.4 ⚠ példa a képernyőn |
| 7 | Kész, mentés, Tányérjaim, frissítés, saját alapanyag | a 2. folyamat (ismétlődő étkezés) végigmegy |
| 8 | PWA, offline, iOS-tipp, saját betűtípus, CSP | repülőgép-módban is indul |
| 9 | Alfa-teszt a felhasználóval, majd néhány tesztelővel (PRD 9.) | — |
| 9a | Interaktív bevezető (backlog E14) a külső tesztelők előtt | üres böngészőben a Keret → túra → üres Tányér út végigmegy |

A 2. lépéstől a végleges alapanyaglista párhuzamosan készülhet; az app a prototípus
listájával is tesztelhető, amíg az nincs kész.

## 15. Nyitott kérdések

1. ~~**Saját domain:** kell-e, és mi legyen?~~ Eldöntve 2026-11-13: egyelőre nincs (12.).
2. ~~**Nettó vagy teljes szénhidrát**~~ Eldöntve 2026-11-13: rosttal együtt (5.1).
3. ~~**Alfa-tesztelők:** kik és mikor?~~ 2026-11-13: a felhasználó megtalálta őket.
4. ~~**Saját alapanyag szénhidrátja:** kell-e „Rost" mező?~~ Eldöntve 2026-11-13: nem, csak
   egy emlékeztető sor a szénhidrát mező alatt (PRD 6.5, Folyamatok 6.2).

## Döntésnapló

| Dátum | Döntés | Indok |
|---|---|---|
| 2026-11-13 | GitHub Pages, React + TypeScript, JSON alapanyaglista (id, név, kcal, fehérje, zsír, szénhidrát) | a felhasználó előre rögzített választása |
| 2026-11-13 | A `ketara-app` privát marad; Pages GitHub Pro-val | a termék később pénzt hozhat; a felhasználó választotta a Pro-t a „csak a build nyilvános" helyett |
| 2026-11-13 | kcal mindenhol 4/4/9, a JSON kcal ellenőrző adat | egy szabály a gondozott és a saját alapanyagra; a PRD 6.1 változatlan |
| 2026-11-13 | A listát a felhasználó állítja össze | a felhasználó döntése; a terv formátumot és ellenőrzést ad |
| 2026-11-13 | Egyszeri iOS-tipp a kezdőképernyőről | az iOS 7 napos törlése a legvalószínűbb adatvesztés, és export nincs |
| 2026-11-15 | Az iOS-tipp minden iOS-böngészőben (kivéve az alkalmazásba építetteket), és az első Kereten is | iOS 16.4 óta minden böngésző a kezdőképernyőre tud tenni; a telepített app üres tárolóval indul; a felhasználó döntése (ketara-app PR #15) |
| 2026-12-26 | Vonalkód-olvasó: `zxing-wasm` a buildben, minden eszközön | iOS-en nincs használható beépített olvasó; hálózat nélkül is működik; terv, a felhasználó felülbírálhatja |
| 2026-11-13 | Terv magyarul, kód angolul | a felhasználó jóváhagyta |
| 2026-11-13 | Szénhidrát rosttal együtt: USDA „by difference" változatlanul | az orvos a rosttal együtti CH-t nézi (a korábbi „rost nélkül" döntést aznap felülírta) |
| 2026-11-13 | Egyelőre nincs saját domain | a felhasználó döntése; költözéskor a tesztelők adatai a régi címen maradnak (12.) |
| 2026-11-13 | `localStorage`, hash-útvonalak, PWA, saját szimplex TS-ben, Vitest + orákulum | terv; a felhasználó a PR-ban felülbírálhatja |
| 2026-11-13 | A mutációs ellenőrzés rögzített hibalistával (`pnpm mutate:solver`) történik, nem CI-eszközzel | gyors, átlátható, és a CI-t nem lassítja; a felhasználó jóváhagyta |
| 2026-11-13 | Modulonkénti egységtesztek kötelezők (6.4/2) | a felhasználó kérése a ketara-app PR #3 átnézése után |
| 2026-11-13 | Saját hash-router és külön `src/state/` réteg | ketara-app PR #7; kevesebb függőség, a reducer Node-ban tesztelhető |
| 2026-11-13 | Időbélyeg a „legutóbb használt" értékeken és a tányérokon; újabb verziójú adatot régi app nem ír felül | a felhasználó jóváhagyta (ketara-app PR #5) |
| 2026-11-21 | Interaktív bevezető: séma v2 (`tourDone`, `tipsSeen`), a mintatányér és a futó túra csak memóriában, `tourDone: true` már induláskor, jelöltek a `config.json`-ban | a felhasználó döntései (backlog E14); a meglévő felhasználóknál a migráció indítja egyszer a túrát; az induláskori írás miatt a megszakított túra nem jön vissza, és egy később megnyitott fül nem indít másodikat (review 1. kör) |
