# Ketara — Folyamatok és képernyők v0.28

*Kísérőanyag a PRD v1.10-hez. Minden döntés onnan származik.*
*Utolsó frissítés: 2026-12-26 (6.1, 6.1b, 6.2, 7.: vonalkód, PRD 6.2, backlog E15). Előtte 2026-11-14 (Keret-szövegek a ketara-app PR #8, tányér-, csere- és választó-szövegek a PR #9, ⚠ panel-szövegek a PR #10, mentés- és Tányérjaim-szövegek a PR #11, saját alapanyag-szövegek a PR #12, az iOS-tipp felolvasott szövegei a PR #14 szerint; 2026-11-15: az iOS-tipp helye az első Kereten is, PR #15; 2026-11-21: 3. és 7.: interaktív bevezető, PRD 6.8; 2026-11-28: 5., 5.3 (a kcal-sor egész számokkal), 6.2, 6.4, 7.: a makrók sorrendje kalória, zsír, szénhidrát, fehérje, PRD 6.1; 2026-11-29: 5.1–5.4, 6.4 drótvázai, 6.2, 7.: „g" minden makró-érték után, rövidítések Zs, SzH, F, felolvasott „gramm" és „kilokalória", PRD 6.1; 2026-12-11: 6.4 drótváz és 7.: az „Egy étkezésre" blokk soronként egy értékkel; 2026-12-11, E14 előtt: 6.4 drótváz és szöveg: `Bevezető újra`; 7.: a túra 3. lépésének és a 4. tippnek felolvasott változata „gramm"-mal, S13.2; 2026-12-12: 4., 5., 7.: a fő képernyő neve „Tányér-kalkulátor", a lapok vissza gombja „‹ Tányér-kalkulátor", S13.4; 2026-12-12: 1., 2., 5., 6.1, 7.: a „Kész" helyett „+ Új tányér" a fő képernyőn, PRD 6.5, S13.5; 2026-12-12: 4., 5., 6.3, 7.: a cél-sáv felül a Tányéron és a Tányérjaimban, alatta a navigáció és a cím, S13.6; 2026-12-12: 3., 7.: a túra 7. lépése és a kihagyás utáni buborék: hol indítható újra, PRD 6.8, S13.7)*

---

## Kiindulás

Öt dolog rögzíti ezt a tervet:

1. **Az étkezési cél állandó** (napi sáv ÷ étkezésszám, minden étkezésre azonos
   zsír–fehérje aránnyal). Nincs étkezésválasztó.
2. **A megoldó a referenciatányérhoz keresi a legközelebbi megoldást** (relatív
   eltérésben); ha nincs korábbi használat, az alapanyag egyedi felülírásához, végül a
   kategória alapértékéhez.
3. **A ⚠ állapot gyakoribb lesz, mint a ✓.** Rögzítéssel különösen. Ez tehát nem
   hibaképernyő, hanem a termék fő állapota.

4. **A grammok nem ismétlődnek, csak a készlet.** A megoldó minden étkezésnél lefut.
   A **Tányér a főképernyő**; a Tányérjaim nem előzmény, hanem **kiindulópont-tár**.
   Egy mentett tányér megnyitása nem olvasás, hanem újraszámolás.

5. **Weboldal, fiók nélkül** (PRD 6.6). Nincs belépés, nincs szinkron: minden adat az
   eszközön marad, és hálózat nélkül is működik. Az első megnyitás egyből a Kerettel indul.

---

## 1. Folyamat — Új tányér összeállítása

Ez a termék fő útja. Ott áll a konyhában, előtte van, ami van.

```mermaid
flowchart TD
    A[Tányér, üres] --> B[+ Alapanyag]
    B --> C{Benne van a listában?}
    C -- nem --> D[Saját alapanyag felvitele]
    D --> E
    C -- igen --> E[Alapanyag a tányéron]
    E --> F{Van legalább 3?}
    F -- nem --> G["Még egy / két alapanyag kell"] --> B
    F -- igen --> H[Megoldó fut]
    H --> I{Sávon belül?}
    I -- igen --> J["✓ adagok kiírva"]
    I -- nem --> K["⚠ melyik makró, mennyivel, merre"]
    K --> L{Van rögzítés?}
    L -- igen --> M["Feloldás felajánlva,<br/>az eredmény előzetesével"]
    M --> N{Segít a feloldás?}
    N -- igen --> H
    N -- nem --> O["Kimondja: ebből nem jön ki"]
    L -- "nem, arány / kevés" --> O2["Megnevezi a segítő kategóriát:<br/>Kevés a zsír — Zsiradék"]
    O2 --> P2[Választó a kategórián nyílik] --> H
    L -- "nem, sok" --> O3["Megnevezi a legtöbbet adó alapanyagot:<br/>Sok a szénhidrát — Brokkoli cseréje segít"]
    O3 --> P3[Csere-választó azon a soron] --> H
    O --> P[Alapanyag hozzáadása vagy cseréje]
    P --> H
    J --> R{Mit választ?}
    K --> R
    R -- "Tányér mentése" --> S[Név megadása] --> T["Mentve: a grammok lesznek<br/>a legutóbb használt mennyiségek"]
    R -- "+ Új tányér" --> U{"Van nem mentett munka?"}
    U -- igen --> V{"Lecseréled?"}
    V -- Lecserélem --> W[Üres tányér]
    V -- Mégse --> R
    U -- nem --> W
```

**Nincs „Kész".** Ő dönti el, mit eszik meg, nem a szoftver: ha elfogadja a 6,6 g túllépést,
az app nem áll az útjába — csak egyszer, világosan megmondja, mi a helyzet. A grammokat csak
a mentés jegyzi meg (PRD 6.3); a `+ Új tányér` ✓ és ⚠ esetén is ott van, kiüríti a
tányért, nem mentett munkánál előbb rákérdez, és semmit nem jegyez meg (PRD 6.5). A korábbi
„Kész" az alfa-visszajelzés szerint érthetetlen volt: a hatása láthatatlan maradt.

**Rögzítés nélküli ⚠** (PRD 6.4): ha az arány sérül, a zsiradékot ajánlja; különben a
grammban legnagyobb eltérés dönti el, „kevés" vagy „sok". A segítő kategóriát kategóriánként
egy, a gondozó által kijelölt mintaalapanyaggal próbálja ki. Ha egyik sem segít, a zsákutca
szövege jön (7. fejezet).

---

## 2. Folyamat — Ismétlődő étkezés

```mermaid
flowchart TD
    A[Tányérjaim] --> B[Tányér kiválasztása]
    B --> C["Alapanyagok betöltve,<br/>a mentett grammok = referencia"]
    C --> D[Megoldó fut a mai célra]
    D --> E{Sávon belül?}
    E -- igen --> F["✓ adagok"]
    E -- nem --> G["⚠ + helyreállítás"]
    F --> H{Igazít a valósághoz?}
    G --> H
    H -- "rögzít: ennyi csirkét akarok" --> D
    H -- "cserél: brokkoli helyett zöldbab" --> D
    H -- nem --> I{"Eltér az összetétel vagy<br/>bármelyik gramm a tárolttól?"}
    I -- igen --> J["Frissítés vagy mentés új néven"]
    I -- "igen, de nem frissíti<br/>(a tányér nem változik)" --> K
    I -- nem --> K["Megeszi; legközelebb<br/>+ Új tányér vagy egy mentett tányér"]
    J --> K
```

**A megoldó itt is lefut.** A mentett tányér nem kész válasz — a grammok soha nem
ismétlődnek pontosan, mert a valóság minden nap más. A tárolt mennyiségek csak azt mondják
meg a megoldónak, milyen összetételt szeret. A mentett tányér rögzítés nélkül nyílik: a
tegnapi rögzítés tegnapi döntés volt. (Más az **aktuális tányér**: ha főzés közben bezárja
az appot, újranyitáskor ugyanaz vár rá, a rögzítésekkel együtt. Ez csak az eszközön van, és
csak egy új tányér törli, vagy egy mentett tányér megnyitása váltja le — PRD 6.6.)

Egy megváltozott mentett tányérnál semmi nem kötelez frissítésre: ha nem frissíti, a tárolt
tányér és a „legutóbb használt" értékek változatlanok maradnak.

Ez egyben megoldja a korábbi „elavult mentett tányér" veszélyt is: mivel minden megnyitás
újraszámol, egy javított keret (elgépelés) vagy módosított tápérték automatikusan átüt a
régi tányérokon. Külön ellenőrzés nem kell.

---

## 3. Folyamat — Első indítás

```mermaid
flowchart TD
    A0[Első megnyitás] --> A6{Van már keret<br/>ezen az eszközön?}
    A6 -- "igen, a bevezető már elindult egyszer" --> J0["Tányér — az eszközön tárolt adatokkal"]
    A6 -- "igen, de a bevezető még nem indult" --> J
    A6 -- nem --> B["Keret: egy képernyő<br/>(sávok, étkezésszám, arány)"]
    B --> H["Egy étkezésre ez jön ki:<br/>élőben, gépelés közben"]
    H --> I["Ez stimmel, kezdjük"]
    I --> F{Lehetséges a keret?}
    F -- nem --> F2["Megnevezi a hibás sort, nem menti"] --> B
    F -- igen --> F3{Gyanús érték?}
    F3 -- igen --> G["Egyszer visszakérdez, nem javít magától"]
    G -- "Igen, így van" --> J
    G -- "Javítom" --> B
    F3 -- nem --> J
    J["Vezetett első tányér (túra, 7 lépés)<br/>mintatányéron, a saját Kerettel"]
    J -- "Kezdjük vagy Kihagyom" --> K["Tányér: üres, vagy a felhasználó saját tányérja"]
```

Nincs belépés, hozzájárulás és süti-sáv (PRD 5., 6.6). Másik eszközön vagy a böngésző
adatainak törlése után a Ketara újra itt kezd.

**Keret.** Egyetlen képernyő (UX 8.1): a számított étkezési cél gépelés közben élőben
frissül, a gomb `Ez stimmel, kezdjük`. Gombnyomáskor jön az ellenőrzés: logikai hiba esetén
megnevezi a sort és nem menti; gyanús értéknél egyszer visszakérdez (`Igen, így van` /
`Javítom`).

A `H` lépés a legfontosabb az egész beállításban: **mutasd meg neki a kiszámolt étkezési
célt, mielőtt továbbenged.** Négy éve fejből tudja, mennyi jön ki egy étkezésre. Ha a mi
számunk más, azonnal látja, és rögtön kiderül, hogy félreértettük a papírt.

**Vezetett első tányér** (PRD 6.8, UX 8.3). A Keret után a Tányéron indul, elsötétített
képernyővel; mindig csak a következő elem koppintható, és minden lépésen ott a `Kihagyom` (a
7. kivételével).

| # | A felhasználó | A buborék |
|---|---|---|
| 1 | `+ Alapanyag`, kipipálja a három tételt, `Hozzáadás (3)` | felszólít, és megnevezi a hármat |
| 2 | elolvassa, `Tovább` | a grammok nyers súlyok; a makrósor; a ✓ |
| 3 | a fehérjeforrás grammjába beírja a megadott értéket | megnevezi az alapanyagot és a számot |
| 4 | elolvassa, `Tovább` | a beírás rögzít, a lakat mutatja; a ⚠ panel: mi lóg ki, miért, mi lenne feloldva |
| 5 | `{Alapanyag} feloldása` | felszólít a feloldásra |
| 6 | elolvassa, `Tovább` | újra ✓; ez csak minta volt, eltűnik |
| 7 | `Kezdjük` | kiemeli az „Étkezési cél" sávot: innen, a Keret aljáról indítható újra; a mintatányér eltűnik, jöhet a saját |

A mintatányér a gondozott lista jelöltjei közül az első, amelyen a felhasználó Keretével a ✓ és
a rögzítésből jövő ⚠ is megmutatható; ha egyik sem ilyen, **rövid túra** jön (1., 2., 6., 7. lépés)
az első jelölttel, rögzítés nélkül. A félbehagyott saját tányér a túra alatt nem látszik, de
érintetlen, és utána ott van. A túra a Keret aljáról (`Bevezető újra`, csak mentett Kerettel)
bármikor újraindítható. `Kihagyom` (vagy a rendszer-visszalépés) után a mintatányér azonnal
eltűnik, a saját tányér visszajön, és az „Étkezési cél" sávon megjelenik a 7. lépés buboréka
lépésszám nélkül, `Értem` gombbal. Ha egyszer elindult, magától nem jön vissza, akkor sem, ha az app
közben bezárult. Aki a bevezető előtt kezdte használni az appot, annál a következő megnyitáskor
egyszer magától indul.

---

## 4. Képernyőlista

| # | Képernyő | Egy mondatban |
|---|---|---|
| 1 | **Tányér-kalkulátor** (röviden: Tányér) | Itt történik minden: alapanyagok, adagok, eredmény, egy képernyőn. Fejléce, mint a Tányérjaimé: felül a cél-sáv, alatta a Tányérjaim gomb és a „Tányér-kalkulátor" cím. |
| 2 | **Alapanyag-választó** | Alsó lap: keresés, kategóriák, legutóbbiak. |
| 3 | **Saját alapanyag** | Név, kategória, 100 g tápérték. |
| 4 | **Tányérjaim** | Kiindulópontok: mentett alapanyag-kombinációk, megnyitáskor újraszámolva. |
| 5 | **Keret** | A dietetikus számai, a belőlük számolt étkezési cél, alul a figyelmeztetés. |

Öt képernyő. Ha ennél több lesz, valamit rosszul csinálunk. Az interaktív bevezető (3.) nem új
képernyő, hanem a Tányér és a választó fölötti réteg.

---

## 5. Tányér-kalkulátor — a fő képernyő állapotai

### 5.1 Üres

```
┌─ Tányér-kalkulátor ──────────────┐
│ Étkezési cél                  ⚙ │
│ Zs 45–70 g · SzH 5–10 g ·        │
│ F 20–25 g                        │
│ Tányérjaim   Tányér-kalkulátor   │
│ ──────────────────────────────── │
│                                  │
│   Még nincs alapanyag.           │
│   Válassz legalább hármat,       │
│   és kiszámolom az adagokat.     │
│                                  │
│                                  │
│ [ + Alapanyag                  ] │
│ [ Tányérjaim                   ] │
└──────────────────────────────────┘
```

A nagy `Tányérjaim` gomb **csak az üres tányéron** van. Máskor a Tányérjaim a fejléc második
sorában érhető el, a „Tányér-kalkulátor" cím mellett; fölötte, teljes szélességben a cél-sáv,
a ⚙ a jobb szélén (UX 3; S13.6).

### 5.2 Alulhatározott (1–2 alapanyag)

```
┌─ Tányér-kalkulátor ──────────────┐
│ Étkezési cél                  ⚙ │
│ Zs 45–70 g · SzH 5–10 g ·        │
│ F 20–25 g                        │
│ Tányérjaim   Tányér-kalkulátor   │
│ ──────────────────────────────── │
│ Tojás                   — g      │
│ Brokkoli                — g      │
│                                  │
│ [ + Alapanyag ]                  │
│ ──────────────────────────────── │
│ Még egy alapanyag kell a         │
│ számoláshoz.                     │
│ [ + Új tányér                  ] │
└──────────────────────────────────┘
```

A `— g` fontos: **a sorok már ott vannak, csak a szám hiányzik.** Így látszik, hogy nem
elromlott valami, hanem még nincs kész.

### 5.3 Sávon belül

```
┌─ Tányér-kalkulátor ──────────────┐
│ Étkezési cél                  ⚙ │
│ Zs 45–70 g · SzH 5–10 g ·        │
│ F 20–25 g                        │
│ Tányérjaim   Tányér-kalkulátor   │
│ ──────────────────────────────── │
│ Tojás       137 g (nyersen)   ◯  │
│ Brokkoli    100 g (nyersen)   ◯  │
│ Olaj         31 g (nyersen)   ◯  │
│                                  │
│ [ + Alapanyag ]                  │
│ ──────────────────────────────── │
│ ✓ Minden érték a sávon belül.    │
│                                  │
│ [ Tányér mentése               ] │
│ [ + Új tányér                  ] │
└──────────────────────────────────┘
```

Ha a Keretben van kcal-sáv, és a makrók szerinti megoldás abból kilóg, a ✓ alatt egy sor
jelenik meg: *„Kalória: 40 kcal-lal a sáv fölött."* Az állapot ✓ marad. A kilógást a
kiírt számok döntik el: a tányér egész kcal-ra kerekített értéke a sáv egészre kerekített
határain kívül esik (a Keret is így mutatja, pl. 566,67 → 567), és a {n} e két egész szám
különbsége, legalább 1. Így nem jelez a sor, amíg a kiírt számok a sávon belül vannak, és
ha jelez, a kiírt számokkal egyezik (566,4-es tető 566-nak, 566,6 kcal 567-nek látszik:
„1 kcal-lal a sáv fölött"). A makrósor kcal-cellája ugyanígy kap nyilat (UX 4.4).

**Mentett tányérból indulva** a mentés helyén két gomb áll, ha az eredmény eltér a
tároltaktól:

```
│ ✓ Minden érték a sávon belül.    │
│                                  │
│ [ Csütörtöki csirkés frissítése ]│
│ [ Mentés új néven              ] │
│ [ + Új tányér                  ] │
```

A két mentőgomb akkor jelenik meg, ha **a sorok halmaza** (csere, hozzáadás, törlés) **vagy
bármelyik kiírt gramm** eltér a tárolttól; a frissítés az összetételt is felülírja. Ha nem
tér el, nincs mentőgomb, csak a `+ Új tányér`. A horgony így csak akkor mozdul, ha ő
mozdítja. Nem sodródik el csendben, és nem is ragad be véglegesen egy elavult összetételbe.

**`+ Új tányér`** mindig ott van, amint van legalább egy alapanyag (az 1–2 alapanyagos
állapotban, 5.2-ben is). Kiüríti a tányért; ha nem mentett munka van rajta, előbb a
Tányérjaimból ismert kérdés: *„A mostani tányér nincs elmentve. Lecseréled?"* (Lecserélem /
Mégse). Semmit nem jegyez meg: a „legutóbb használt" mennyiségek csak mentéskor frissülnek
(PRD 6.3, 6.5).

**Mentéskor a 0 g-os sor kimarad** a tányérból (PRD 6.5); a mentés lapja ezt kiírja:
*„Kimarad a tányérból, mert 0 g: {Alapanyag}."*

A ◯ minden soron ott van, halványan — ez a rögzítés gombja (rögzítve 🔒; UX 4.2). Nem külön menüben,
nem hosszú nyomásra: **látható és egy koppintás.** Ez a funkció, amit ő maga kért.

**Soron belüli műveletek** (koppintás a néven): `Rögzítés` · `Csere` · `Törlés`.
A csere ugyanannak a kategóriának a tagjait kínálja (a tányéron már szereplők nélkül), és
**leveszi a rögzítést** —
180 g brokkolit rögzíteni nem ugyanaz, mint 180 g zöldbabot.

```
┌─ Csere: Brokkoli ────────── ✕ ──┐
│ Zöldség                          │
│  Zöldbab · Karfiol · Cukkini     │
│  Spenót · Paprika · Sárgarépa    │
│ ──────────────────────────────── │
│ [ Másik kategóriából…          ] │
└──────────────────────────────────┘
```

A **`Másik kategóriából…`** nem csere, hanem törlés + hozzáadás egy mozdulatban: a sor (a
rögzítésével együtt) kikerül, és a választó minden kategóriával megnyílik. Az új alapanyag a
saját referenciájáról indul, nem a régi grammjáról.

### 5.4 Legközelebbi elérhető (⚠) — rögzítés az ok

```
┌─ Tányér-kalkulátor ──────────────┐
│ Étkezési cél                  ⚙ │
│ Zs 45–70 g · SzH 5–10 g ·        │
│ F 20–25 g                        │
│ Tányérjaim   Tányér-kalkulátor   │
│ ──────────────────────────────── │
│ Tojás       240 g (nyersen)   🔒 │
│ Brokkoli     48 g (nyersen)   ◯  │
│ Olaj         39 g (nyersen)   ◯  │
│                                  │
│ [ + Alapanyag ]                  │
│ ──────────────────────────────── │
│ ⚠ Fehérje: 6,6 g-mal a sáv       │
│ fölött.                          │
│                                  │
│ Rögzítve: Tojás 240 g (nyersen). │
│ Ez önmagában 30,2 g fehérjét hoz.│
│ A sáv teteje 25 g.               │
│                                  │
│ Ha feloldod: Tojás               │
│ 137 g tojás · 100 g brokkoli ·   │
│ 31 g olaj (nyersen) → minden     │
│ érték a sávon belül.             │
│                                  │
│ [ Tojás feloldása ]  [+ Alapanyag]│
│ [ Tányér mentése               ] │
│ [ + Új tányér                  ] │
└──────────────────────────────────┘
```

Négy dolog, ami itt szándékos:

- **A 🔒 (rögzített) más, mint a ◯ (rögzíthető)**, alakban, színben és szövegben is
  (UX 4.2). Ránézésre látszik, mi fix.
- **Az előzetes megmondja, hová vezet a feloldás** — itt a sávba; ha az sem elég, azt
  mondja ki. Enélkül a felhasználó vaktában
  nyomkod, és pontosan azt csinálja, amit ma is: próbálgat 10 percig.
- **A `+ Új tányér` ott van.** A ⚠ nem zsákutca: a tányér így is megehető, és bármikor
  újrakezdhető. Nem kérdezünk rá kétszer.
- **A brokkoli 48 g-ra csökken.** A megoldó ⚠ esetén előbb az arányt tartja, aztán a
  kilógást csökkenti (PRD 6.3): a brokkoli is hoz fehérjét, ezért addig megy le, amíg a
  szénhidrátsáv alja engedi. Az olaj annyi, amennyit az arány kér.

A ⚠ sorai rögzített sorrendben jönnek, mindegyik egyszer: arány → a kilógó makrók (a
grammban nagyobb elöl) → 0 g-ra szorult sor → kerekítés → kcal (PRD 6.4). Az első a
címsor; utána az ok, az előzetes, a gombok.

### 5.5 Minden alapanyag rögzítve

```
│ Tojás       160 g (nyersen)   🔒 │
│ Brokkoli    150 g (nyersen)   🔒 │
│ Olaj         20 g (nyersen)   🔒 │
│ ──────────────────────────────── │
│ ⚠ Zsír–fehérje arány: 1,5 : 1,   │
│ a minimum 2 : 1.                 │
│ Zsír: 8,4 g-mal a sáv alatt.     │
│ Szénhidrát: 1,6 g-mal a sáv      │
│ fölött.                          │
│ Nincs mit kiszámolni — minden    │
│ adag rögzítve.                   │
│                                  │
│ Ha feloldod: Olaj                │
│ 33 g olaj (nyersen) → Szénhidrát:│
│ 1,6 g-mal a sáv fölött.          │
│                                  │
│ Ha feloldod mindet:              │
│ 137 g tojás · 100 g brokkoli ·   │
│ 31 g olaj (nyersen) → minden     │
│ érték a sávon belül.             │
│                                  │
│ [ Olaj feloldása ]               │
│ [ Rögzítések feloldása         ] │
│ [ Tányér mentése               ] │
│ [ + Új tányér                  ] │
```

Ez nem hibaállapot: **kiértékelés.** „Ezt akarom enni — jó lesz?" Legitim kérdés, és a
termék válaszol rá.

A kiértékelésnek is van ✓/⚠ címsora, és alatta ugyanúgy ott a mentés helye és a `+ Új tányér`
(PRD 6.2). A makrósor (UX 4.4) itt is látszik.

**Melyik feloldást ajánlja:** a megoldó egyenként kipróbálja mindhárom feloldást. Egyik
egyedi feloldás sem hoz sávba; az olajé csökkenti legjobban a kilógást.
Ezért kerül mellé a „Rögzítések feloldása" is — ez minden rögzítést felold, az eredményét
ugyanígy előre mutatva („Ha feloldod mindet: …"), és csak akkor jelenik meg, ha egyetlen
feloldás sem elég. Ha valamelyik egyedül sávba hozna, csak az az egy gomb állna ott.

---

## 6. A többi képernyő

### 6.1 Alapanyag-választó (alsó lap)

```
┌─ Alapanyag ──────────────── ✕ ──┐
│ [🔍 név vagy vonalkód  ] [ ▥ ] │
│ ──────────────────────────────── │
│ Legutóbb használt                │
│  Csirkemell · Tojás · Brokkoli   │
│  Cukkini · Olívaolaj · Vaj       │
│ ──────────────────────────────── │
│ Fehérjeforrás      >             │
│ Gabonaköret        >             │
│ Zöldség            >             │
│ Zsiradék           >             │
│ Gyümölcs           >             │
│ Tejtermék          >             │
│ ──────────────────────────────── │
│ [ + Saját alapanyag            ] │
└──────────────────────────────────┘
```

**Állapotok:** üres kereső (legutóbbiak + kategóriák) · találatok · nincs találat.

A lap több alapanyagot is felvesz egy menetben; alul a gomb: `Hozzáadás (3)` (UX 5). A
„Legutóbb használt" a mentések alapján töltődik. Ha a tányéron már 8 alapanyag
van, többet nem enged: *„Egy tányéron legfeljebb 8 alapanyag lehet."*

Nincs találat esetén: *„Nincs ilyen a listában. Felviszed sajátként?"* — és a beírt szöveg
átkerül a névmezőbe. Ne kelljen újra begépelni.

**Beírt vonalkód.** Ha a beírt szöveg csak számjegy (szóköz és kötőjel nem számít), a kereső a
nevek mellett a vonalkódokat is nézi, teljes egyezésre. 4 számjegytől, amíg a kód nem teljes, a
„nincs ilyen" helyett ez áll: *„Írd be a vonalkód összes számát."* Teljes, de ismeretlen kódnál a
szöveg a vonalkódra szól, és a gomb a Vonalkód mezőbe viszi a számot, nem a névbe.

### 6.1b Vonalkód beolvasása

```
┌─ Vonalkód ───────────────── ✕ ──┐
│ ┌──────────────────────────────┐ │
│ │        (kamerakép)           │ │
│ │   ┌──────────────────────┐   │ │
│ │   │  ▌▌▐ ▌▐▐▌ ▌▐ ▌▌▐▌    │   │ │
│ │   └──────────────────────┘   │ │
│ └──────────────────────────────┘ │
│ Tartsd a vonalkódot a keretbe.   │
│ [ Beírom inkább                ] │
└──────────────────────────────────┘
```

A ▥ gomb nyitja, a választó fölött. Az első alkalommal a telefon engedélyt kér a kamerához.

- **Ismert kód:** a lap bezárul, az alapanyag pipát kap, a tányérra kerül, és egy sor megnevezi.
  Vissza a választóba, így rögtön jöhet a következő.
- **Ismeretlen kód:** a kamera leáll, a lapon a „nincs ilyen" szöveg, `+ Saját alapanyag` és
  `Újra` gomb.
- **`Beírom inkább`:** bezárja a lapot, és a keresőre viszi a fókuszt.
- **✕, vissza, háttérbe küldött app:** a kamera leáll.

### 6.2 Saját alapanyag

```
┌─ Saját alapanyag ────────────────┐
│ Név                              │
│ [ Anyu túrója                  ] │
│                                  │
│ Márka (nem kötelező)             │
│ [                              ] │
│                                  │
│ Kategória                        │
│ Fehérjeforrás · Gabonaköret      │
│ Zöldség · Zsiradék · Gyümölcs    │
│ [Tejtermék]                      │
│                                  │
│ 100 grammban, nyersen            │
│ Zsír        [  1 ] g             │
│ Szénhidrát  [  4 ] g             │
│  Ha a csomagoláson külön sorban  │
│  van a rost, add hozzá.          │
│ Fehérje     [ 13 ] g             │
│                                  │
│ Vonalkód (nem kötelező)          │
│ [ 5991234567890                ] │
│                                  │
│ [ Mentés                       ] │
└──────────────────────────────────┘
```

A kategória választógombsor (hat elem, egy kijelölt; UX 6), nem legördülő lista.

**A kategória kötelező, és ez nem adminisztráció:** ebből jön az alapérték, amihez a
megoldó horgonyoz az első használatnál. Ha nincs kategória, az első javaslat vaktában
születik.

**Rost.** A szénhidrát rosttal együtt értendő (PRD 4.2), a magyar csomagolás viszont rost
nélkül adja meg. Ezért a szénhidrát mező alatt mindig ott áll egy másodlagos sor: *„Ha a csomagoláson külön sorban van a rost, add hozzá a szénhidráthoz."* Külön Rost mező nincs.

**Ellenőrzés:** zsír + szénhidrát + fehérje ≤ 100 g. Ha nem, a szöveg: *„100 grammban ennyi nem
fér el. Nézd meg a csomagolást."* Nem „érvénytelen bevitel".

**Márka.** A választóban, a cserében és a tányér során a név mellett látszik, kisebb betűvel
(„Vaj · A márka"). Két azonos nevű alapanyag különböző márkával megengedett.

**Vonalkód.** Beolvasásból vagy beírt kódból érkezve ki van töltve, és átírható. Ellenőrzés: 8, 12
vagy 13 számjegy, jó ellenőrző számmal, nem kimért áru kódja, és nem másik alapanyagé.

**Szerkesztés és törlés.** A saját alapanyag a választóban a „…" menüből szerkeszthető
(ugyanez a lap, kitöltve) és törölhető. Ha mentett tányér használja, törlés előtt alsó lap:
*„Anyu túrója — ezekben a tányérokban szerepel: Reggeli túrós. Törléskor kikerül
belőlük."* — `Törlöm` / `Mégse`. Az így üressé váló tányér is törlődik; a 3-nál kevesebb
sorral maradó megmarad, és hiányos állapotban nyílik (5.2).

### 6.3 Tányérjaim

```
┌─ Tányérjaim ─────────────────────┐
│ Étkezési cél                  ⚙ │
│ Zs 45–70 g · SzH 5–10 g ·        │
│ F 20–25 g                        │
│ ‹ Tányér-kalkulátor   Tányérjaim │
│ ──────────────────────────────── │
│ Csütörtöki csirkés               │
│ csirkemell · cukkini · vaj       │
│                                  │
│ Reggeli túrós                    │
│ túró · dió · tejszín             │
│                                  │
│ Tojásos vacsora                  │
│ tojás · brokkoli · olaj          │
│                                  │
│ [ + Új tányér                  ] │
└──────────────────────────────────┘
```

**Üres állapot — az első nap:**
*„Még nincs mentett tányérod. Számolj ki egyet, és mentsd el — legközelebb innen indulhatsz."*

Ez az üres állapot fontos: **megmondja, mi lesz a jutalom.** A termék az első héten
gyűjt, utána fizet.

**Megnyitáskor:** a tányér nem kész számokkal nyílik meg, hanem betölti az alapanyagokat,
és **újraszámol**. A mentett grammok a horgony, nem a válasz. Ha a felhasználó ezt nem
látja, azt fogja hinni, hogy elromlott valami — ezért a fejlécben egy sor:
*„{Tányér neve} — a mai célra újraszámolva."* A tányér rögzítés nélkül nyílik.

**Átnevezés és törlés** a sor „…" menüjéből. A tányérnév egyedi: foglalt névnél a
névmező alatt *„Már van ilyen nevű tányér."*, és a mentés addig nem aktív.

### 6.4 Keret

```
┌─ Keret ──────────────────────────┐
│ Napi sávok                       │
│ Ha a papíron van.                │
│ Kalória (nem kötelező)           │
│             [    ]–[    ] kcal   │
│ Zsír        [135]–[210] g        │
│ Szénhidrát  [ 15]–[ 30] g        │
│ Fehérje     [ 60]–[ 75] g        │
│                                  │
│ Étkezések száma      [ 3 ]       │
│ Zsír : fehérje, min. [ 2 ] : 1   │
│ ──────────────────────────────── │
│ Egy étkezésre ez jön ki:         │
│ Zs 45–70 g                       │
│ SzH 5–10 g                       │
│ F 20–25 g                        │
│                                  │
│ [ Mentés                       ] │
│ ──────────────────────────────── │
│ A Ketara számol, nem tanácsot ad.│
│ Nem helyettesíti a dietetikust.  │
│ Bevezető újra                    │
└──────────────────────────────────┘
```

**Figyelmeztetés.** A Keret alján, a Mentés gomb után, egy sorban (PRD 6.7). Alatta, később megnyitott Kereten, a `Bevezető újra` szöveges gomb (UX 8.1, PRD 6.8).

Az „Egy étkezésre ez jön ki” blokk a lényeg. **Nem beviteli mező, hanem visszajelzés** — ő négy éve tudja
fejből, mennyi jön ki egy étkezésre, és itt azonnal látja, hogy jól értettük-e a papírt.

Az arány mezőben csak a zsír oldala írható, alapértéke 2. Minden szöveg ezt az értéket
írja ki.

**Lehetetlen keret:** ha egy alsó határ nagyobb a felsőnél, vagy a zsírsáv teteje kisebb,
mint {min} × a fehérjesáv alja, a termék nem menti, és megnevezi a sort: *„A zsírsáv teteje
kisebb, mint amit az arány a fehérjéhez kér. Így egyetlen tányér sem jönne ki."*

**Gyanús érték:** a termék nem javítja csendben, és nem is tiltja meg. Visszakérdez
egyszer — alacsony értéknél: *„Ez alacsonyabb, mint amit dietetikusok általában adnak.
Biztosan így van a papíron?"*; szűk sávnál: *„Ez a sáv nagyon szűk, kevés tányér fog
beleférni. Biztosan így van a papíron?"* — és ha igen, elfogadja. A küszöbök (a kcal-sáv
felső határa 1200 — csak ha van kcal-sáv —, a fehérjesáv felső határa 50 g, a sávszélesség a
felső határ 10%-a) helykitöltők, a dietetikus erősíti meg őket.
Nem a mi dolgunk felülbírálni a dietetikust; a mi dolgunk észrevenni az elgépelést.

## 7. Szövegek egy helyen

| Hol | Szöveg |
|---|---|
| Fő képernyő, cím a Tányérjaim gomb mellett | Tányér-kalkulátor |
| Tányérjaim, Keret, Saját alapanyag: vissza gomb | ‹ Tányér-kalkulátor (a felolvasott név is „Tányér-kalkulátor") |
| Tányér, üres | Még nincs alapanyag. Válassz legalább hármat, és kiszámolom az adagokat. |
| Tányér, 2 alapanyag | Még egy alapanyag kell a számoláshoz. |
| Tányér, 1 alapanyag | Még két alapanyag kell a számoláshoz. |
| ✓ | Minden érték a sávon belül. |
| ✓ vagy ⚠ + kcal | Kalória: {n} kcal-lal a sáv {fölött / alatt}. ({n}: a kiírt egész kcal és a kerekített sávhatár különbsége, F 5.3) — felolvasva: „… {n} kilokalóriával …" |
| ⚠ általános | {Makró}: {n,n} g-mal a sáv {fölött / alatt}. — felolvasva: „… {n,n} grammal …" |
| ⚠ rögzítés az ok, felső él | Rögzítve: {Alapanyag} {n} g (nyersen). Ez önmagában {m,m} g {makrót} hoz. A sáv teteje {k} g. — felolvasva: minden „g" helyén „gramm" |
| ⚠ rögzítés az ok, alsó él | Rögzítve: {Alapanyag} {n} g (nyersen). Mellette a {makró} legfeljebb {m,m} g lehet. A sáv alja {k} g. — felolvasva: minden „g" helyén „gramm" |
| ⚠ feloldás-előzetes, sikeres | Ha feloldod: {Alapanyag}<br>{adagok} (nyersen) → minden érték a sávon belül. |
| ⚠ feloldás-előzetes, részleges | Ha feloldod: {Alapanyag}<br>{adagok} (nyersen) → {Makró}: {n,n} g-mal a sáv {fölött / alatt}. |
| ⚠ rögzítés az ok, egyik sem lóg ki egymagában | A rögzített adagok miatt a {makró} nem fér a sávba. |
| ⚠ rögzítés az ok, csak az arány (nem zsákutca) | A rögzített adagok miatt a zsír–fehérje arány nem jön ki. |
| ⚠ mindet feloldva, előzetes | Ha feloldod mindet:<br>{adagok} (nyersen) → {minden érték a sávon belül / Makró: n,n g-mal a sáv fölött / alatt}. |
| ⚠ arány | Zsír–fehérje arány: {x,x} : 1, a minimum {min} : 1. |
| ⚠ 0 g | 0 g-ra szorult: {Alapanyag}. Ebben a tányérban nem fér el — cseréld vagy vedd ki. — felolvasva: „0 grammra szorult: …" |
| ⚠ kerekítés az ok | Egész grammokra kerekítve nem fér bele a sávba. |
| ⚠ nincs rögzítés, arány vagy kevés | Kevés a {makró} — adj hozzá a {Kategória} közül. |
| ⚠ nincs rögzítés, sok | Sok a {makró} — {Alapanyag} cseréje segít. |
| ⚠ zsákutca | Ezekből az alapanyagokból nem jön ki. {Adj hozzá egy újat, vagy cserélj egyet. / tele tányéron: Cserélj egyet, vagy vegyél ki egyet.} |
| ⚠ nincs rögzítés, kevés, tele tányér (8 sor) | Kevés a {makró}, és több alapanyag nem fér a tányérra — cserélj egyet, vagy vegyél ki egyet. |
| Felolvasva: előzetes nyila | a „→" helyén vessző: „{adagok} (nyersen), {eredmény}" |
| ⚠ helyreállító gombok | {Alapanyag} feloldása · + {Kategória} · {Alapanyag} cseréje · + Alapanyag |
| Több rögzítés, egyik feloldás sem elég | Rögzítések feloldása |
| Minden rögzítve | Nincs mit kiszámolni — minden adag rögzítve. |
| Rögzített sor | rögzítve · (nyersen) |
| Sor-műveletek | Rögzítés / Feloldás · Csere · Törlés |
| Csere-választó alja | Másik kategóriából… |
| Törlés után | Törölve: {Alapanyag}. Visszavonás |
| Választó gombja | Hozzáadás ({n}) |
| Választó, 8 alapanyag | Egy tányéron legfeljebb 8 alapanyag lehet. |
| Választó ⚠-ból nyitva | A {makróhoz} ezek segítenek a legtöbbet. |
| Választó, saját | + Saját alapanyag |
| Nincs keresési találat | Nincs ilyen a listában. Felviszed sajátként? |
| Kereső (helykitöltő és felolvasott név) | Név vagy vonalkód |
| Vonalkód gomb (felolvasva) | Vonalkód beolvasása |
| Vonalkód lap, címe | Vonalkód |
| Vonalkód lap, a kép alatt | Tartsd a vonalkódot a keretbe. |
| Vonalkód lap, gombjai | Beírom inkább · Újra |
| Beolvasva, felkerült | Felkerült: {Alapanyag}. |
| Beolvasva, már a tányéron | Már a tányéron van: {Alapanyag}. |
| Beolvasva, tele a tányér | Megvan: {Alapanyag}. Egy tányéron legfeljebb 8 alapanyag lehet. |
| Ismeretlen vonalkód | Ez a vonalkód még nincs a listában. Felviszed sajátként? A tápértéket a csomagolásról írd be. |
| Beírt vonalkód, még nem teljes | Írd be a vonalkód összes számát. |
| Vonalkód, rossz ellenőrző szám vagy hossz | Ez a vonalkód nem jó. Nézd meg még egyszer a számokat. |
| Kimért áru kódja | Ez a bolt saját címkéje, nem a termék vonalkódja. Keresd név szerint. |
| Nincs kamera-engedély | A kamera nincs engedélyezve. Engedélyezd a böngésző beállításaiban, vagy írd be a vonalkódot. |
| A kamera nem indul | A kamera most nem indul el. Írd be a vonalkódot. |
| Saját alapanyag, a vonalkód mezője | Vonalkód (nem kötelező) |
| Saját alapanyag, foglalt vonalkód | Ez a vonalkód már ezé: {Alapanyag}. |
| Saját alapanyag, a szénhidrát mező alatt | Ha a csomagoláson külön sorban van a rost, add hozzá a szénhidráthoz. |
| Érvénytelen tápérték | 100 grammban ennyi nem fér el. Nézd meg a csomagolást. |
| Tányérjaim, üres | Még nincs mentett tányérod. Számolj ki egyet, és mentsd el — legközelebb innen indulhatsz. |
| Mentett tányér megnyitva | {Tányér neve} — a mai célra újraszámolva. |
| Mentés gombjai | Tányér mentése · Mentés új néven · Mentés |
| Mentés lap, ⚠ | {Makró}: {n,n} g-mal a sáv {fölött / alatt}. — felolvasva: „… {n,n} grammal …" |
| Mentés lap, 0 g-os sor | Kimarad a tányérból, mert 0 g: {Alapanyag}. |
| Mentés után | Mentve: {Tányér neve} |
| Tányérjaim és fő képernyő, nem mentett munka | A mostani tányér nincs elmentve. Lecseréled? — Lecserélem / Mégse |
| Tányérjaim és fő képernyő, új | + Új tányér |
| Tányér törlése után | Törölve: {Tányér neve}. Visszavonás |
| Frissítés gomb | {Tányér neve} frissítése |
| Frissítés után | Frissítve. Legközelebb innen indul. |
| Foglalt tányérnév | Már van ilyen nevű tányér. |
| Mentés lap, a mező címkéje | Név |
| Tányérjaim, „…" gomb (felolvasva) | {Tányér neve}: további lehetőségek |
| Tányérjaim, „…" menü | Átnevezés · Törlés |
| Átnevezés lap, a mező címkéje | Új név |
| Csere-kérdés lap neve (felolvasva) | Tányér lecserélése |
| Saját alapanyag törlése, tányérban használt | {Alapanyag} — ezekben a tányérokban szerepel: {tányérok}. Törléskor kikerül belőlük. — Törlöm / Mégse |
| Saját alapanyag törlése, tányérban nem használt | (kérdés nélkül) Törölve: {Alapanyag}. Visszavonás |
| Saját alapanyag lap, címkék | Név · Márka (nem kötelező) · Kategória · 100 grammban, nyersen · Zsír · Szénhidrát · Fehérje · Vonalkód (nem kötelező) · Mentés |
| Saját alapanyag, üres név | Írj be egy nevet. |
| Saját alapanyag, foglalt név (márkával együtt) | Már van ilyen nevű alapanyag. |
| Alapanyag márkával, listában és sorban | {Alapanyag} · {Márka} (felolvasva: „{Alapanyag}, {Márka}") |
| Alapanyag márkával, mondatban | {Alapanyag}; ha a tányéron két azonos nevű van: {Alapanyag} ({Márka}) |
| Saját alapanyag, nincs kategória | Válassz kategóriát. |
| Saját alapanyag, üres makrómező | Írd be a csomagolásról. Ha nincs benne, írj 0-t. |
| Saját alapanyag, nem szám | Csak számot írj be. |
| Választó, saját alapanyag „…" gombja (felolvasva) | {Alapanyag}: további lehetőségek |
| Választó, saját alapanyag „…" menü | Szerkesztés · Törlés |
| Saját alapanyag törlése, a kérdés neve (felolvasva) | Alapanyag törlése |
| Saját alapanyag mentése tele tányérnál | Mentve: {Alapanyag}. A tányérra nem került, mert egy tányéron legfeljebb 8 alapanyag lehet. Ha ezt szeretnéd rajta, vegyél le egyet, és tedd fel a + Alapanyag gombbal. |
| Csere rögzített soron | A rögzítés lekerült, mert az alapanyag változott. — Visszavonás |
| Csere nem rögzített soron | Csere: {Alapanyag} → {Alapanyag}. — Visszavonás (felolvasva: „Csere: {Alapanyag} helyett {Alapanyag}.") |
| Csere-lap címe | Csere: {Alapanyag} |
| Csere-lap, rögzített soron | A csere leveszi a rögzítést. |
| Csere-lap, nincs más a kategóriában | Ebben a kategóriában nincs más alapanyag. |
| Választó, a kategóriák fölött | Kategóriák |
| Választó gombja, semmi sincs kijelölve | Bezárás |
| Gramm-mező, nem 1–5000 g | Írj be egy számot 1 és 5000 gramm között. |
| Gramm-mező, 0 g | Ha nem kell belőle, vedd ki: koppints a nevére, majd Törlés. |
| Felolvasva: sor | {Alapanyag}, {n} gramm, nyersen{, rögzítve} |
| Felolvasva: ◯ / 🔒 (lenyomott állapottal) | {Alapanyag} rögzítése |
| Felolvasva: gramm-mező | {Alapanyag}, gramm, nyersen |
| Makrósor (kiírva) | {n} kcal · Zs {n,n} g · SzH {n,n} g · F {n,n} g · {x,x} : 1 (sávon kívül ↑ vagy ↓ az érték után) |
| Felolvasva: makrósor | Makrók ezen a tányéron — {n} kilokalória{, a sáv fölött / alatt} · {Makró} {érték} gramm{, a sáv fölött / alatt} · Zsír–fehérje arány {x,x} az 1-hez{, a minimum alatt} · Zsír–fehérje arány: nincs fehérje |
| Felolvasva: választó, tányéron lévő | {Alapanyag}, már a tányéron |
| Keret, bevezető (első indítás) | Írd be a dietetikusod számait. Csak egyszer kell. |
| Keret, kcal-sáv fölött | Ha a papíron van. |
| Keret, a kcal-sáv neve | Kalória (nem kötelező) |
| Keret, élő cél | Egy étkezésre ez jön ki: |
| Keret, élő cél értékei (kiírva) | soronként egy érték, „·" nélkül: {a–b} kcal (csak kcal-sávval) · Zs {a–b} g · SzH {a–b} g · F {a–b} g (amíg egy sáv hiányos: „Zs – g") |
| Felolvasva: élő cél értékei | Kalória {a–b} kilokalória, Zsír {a–b} gramm, Szénhidrát {a–b} gramm, Fehérje {a–b} gramm (hiányos sávnál: „{Sáv} még nincs") |
| Felolvasva: Keret mezői | {Sáv}, alsó határ (kilokalória / gramm) · {Sáv}, felső határ (kilokalória / gramm) |
| Felolvasva: Saját alapanyag mezői | Zsír (gramm) · Szénhidrát (gramm) · Fehérje (gramm) |
| Keret gombja | Ez stimmel, kezdjük (első indításkor) · Mentés (később) |
| Keret, gyanús érték gombjai | Igen, így van · Javítom |
| Keret, gyanúsan alacsony | {A kalóriasáv / A fehérjesáv / A kalória- és a fehérjesáv} teteje alacsonyabb, mint amit dietetikusok általában adnak. |
| Keret, gyanúsan szűk | {A zsírsáv / … / A zsír-, a szénhidrát- és a fehérjesáv} nagyon szűk, kevés tányér fog beleférni. |
| Keret, gyanús érték kérdése (a sorok után, egyszer) | Biztosan így van a papíron? — Igen, így van · Javítom |
| Keret, lehetetlen (alsó > felső) | Az alsó határ nagyobb a felsőnél. Nézd meg a papírt. |
| Keret, lehetetlen (arány) | A zsírsáv teteje kisebb, mint amit az arány a fehérjéhez kér. Így egyetlen tányér sem jönne ki. |
| Keret, nem szám | Csak számot írj be. |
| Keret, csak egy kcal-határ | Add meg mindkét határt, vagy hagyd üresen mindkettőt. |
| Keret, étkezésszám | Írj be egy egész számot 1 és 10 között. |
| Keret, arány ≤ 0 | Írj be egy 0-nál nagyobb számot, például 2-t. |
| Tányér és Tányérjaim fejléce, a cél-sáv első sora | Étkezési cél |
| Tányér és Tányérjaim fejléce, cél-sáv (kiírva) | Zs {a–b} g · SzH {a–b} g · F {a–b} g |
| Felolvasva: cél-sáv gombja (Tányér és Tányérjaim) | Étkezési cél, Keret: Zsír {a–b} gramm, Szénhidrát {a–b} gramm, Fehérje {a–b} gramm |
| iOS-tipp (Tányér teteje és az első indítás Keretje, egyszer) | Tedd a kezdőképernyőre, különben az iPhone egy hét szünet után törölheti az adataidat. Megosztás → Főképernyőhöz adás. — Értem |
| iOS-tipp, képernyőolvasónak (a nyíl helyett) | Tedd a kezdőképernyőre, különben az iPhone egy hét szünet után törölheti az adataidat. Megosztás, majd Főképernyőhöz adás. |
| iOS-tipp sávjának neve (képernyőolvasó) | Tipp |
| Túra, minden lépésen (a 7. kivételével) | Kihagyom |
| Túra, buborék neve (képernyőolvasó) | Bevezető, {n}. lépés a {m}-ből/-ból (a szám hangrendje szerint: „a 7-ből”, „a 4-ből”) |
| Túra 1. (Tányér) | Rakjunk össze egy mintatányért. Koppints a + Alapanyag gombra. |
| Túra 1. (választó) | Pipáld ki ezt a hármat: {a}, {b}, {c}. Aztán koppints a Hozzáadás gombra. |
| Túra 1., a választó sorának címe | Bevezető |
| Túra 2. | Kiszámoltam az adagokat a te sávjaidhoz. A ✓ azt jelenti: a zsír, a szénhidrát és a fehérje a sávodon belül van, és a zsír–fehérje arány is eléri a minimumot. Minden gramm nyers súly. Alul a tányér kalóriája, a makrók (zsír, szénhidrát, fehérje) és az arány. — Tovább |
| Túra 2., rövid túra, ⚠ esetén | Kiszámoltam a legközelebbi tányért a te sávjaidhoz. A ⚠ megmondja, mi lóg ki, és mi segít. Minden gramm nyers súly. — Tovább |
| Túra 3. | Ha egy alapanyagból pontosan annyit akarsz, amennyit te mondasz, írd be a grammját. {Alapanyag}: koppints a grammjára, és írd be: {n} g (nyersen). |
| Túra 3., ha még ✓ | Ez még belefér. Írj be többet: {n} g (nyersen). |
| Túra 3., ha más ⚠ jön | Ezzel más jön ki, mint amit meg akarok mutatni. Írd be pontosan ezt: {n} g (nyersen). |
| Túra 3., felolvasva (a fenti három) | ugyanaz, de a beírandó szám „{n} gramm, nyersen" (pl. „… írd be: 230 gramm, nyersen.") |
| Túra 4. | A beírt gramm rögzít: a lakat mutatja, ezt a Ketara nem mozdítja. Ezzel a rögzítéssel nem jön ki: a panel megmondja, mi lóg ki, miért, és mi lenne, ha feloldanád. — Tovább |
| Túra 5. | Oldd fel a rögzítést ezzel a gombbal: {Alapanyag} feloldása. |
| Túra 6. | A makrók és az arány újra rendben. Ennyi az alap. Ez csak minta volt, eltüntetem. — Tovább |
| Túra 6., rövid túra | Ennyi az alap. Ez csak minta volt, eltüntetem. — Tovább |
| Túra 7. (az „Étkezési cél" kiemelve) | Ha újra megnéznéd ezt a bevezetőt: koppints az Étkezési célra, és a Keret alján ott a Bevezető újra gomb. — Kezdjük |
| Kihagyás után, az „Étkezési cél" sávon | Ha újra megnéznéd ezt a bevezetőt: koppints az Étkezési célra, és a Keret alján ott a Bevezető újra gomb. — Értem |
| Kihagyás utáni buborék neve (képernyőolvasó) | Bevezető |
| Keret, a túra újraindítása | Bevezető újra |
| Tipp 1 — sor-műveletek | Koppints a névre: csere vagy törlés. — Értem |
| Tipp 2 — mentés | Ha gyakran eszed, mentsd el. Legközelebb a mai célra újraszámolva nyílik. — Értem |
| Tipp 3 — mentett tányér | A mentett tányér mindig a mai célra számolódik újra. — Értem |
| Tipp 4 — saját alapanyag | A csomagolás 100 g-ra (nyersen) vonatkozó adatai kellenek: zsír, szénhidrát, fehérje. — Értem |
| Tipp 4, felolvasva | A csomagolás 100 grammra (nyersen) vonatkozó adatai kellenek: zsír, szénhidrát, fehérje. |
| Tipp 5 — ⚠ rögzítés nélkül | Ez a lépés segít a legtöbbet. — Értem |
| Tipp 6 — több rögzítés (az elsődleges feloldó gombon) | Elég, ha egyet feloldasz. Ha az sem segít, oldd fel mindet. — Értem |
| Tipp buborékának neve (képernyőolvasó) | Tipp |
| A böngésző nem enged menteni | Ebben a böngészőben nem tudok adatot menteni. Bezáráskor minden elveszik. |
| Betelt a tárhely (korábban már mentett) | Az utolsó változást nem tudtam elmenteni, mert nincs elég hely. A korábban mentettek megmaradnak; törölj egy régi tányért, vagy szabadíts fel helyet a telefonon. |
| Újabb app-verzió mentett | Egy újabb Ketara-verzió mentett ebben a böngészőben, ezért ez az ablak nem ment. Zárd be, és nyisd meg újra a Ketarát. |
| A mentett adat nem olvasható | A mentett adataidat ez a verzió nem tudja beolvasni, ezért nem írom felül őket. Amit most változtatsz, bezáráskor elveszik. Egy frissítés után nyisd meg újra a Ketarát. |
| Verzió (Keret alja) | Ketara {verzió} ({commit}) · Alapanyaglista: {n}. változat |
| Figyelmeztetés (Keret alja) | A Ketara számol, nem tanácsot ad. Nem helyettesíti a dietetikust. |


**Rövidítések és mértékegységek (PRD 6.1, 2026-11-29).** A makrók rövid alakja **Zs, SzH, F**.
Kiírva „kcal" és „g" — minden makró-érték után ott a „g". Felolvasva a teljes szó,
„kilokalória" és „gramm": a külön felolvasott szövegekben (fent „Felolvasva"), és a ⚠ sorok, a
kalóriasor, a rögzítés oka, a mentés lap ⚠ sora, a túra 3. lépése és a 4. tipp felolvasott
változatában. Az előnézetek („Ha feloldod…") és a listák úgy szólnak, ahogy kiírva állnak.

Minden szöveg tegező, kijelentő, és **megmondja a következő lépést.** Nincs „Hiba
történt", nincs „Érvénytelen".

**Nevek a sablonokban.** Alapanyag- és tányérnév (lehet saját, bármilyen betűvel kezdődő)
nem kap névelőt és ragot: kettőspont után, gondolatjel előtt vagy birtokos szerkezetben
áll („0 g-ra szorult: Olaj.", „Brokkoli cseréje segít."). A {makró} és a {Kategória} zárt
lista, mind mássalhangzóval kezdődik, így az „a" névelő és a rag (fehérjét, zsírhoz)
mindig helyes. A célértékek egy tizedessel jelennek meg, egész számnál tizedes nélkül
(„23,3", „20").

---

## 8. Amit ez a terv még nem old meg

- **Napközbeni eltérés** — ha egy étkezésnél kilépett a sávból, a következőnél ezt nem
  tudja beszámítani. Tudatos: a napkövetés out of scope.
- **A figyelmeztetés végleges szövege** — a fenti mondat helykitöltő, amíg a dietetikus
  át nem nézi (PRD 8.1/2).
- **Adatvesztés** — ha a böngésző adatai törlődnek, vagy a telefon elveszik, a tányérok
  és a saját alapanyagok elvesznek. Vállalt kockázat; export v1-ben nincs (PRD 6.6).
