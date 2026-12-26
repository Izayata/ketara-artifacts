# Ketara — UX-terv v0.20

*Kísérőanyag a PRD v1.10-hez és a Folyamatok és képernyők v0.28-hoz. A viselkedést azok
rögzítik; ez a dokumentum azt írja le, **hogyan érzi és kezeli** a felhasználó.*
*Utolsó frissítés: 2026-12-26 (5., 5.1, 6., 10., 11.: vonalkód, backlog E15). Előtte 2026-11-14 (4.6, 4.7: a gombok helye a panelen, ketara-app PR #10 szerint; 4.6, 4.8, 7.: a mentés helye és a Tányérjaim, PR #11 szerint; 6.: saját alapanyag, PR #12 szerint; 2026-11-15: 2., 8.1: az iOS-tipp minden iOS-böngészőben és az első Kereten is, PR #15 szerint; 2026-11-21: 8.1, 8.3, 8.4: interaktív bevezető és helyi tippek; 2026-11-28: 3., 4.4, 6., 8.1, 11.: a makrók sorrendje kalória, zsír, szénhidrát, fehérje; 2026-11-29: 3., 4.4, 6., 9., 10., 11.: „g" a makró-értékek után, Zs, SzH, F, felolvasott mértékegységek; 2026-12-11: 4.4, 9.: az „Egy étkezésre" blokk soronként egy értékkel; 2026-12-11, E14 kód: 8.3, a 3. lépés kiemelése a mező hibasorával; 8.3: a buborék helye, ha a célelem nem gördíthető, PR #19; 7.: a `+ Új tányér` közönséges gomb, nem tölti ki a képernyő alját, S13.3, PR #20; 2026-12-12: 3., 4.1: a fő képernyő neve „Tányér-kalkulátor" a fejléc fölött, a lapok vissza gombja „‹ Tányér-kalkulátor", S13.4; 2026-12-12: 2., 4.5–4.8, 5., 8.2, 8.3, 11.: a „Kész" helyett „+ Új tányér", S13.5; 2026-12-12: 3., 4.1, 7.: a cél-sáv felül, teljes szélességben a fő képernyőn és a Tányérjaimban, alatta a navigációs sor, S13.6; 2026-12-12: 8.3: a túra 7. lépése és a kihagyás utáni buborék, S13.7)*

A v0.1 három nyitott kérdésére a felhasználó 2026-09-27-én válaszolt; a v0.3 a PRD v1.0
fiókját és nyilvános weboldalát követi (10. fejezet). A v0.4 a PRD v1.1 átnézéséből jövő
változásokat követi: `Kész` gomb a `Mentés így` helyett, egységes „(nyersen)", belépési
kód, hozzájárulás-kapu; és a PR auditját (2026-10-24): navigáció, ⚠ panel, megerősítési
szabály, fiók blokk, `Hozzáadás (3)`. A v0.5 (2026-11-13) a PRD v1.2-t követi: nincs
fiók, belépés, hozzájárulás, süti-sáv és szinkron; minden adat az eszközön marad. A v0.6
(2026-11-13) a tech terv interjújából az iOS-tippet adja hozzá (2. fejezet). A v0.7
(2026-11-13) a Saját alapanyag lapra a rost-emlékeztetőt (6. fejezet). A v0.11
(2026-11-15) az iOS-tippet minden iOS-böngészőre és az első Keretre is kiterjeszti (2., 8.1).
A v0.12 (2026-11-21) az interaktív bevezetőt adja hozzá: vezetett első tányér és helyi tippek
(8.1, 8.3, 8.4; PRD 6.8, backlog E14). A v0.13 (2026-11-28) egy alfa-visszajelzésre a
makrókat mindenhol kalória, zsír, szénhidrát, fehérje sorrendbe teszi, a kalóriasort „(nem
kötelező)"-nek jelöli, és a makrósor elejére a tányér kalóriáját teszi (3., 4.4, 6., 8.1, 11.;
PRD 6.1, backlog S13.1). A v0.14 (2026-11-29) minden látható makró-érték után kiírja a „g"-t,
a rövidítéseket Zs, SzH, F-re cseréli, és a képernyőolvasónak „gramm"-ot és
„kilokalória"-t mond (3., 4.4, 6., 9.; PRD 6.1, backlog S13.2). A v0.15 (2026-12-11) a
Tányérjaim `+ Új tányér` gombját a többi gomb alakjára hozza (7.; backlog S13.3). A v0.16
(2026-12-12) nevet ad a fő képernyőnek, „Tányér-kalkulátor", kis címként a fejléc fölött, és a
lapok vissza gombja ezt mondja a „Vissza" helyett (3., 4.1; backlog S13.4). A v0.17
(2026-12-12) a „Kész" helyére `+ Új tányér`-t tesz, amely kiüríti a tányért (2., 4.5–4.8, 5.,
8.2, 8.3; backlog S13.5). A v0.18 (2026-12-12) a cél-sávot a fő képernyő és a Tányérjaim
tetejére teszi, teljes szélességben, a ⚙-t a jobb szélére; alatta egy sorban a navigáció és a
képernyő félkövér címe, mindkét képernyőn ugyanúgy (3., 4.1, 7.; backlog S13.6). A v0.19
(2026-12-12) a túra végére és a kihagyás után egy buborékot tesz, amely az „Étkezési cél"
sávra mutat: onnan indítható újra (8.3; backlog S13.7).
Kattintható prototípus: `ux/prototipus/ketara-prototipus.html`.

---

## 1. Tervezési elvek

1. **Konyhában, egy kézzel, fél perc alatt.** A telefon a pulton fekszik, a másik kézben
   kés vagy tojás. Nagy célterületek (legalább 48 × 48 px), a fontos gombok a hüvelykujj
   alatt, a képernyő alsó harmadában.
2. **A szám a főszereplő.** Az adag grammja a legnagyobb szöveg a képernyőn. Minden más
   (név, „nyersen", makrók) ehhez képest másodlagos.
3. **A ⚠ nem hiba, hanem munkaállapot.** Nem piros, nem riasztó. Borostyán színű, nyugodt,
   és mindig a következő lépéssel végződik.
4. **Semmi nem mozdul magától, amit nem ő mozdított — de minden mozdulat látszik.** Ha a
   megoldó átír egy grammot, a változás egy pillanatra kiemelődik, hogy lássa, mi mozdult.
5. **Nincs várakozás.** A megoldó kis lineáris programokkal dolgozik (egy tányéron
   legfeljebb 8 alapanyag): a számolás észrevétlen. Nincs pörgő ikon, nincs „Számolás…" gomb.
6. **Öt képernyő.** Minden új igény előbb egy meglévő képernyő állapotaként próbálkozik.

---

## 2. Platform és alapkeret

- **Platformfüggetlen** (a felhasználó döntése). Csak olyan minták, amelyek iOS-en és
  Androidon is természetesek: alsó lapok, numerikus billentyűzet, bal felső vissza-gomb
  (a rendszer-visszalépés mellett). Platformspecifikus minta (iOS-kapcsoló, Android FAB)
  nincs.
- **Böngészőben fut** (weboldal, PRD 2). Telefonon teljes képernyős; a kezdőképernyőre
  tehető, így appként nyílik.
- Álló tájolás, egy oszlop. **Számítógépen ugyanez az oszlop, középre igazítva** (a
  felhasználó döntése); külön asztali elrendezés nincs. Tablet és fekvő nézet v1-ben nincs.
- Csak magyar nyelv, tegező hangnem (PRD 10: több nyelv „dísz").
- Csak világos téma (PRD 10: sötét mód „dísz"). A színek úgy készülnek, hogy később
  sötét változat is kijöhessen belőlük.
- **Nincs fiók, minden az eszközön.** Nincs belépés, nincs szinkron: a megoldó és az
  adatok az eszközön vannak, hálózat nélkül is működik (PRD 6.6). Nincs offline-jelzés,
  mert nincs mihez képest offline lenni.
- **iOS-tipp a kezdőképernyőről** (v0.6, v0.11). iPhone-on és iPaden, **minden olyan
  böngészőben, amely a kezdőképernyőre tud tenni** (Safari, Chrome, Edge, Firefox…; iOS
  16.4 óta mind ugyanazt a Megosztás menüt használja), ha a Ketara nem a kezdőképernyőről
  fut. Alkalmazásba épített böngészőben (Facebook, Instagram, Google app…) **nem**
  jelenik meg, mert onnan nem lehet a kezdőképernyőre tenni. Egy keskeny, semleges színű
  sáv (nem ⚠-szín, nem modális), egy `Értem` gombbal, **a fejléc alatt két helyen**:
  - a **Tányér** tetején;
  - az **első indítás Keretén** a mezők fölött, még gépelés előtt. Ok: a kezdőképernyőről
    nyitott app iOS-en saját, üres tárolóval indul, a böngészőben beírt Keret nem jön át.
    A később megnyitott Kereten nincs.

  Egyszer bezárva mindkét helyről eltűnik, és soha nem jön vissza; bezárás után a fókusz
  a képernyő címére kerül. Ok: a Safari egy hét szünet után törölheti a nem telepített
  oldal adatait (PRD 6.6). Szöveg: Folyamatok 7.
- **Az utolsó tányér megmarad.** Ha a felhasználó bezárja az appot főzés közben, és
  újranyitja, ugyanaz a tányér várja, ugyanazokkal a rögzítésekkel. Ez az **aktuális
  tányér**-t csak egy új tányér törli (PRD 6.6). A mentett tányér ettől függetlenül rögzítés
  nélkül nyílik.

---

## 3. Navigáció

```
            ┌──────────── Tányér (kezdőképernyő) ────────────┐
            │                                                │
   felül: cél-sáv ⚙ ──► Keret      alatta, bal: Tányérjaim ──► Tányérjaim
            │                                                │
   + Alapanyag ──► Alapanyag-választó (alsó lap) ──► Saját alapanyag
   sor koppintás ──► Sor-műveletek (alsó lap) ──► Csere (alsó lap)
```

- **Nincs alsó tabsor.** Két felső szintű cél van (Tányér, Tányérjaim), a Keret ritka.
  A tabsor helyet venne el a ⚠ panel elől, amely a termék fő állapota.
- A **Tányér** mindig a gyökér. A Tányérjaim, a Keret és a Saját alapanyag teljes képernyős
  lap, vissza gombbal; a választó, a sor-műveletek, a csere és a mentés alsó lap.
- **Nevek.** A fő képernyő neve **Tányér-kalkulátor** (a dokumentumokban röviden Tányér). A
  fejléc navigációs sorában félkövér címként áll, a Tányérjaim gomb mellett, ugyanúgy, mint a
  Tányérjaimban a „Tányérjaim" cím a vissza gomb mellett (S13.6; S13.4-ben még kis, halvány sor
  volt a fejléc fölött). A Tányérjaim, a Keret és a Saját alapanyag vissza gombja „‹
  Tányér-kalkulátor", nem „Vissza": alfa-visszajelzés szerint a „Vissza" nem mondta meg, hova
  visz. A képernyőolvasó is ezt a nevet mondja. Ha 320 px-en, 200%-os betűvel nem fér a cím
  mellé, a gomb saját sorba kerül, és tördelődik, nem vágódik le (backlog S13.4).
- **A fejléc két sora (S13.6).** Felül a **cél-sáv** („Étkezési cél", alatta „Zs 45–70 g · SzH
  5–10 g · F 20–25 g"), teljes szélességben, a ⚙ a jobb szélén; koppintásra a Keretet nyitja. A
  ⚙ ikon csak jelzés, hogy a sáv szerkeszthető. Alatta a navigációs sor: a fő képernyőn a
  **Tányérjaim** gomb és a „Tányér-kalkulátor" cím, a Tányérjaimban a „‹ Tányér-kalkulátor" gomb
  és a „Tányérjaim" cím. A két képernyő így egyforma: ugyanott a cél, ugyanott a navigáció és a
  cím. A cél-sáv a Tányérjaimban is a Keretet nyitja, a Tányérjaim helyére: a Keret „‹
  Tányér-kalkulátor" gombja és a `Mentés` így oda visz vissza, ahova a gomb neve mondja, a
  Tányérra (S13.4). A Keret és a Saját alapanyag fejléce nem változik (a Keretben maga a cél
  szerkeszthető, a Saját alapanyagnak nincs köze hozzá). Ha nincs mentett Keret, a cél-sáv nem
  látszik. 320 px-en, 200%-os betűvel a sáv értékei csak a „·" után törnek, a navigációs sor
  elemei egymás alá kerülhetnek, semmi nem vágódik le.

---

## 4. Tányér — a fő képernyő

### 4.1 Zónák, fentről lefelé

| Zóna | Tartalom | Megjegyzés |
|---|---|---|
| Cél-sáv | „Étkezési cél" és a sáv, ⚙ a jobb szélen | teljes szélességben, legfelül (3.) |
| Navigációs sor | Tányérjaim gomb · „Tányér-kalkulátor" cím (félkövér) | Mentett tányérnál alatta: „{Név} — a mai célra újraszámolva." |
| Sorok | alapanyagonként egy sor | görgethető, ha sok |
| + Alapanyag | szöveges gomb a sorok alatt | |
| Makrósor | kcal · Zs · SzH · F · arány, a tényleges értékek, „g"-vel | minden állapotban, lásd 4.4 |
| Eredménypanel | ✓ vagy ⚠, a szöveg és a gombok | a képernyő aljához tapad |

Az eredménypanel **mindig látszik**, a sorok görögnek fölötte. ⚠ esetén a panel magasabb;
ha a sorokkal együtt nem fér ki, a panel belső része görög, a gombsor alul marad.

### 4.2 Egy sor anatómiája

```
┌──────────────────────────────────────────────┐
│ Tojás              137 g (nyersen)      ◯    │
│ fehérjeforrás                                 │
└──────────────────────────────────────────────┘
  név (koppintás → műveletek)   gramm (koppintás → beírás)   rögzítés
```

- **Gramm:** nagy, táblázatos számjegyekkel (a számok nem ugrálnak szélességben), mellette
  ugyanabban a sorban kisebben „(nyersen)": „137 g (nyersen)", a PRD 7 egyetlen formájában.
  A második sorban csak a kategória áll. A „(nyersen)" minden mennyiség mellett ott van: a
  sorokban, az előzetesben, az ok-mondatokban és a listákban is.
- **Rögzítés jelzése — a 📌 / 📍 páros helyett** (a Folyamatok vázlatai is ezt mutatják). A két gombostű-ikon kis méretben alig
  különböztethető meg, és színtévesztő szemmel sem biztos. Helyette:
  - nem rögzített: üres kör-ikon, halványan;
  - rögzített: lakat (🔒), a gramm **félkövér** és akcentusszínű, a második sorban a
    kategória mellett „rögzítve".
  Így a különbség alakban, színben és szövegben is megvan.
- **Az ikon egy koppintás:** a jelenlegi grammot rögzíti, újabb koppintás feloldja.
- **A gramm beírása rögzít.** A számra koppintva numerikus billentyűzet nyílik a soron
  belül; a beírt érték jóváhagyáskor rögzített lesz. „Ennyi tojást akarok" (PRD 9.10) így
  egy mozdulat: koppint, beír, kész.
- **Kiemelés változáskor:** ha újraszámolás után egy gramm megváltozik, a szám háttere
  egy másodpercig halványan felvillan. Nem animálunk számlálót.
- **Alulhatározott állapotban** a gramm helyén „— g" áll (Folyamatok 5.2).
- **0 g-ra szorult sor:** a gramm „0 g", borostyán színű, és az eredménypanel a 0 g
  szöveget mutatja (Folyamatok 7).

### 4.3 Sor-műveletek

- A **névre** koppintva alsó lap: `Rögzítés` / `Feloldás` · `Csere` · `Törlés`.
- **Törlés és csere után visszavonás:** 5 másodperces sáv alul — „Törölve: Brokkoli.
  Visszavonás". Ez fontosabb, mint egy megerősítő kérdés: a konyhában gyakori a
  félrekoppintás, és a visszavonás nem lassítja a szándékos mozdulatot.
- A **Csere** lap a kategória tagjait mutatja két-három oszlopos gombokként, a tányéron már
  lévő alapanyagok nélkül; alul „Másik kategóriából…". Rögzített sor cseréjekor a visszavonás-sáv
  helyett: „A rögzítés lekerült, mert az alapanyag változott." + Visszavonás.
- Húzással törlés nincs: a sor koppintási célpontjai már így is sűrűk.

### 4.4 Makrósor

**A tényleges makróértékek ✓ állapotban is látszanak** (a felhasználó döntése). A
Folyamatok 5.3-as ✓ vázlata ezt még nem mutatja; ez a terv felülírja. A felhasználó négy
éve papíron látja a számait.

Egy tömör sor minden állapotban, a panel fölött; a legkeskenyebb telefonon (320 px) két
sorba tördelődhet (200%-os betűvel cellánként egy sorba is), de csak a cellák között, a
„·" után, sosem előtte és sosem egy cellán belül; vízszintes görgetés nincs:

```
518 kcal · Zs 45,1 g · SzH 8,0 g · F 20,1 g · 2,2 : 1
```

Minden makró-érték után ott a „g" (a felhasználó döntése, 2026-11-29); a rövidítések Zs, SzH,
F. Felolvasva: „Zsír 45,1 gramm" (PRD 6.1). A cél-sáv ugyanígy tördelődik. A Keret „Egy
étkezésre" blokkjában minden érték a saját sorában áll, „·" nélkül („500–600 kcal",
„Zs 45–70 g", „SzH 5–10 g", „F 20–25 g"), hogy 320 px-en, 200%-os betűvel is elférjen.

Elöl a tányér kalóriája (4/4/9, egész kcal), **mindig**, akkor is, ha a Keretben nincs
kcal-sáv (a felhasználó kérése, 2026-11-28); felolvasva „518 kilokalória". Sávon kívüli érték
borostyán színű, mellette ↑ vagy ↓; a kalória csak akkor, ha van kcal-sáv, és a kiírt egész kcal
kívül esik a sáv egészre kerekített határain (a Keret is így mutatja: 566,67 → 567); a ✓
alatti kcal-sor ugyanezt a különbséget mondja (F 5.3). Így nem állhat „567 kcal ↑" egy
567-es tető mellett. Sávjelző csík (pl. hol áll a sávon belül) v1-ben nincs: több helyet
venne el, mint amennyit hoz.

### 4.5 Eredménypanel — ✓

```
✓ Minden érték a sávon belül.
  Kalória: 40 kcal-lal a sáv fölött.        ← csak ha van kcal-sáv és kilóg
[ Tányér mentése ]         [ + Új tányér ]
```

- Zöld pipa, de a panel háttere semleges. A ✓ a nyugalmi állapot, nem ünneplés.
- Gombok: `Tányér mentése` (másodlagos) és `+ Új tányér` (elsődleges). Az `+ Új tányér` a
  korábbi `Kész` helyét és megjelenését kapja, hogy a panel elrendezése ne változzon: a ✓
  után a következő mozdulat jellemzően az új tányér (backlog S13.5).
- Mentett tányérból indulva, ha az összetétel vagy bármelyik gramm eltér: `{Név} frissítése`
  és `Mentés új néven` a `Tányér mentése` helyén. Ha nem tér el: nincs mentés-gomb, csak az
  `+ Új tányér`.

### 4.6 Eredménypanel — ⚠

Olvasási sorrend, ahogy a Folyamatok 5.4 rögzíti, vizuális hierarchiával:

1. **Címsor** (félkövér): „⚠ Fehérje: 6,6 g-mal a sáv fölött." Ha több ⚠ sor van, rögzített
   sorrendben jönnek, mindegyik egyszer (PRD 6.4): arány → a kilógó makrók (grammban nagyobb
   elöl) → 0 g → kerekítés → kcal. Az első a címsor, a többi normál súlyú alatta.
2. **Ok** (normál): „Rögzítve: Tojás 240 g (nyersen). Ez önmagában 30,2 g fehérjét hoz. A sáv
   teteje 25 g."
3. **Előzetes** — keretezett doboz, hogy látszódjon: ez egy *lehetséges* tányér, nem a mostani:
   „Ha feloldod: Tojás — 137 g tojás · 100 g brokkoli · 31 g olaj (nyersen) → minden érték
   a sávon belül."
4. **Gombok:** `Tojás feloldása` (elsődleges) · `+ Alapanyag` · a mentés helye · `+ Új tányér`
   (az utóbbiak szöveges gombok, nem rejtve, de nem is versenyeznek a feloldással). A mentés
   helye ugyanúgy viselkedik, mint ✓ esetén (4.5): új tányérnál `Tányér mentése`;
   megváltozott mentett tányérnál `{Név} frissítése` és `Mentés új néven`; változatlannál
   nincs mentőgomb. A `+ Új tányér` mindig ott van.

- **Hol vannak a gombok** (ketara-app PR #10): csak az elsődleges gomb, a mentés helye és a
  `+ Új tányér` áll fixen a panel alján. A többi lépés (`Rögzítések feloldása`, `+ Alapanyag`,
  `Törlés`) a görgethető szövegrészben jön, az előzetesek után, amelyekhez tartozik. Így nagy
  betűméretnél sem vágódik le egyik gomb sem, és az elsődleges mindig látszik. Olvasási
  sorrend ezért: szöveg → előzetesek → a többi lépés → elsődleges → mentés → `+ Új tányér`.
- Nagy betűméretnél, ha a ⚠ címsor nem fér ki a makrósor alatt, a szövegrész a címsornál
  kezdődik; a makrósor egy görgetéssel feljebb van. ✓ esetén mindig a makrósorral kezdődik.
- **A mentés helye** (ketara-app PR #11): ✓ és ⚠ esetén is fixen a `+ Új tányér` mellett áll,
  amíg a panel elbírja. Hosszú tányérnévnél vagy nagy betűméretnél kis képernyőn a görgethető
  szövegrész végére kerül, így a `+ Új tányér` mindig egészben látszik, legalább 44 px. A döntés
  új tartalomnál, valódi méretváltozásnál és betűméret-váltásnál (átméretezés nélkül is) újra
  megszületik; a fókuszban lévő mentőgomb áthelyezés után is fókuszban marad.

- Az elsődleges gomb mindig az, ami a legközelebb visz a ✓-hoz: rögzítésnél a feloldás,
  rögzítés nélkül, ha egy makró kevés, a `+ {Kategória}` (a választó azon a kategórián
  nyílik), ha sok, a `{Alapanyag} cseréje` (a csere-választó azon a soron), zsákutcánál
  a `+ Alapanyag`.
- A borostyán szín csak a címsoron és a sávon kívüli makrón jelenik meg, nem a teljes
  panelen.

### 4.7 Minden rögzítve

A Folyamatok 5.5 szerint kiértékelés, ✓ vagy ⚠ címsorral. ⚠ esetén a sorok a 4.6
sorrendjében jönnek, alatta „Nincs mit kiszámolni — minden adag rögzítve.", a makrósor
(4.4), az előzetes(ek) („Ha feloldod: …", „Ha feloldod mindet: …"), a feloldó gomb(ok),
végül a mentés helye és a `+ Új tányér`, mint 4.5-ben. A gombok helye a 4.6 szerint: a
`Rögzítések feloldása` az előzetesek után a görgethető részben, az egyedi feloldás fixen
alul.

### 4.8 Mentés

- `Tányér mentése` → alsó lap egy névmezővel, **kitöltött javaslattal**: az alapanyagok
  neve („Tojás, brokkoli, olaj"), kijelölve, így egy koppintással átírható vagy elfogadható.
- Mentés után rövid visszajelzés alul („Mentve: Tojásos vacsora"), és a tányér mentett
  tányérként folytatódik (fejlécben a neve).
- `Tányér mentése` ⚠ állapotban ugyanez a lap, egy sorral a mező fölött: „Fehérje: 6,6 g-mal a
  sáv fölött." Nem kérdez rá újra (PRD 6.4), csak emlékeztet. Ha van 0 g-os sor, az nem
  kerül a tányérba, és a lap kiírja: „Kimarad a tányérból, mert 0 g: Olaj."
- Foglalt névnél a mező alatt: „Már van ilyen nevű tányér.", a mentés addig nem aktív. Üres
  névnél sem aktív. A mező címkéje: „Név"; a lap kitöltött, kijelölt mezővel nyílik.
- `+ Új tányér` (a korábbi `Kész` helyén, backlog S13.5): kiüríti a tányért. Nem mentett
  munkánál előbb ugyanaz a kérdés jön, mint a Tányérjaimban (8.2): „A mostani tányér nincs
  elmentve. Lecseréled?" (Lecserélem / Mégse). Semmit nem jegyez meg: a „legutóbb használt"
  mennyiségeket csak a mentés írja (PRD 6.3). Az 1–2 alapanyagos tányérnál (Folyamatok 5.2)
  is ott van, a „Még egy/két alapanyag kell…" sor alatt, másodlagos gombként (ott nincs
  elsődleges lépés, és nem versenyez a `+ Alapanyag`-gal); üres tányérnál nincs. ⚠ esetén
  (kiértékelésnél is) a panel alján fixen, a korábbi `Kész` megjelenésével.
- **Fókusz:** ahol eddig a `Kész` kapta a fókuszt (mentés és frissítés után, és ha a mentés
  lapja azért zárul, mert a gombja eltűnt), most a `+ Új tányér` kapja. A „Lecseréled?" lap
  nyitásakor a fókusz a lapon van; `Mégse` után vissza a `+ Új tányér`-ra, `Lecserélem` után
  a képernyő címére („Tányér-kalkulátor").

---

## 5. Alapanyag-választó (alsó lap)

- **Több alapanyag egy menetben.** Egy tányérhoz legalább három kell; ha minden választás
  bezárná a lapot, háromszor kellene megnyitni. Ezért a lap nyitva marad, a választott
  tételek pipát kapnak, alul `Hozzáadás (3)`. A tányér
  közben a lap mögött már számol. Ha a tányéron 8 alapanyag van, a többi tétel halvány, és
  egy sor mondja: „Egy tányéron legfeljebb 8 alapanyag lehet."
- **A kereső nem kap automatikusan fókuszt.** A billentyűzet eltakarná a Legutóbb használt
  sort és a kategóriákat, pedig a kategóriákra bontott listában a felhasználó többnyire nem keres,
  hanem választ. Egy koppintás a keresőre elég.
- Legutóbb használt: legfeljebb 8 chip, a mentések alapján (PRD 6.3).
- Kategória koppintásra helyben kinyílik (nem új lap), így a vissza-lépés nem kell.
- A tányéron már lévő alapanyag halványan, pipával látszik; koppintásra nem kerül fel
  kétszer.
- Nincs találat: „Nincs ilyen a listában. Felviszed sajátként?" + gomb, a beírt szöveg
  átkerül a névmezőbe (Folyamatok 6.1).
- ⚠-ból nyitva („Kevés a zsír") a lap a Zsiradék kategóriával kinyitva nyílik, fölötte
  egy sor: „A zsírhoz ezek segítenek a legtöbbet."
- **Márka:** a chipben a név után, kisebb, halványabb betűvel („Vaj · A márka"); a tányér sorában
  a név alatt. Hosszú márkanév tördelődik, nem vágódik le.
- **Vonalkód gomb** a kereső jobb szélén, 48 × 48 px, saját ikonnal, a kereső keretén kívül (a
  fókuszkeret csak a keresőé, S13.8). Ha az eszközön nincs kamera, a gomb nem látszik. A túra
  1. lépésében a keresővel együtt halvány és nem aktív.
- A kereső szöveges billentyűzettel nyílik: a legtöbben nevet írnak, a számsor onnan is elérhető.

### 5.1 Vonalkód beolvasása (alsó lap a választó fölött)

- Csak a gombra indul a kamera, soha nem magától; a hátsó kamera, élő kép, vékony kerettel.
- Találatkor nincs külön „OK": a lap bezárul, a tétel pipát kap, és egy sor megnevezi. Egy
  téves tétel a pipára koppintva lekerül.
- Az üzenetek és a kamera hibája nyugodt szöveg, nem piros, mindig a következő lépéssel (1/3. elv).
  A képernyőolvasó is megkapja őket.
- `Beírom inkább` végig látszik: fényes fólián vagy gyűrött csomagoláson a beolvasás nem megy.
- 320 px-en és 200%-os betűvel a kép kisebb lesz, a gombok maradnak láthatók.

---

## 6. Saját alapanyag

- Numerikus mezők tizedesvesszővel („0,7"), a telefon numerikus billentyűzetével.
- A makrómezők sorrendje: zsír, szénhidrát, fehérje (PRD 6.1).
- A kategória **választógombsor** (6 elem), nem legördülő: egy koppintás, és mind látszik.
  (A Folyamatok 6.2 vázlata is így mutatja.)
- A szénhidrát mező alatt másodlagos szöveggel, mindig látszik: „Ha a csomagoláson külön sorban van a rost, add hozzá a szénhidráthoz."
  (a szénhidrát rosttal együtt értendő, a csomagolás rost nélkül adja meg; PRD 6.5).
- Az ellenőrzés (Zs + SzH + F ≤ 100) a mező alatt jelenik meg, amint teljesül vagy sérül,
  nem csak mentéskor.
- Mentés után az alapanyag rögtön a tányérra kerül, ha a választóból jött, és a Tányérra
  jutsz vissza. Tele tányérnál (8 sor) csak a listába kerül, és egy sor megmondja, miért.
- A mező saját hibája akkor jelenik meg, amikor elhagyod a mezőt; a foglalt név és a 100 g-os
  ellenőrzés gépelés közben. A halvány `Mentés` megnyomása minden hibát megmutat, és az első
  javítandó mezőre visz (mint a Keretnél). Üres makrómező hiba: a 0-t is be kell írni.
- A kiválasztott kategória pipát is kap, nem csak színt (9.).
- `Márka (nem kötelező)` a név alatt; a névvel együtt egyedi.
- `Vonalkód (nem kötelező)` az utolsó mező, számbillentyűzettel; beolvasásból kitöltve érkezik.
- Szerkesztés és törlés: a választóban minden saját alapanyag mellett „…" gomb (ketara-app
  PR #12). `Szerkesztés` → ugyanez a lap, kitöltve. `Törlés`: ha mentett tányér használja,
  előbb a kérdés (8.2); ha nem, kérdés nélkül, visszavonással. A választó mindkét esetben
  bezárul, hogy a visszavonás sávja elérhető legyen.
- Hosszú, egyszavas név (pl. „Kecskesajtkrémsajtos") a chipben és a lapok címében
  elválasztással tördelődik, 320 px-en 200%-os betűvel is.

---

## 7. Tányérjaim

- Fejléc: felül a cél-sáv, mint a fő képernyőn, alatta „‹ Tányér-kalkulátor" és a
  „Tányérjaim" cím (3.; S13.6).
- Lista: név, alatta az alapanyagok. Rendezés: legutóbb használt elöl (nem ábécé: az
  ismétlődő tányérok a tetején lesznek).
- Koppintás → a Tányér megnyílik azzal, újraszámolva. Ha a jelenlegi tányéron van nem
  mentett munka, egy sor: „A mostani tányér nincs elmentve. Lecseréled?" (Lecserélem /
  Mégse).
- „…" menü: `Átnevezés` · `Törlés` (visszavonással: „Törölve: {Név}. Visszavonás"). A „…"
  gomb mindig látszik, hosszú nyomás nincs (ketara-app PR #11). Visszavonás után a fókusz a
  visszaállított tányéron van.
- Üres állapot: a Folyamatok 6.3 szövege.
- `+ Új tányér`: üres Tányér (ugyanaz a figyelmeztetés, ha van nem mentett munka). Közönséges
  teljes szélességű gomb, mint a Keret `Mentés` gombja, közvetlenül a lista vagy az üres
  állapot szövege alatt: csak akkora magas, amekkora a szövegének kell (legalább 50 px), nem
  tölti ki a képernyő alját (S13.3).

---

## 8. Keret és első indítás

### 8.1 Keret

- Első indításkor (ezen az eszközön még nincs keret) a Keret egyetlen képernyőn nyílik, fölötte egy mondat:
  „Írd be a dietetikusod számait. Csak egyszer kell."
- Első indításkor iOS-en, ha nem a kezdőképernyőről fut, a fejléc alatt, a mezők fölött az
  iOS-tipp is látszik (2. fejezet).
- Mezők párban (alsó–felső), numerikus billentyűzettel; a „Tovább" gomb a következő mezőre
  ugrik, így végig lehet menni rajta a papír sorrendjében.
- **Az „Egy étkezésre ez jön ki" blokk élőben frissül** gépelés közben, egy tizedessel
  („23,3"; egész számnál tizedes nélkül). Ez a képernyő
  lényege (Folyamatok 3, H lépés): ő fejből tudja, mennyi jön ki, és itt azonnal látja.
- Első indításnál a gomb felirata: `Ez stimmel, kezdjük`; később: `Mentés`.
- Logikai hiba: a hibás sor alatt, borostyán színnel, mentés tiltva. Gyanús érték: mentéskor
  párbeszéd a Folyamatok 6.4 szövegével, „Igen, így van" / „Javítom".
- A sávok sorrendje: **Kalória, Zsír, Szénhidrát, Fehérje** (PRD 6.1), ahogy a papíron.
- A kalória sor neve „Kalória (nem kötelező)"; a mezői fölött: „Ha a papíron van." Mivel ez
  az első sor, a „nem kötelező" a névben áll, nem csak a súgóban, és a felolvasó is kimondja
  (a sor csoportneve). A két határ mezőneve rövid marad: „Kalória, alsó határ (kcal)".
  320 px-en 200%-os betűvel a név a mezők fölé tördelődhet; vízszintes görgetés nincs.
- A Mentés gomb alatt a figyelmeztetés egy sorban, másodlagos szövegként: „A Ketara
  számol, nem tanácsot ad. Nem helyettesíti a dietetikust."
- Később megnyitott Kereten (nem első indításkor) a figyelmeztetés alatt, a verziósor fölött
  egy szöveges gomb: `Bevezető újra` (8.3). Nem kérdez rá: a félbehagyott tányér a túra alatt
  nem látszik, de érintetlen, és utána ott van. Csak mentett Kerettel aktív: amíg a mezők
  eltérnek a mentettől, vagy amíg egy visszavonás-sáv látszik, halvány és nem koppintható.

### 8.2 Mikor kérdez rá a termék?

- Csak ott, ahol valami nem vonható vissza vagy elveszne: tányérban használt saját
  alapanyag törlése, gyanús Keret-érték, a nem mentett tányér lecserélése („Lecseréled?",
  a Tányérjaimban és a fő képernyő `+ Új tányér` gombjánál is).
  Minden más (sor vagy tányér törlése, csere) visszavonással működik.

---

### 8.3 Vezetett első tányér (túra)

A PRD 6.8 és a Folyamatok 3. szerint. Nem új képernyő: a Tányér és a választó fölötti réteg.

- **Kiemelés:** a képernyő halványan elsötétül (a háttér kb. 60%-os sötét fátyol mögött), csak
  a következő lépés eleme világos, kerek sarkú kerettel kiemelve, és csak az koppintható. A
  többi elem képernyőolvasónak is elérhetetlen (`inert`).
- **Buborék:** semleges háttér (nem ⚠-szín), a célelem fölött vagy alatt, ahol több hely van;
  a célelemet nem takarja. Ha egyik oldalon sincs helye (nyitott billentyűzet a 3. lépésben,
  320 px 200%-os betűvel), a látható terület (`visualViewport`) tetejére dokkol, és a célelem a
  látható részbe gördül. Ha a célelem nem gördíthető (a választó tetején, 320 px, 200%), a buborék
  a nagyobb szabad oldalra kerül, akkora magasan, amekkora ott elfér, és belül görgethető; ha
  egyik oldalon sincs legalább kb. 120 px, a tetejére dokkol (ketara-app PR #19). Tartalma: rövid szöveg, alatta balra a `Kihagyom` (szöveges gomb),
  jobbra, ha a lépés olvasós, a `Tovább` (elsődleges). Cselekvős lépésen (1., 3., 5.) nincs
  `Tovább`: a túra a mozdulatra lép. Az utolsó (7.) lépésen csak a `Kezdjük` van, `Kihagyom`
  nincs.
- **A 7. lépés — hol indítható újra (S13.7):** a 6. lépés (záró szöveg, `Tovább`) után a túra az
  „Étkezési cél" sávot emeli ki (a fejléc teteje), a buborék alatta: a sávra koppintva nyílik a
  Keret, és annak alján a `Bevezető újra`. A sáv itt nem koppintható, csak a `Kezdjük`; a
  mintatányér a `Kezdjük`-re tűnik el. A rendszer-visszalépés ezen a lépésen olyan, mint a
  `Kezdjük` (a szöveget már látta, nem jön újra). Ha a sáv nem látszik (a lap le van görgetve),
  a lap a sávhoz görög.
- **Kihagyás után:** `Kihagyom`-ra (vagy rendszer-visszalépésre) a túra véget ér, a mintatányér
  eltűnik, a felhasználó tányérja visszajön; utána ugyanez a buborék, ugyanazzal a kiemeléssel
  az „Étkezési cél" sávon, de `Értem` gombbal, `Kihagyom` nélkül, és a képernyőolvasó neve csak
  „Bevezető" (lépésszám nélkül). `Értem` vagy rendszer-visszalépés zárja; a fókusz ezután a
  képernyő címére kerül. Ha a túra más okból ér véget (a Keret másik fülről változik), nincs
  buborék. Amíg látszik, tipp nem jön.
- **Lépésszám** csak képernyőolvasónak („Bevezető, 2. lépés a 7-ből"; a rövid túrán 1–4,
  „… a 4-ből"); vizuálisan nincs pontsor, hogy a buborék kicsi maradjon.
- **Fókusz:** lépésváltáskor a buborék szövegére kerül. A rendszer-visszalépés nyitott lapnál
  (csak az 1. lépésben, a választó) a lapot zárja, a már kipipált tételek lekerülnek a
  mintatányérról, és a túra az 1. lépés elejére áll (a `+ Alapanyag`-ra mutat); lap nélkül a
  túrát zárja, mint a `Kihagyom`. `Kihagyom` a választóban: a lap bezárul, és a felhasználó
  tányérja látszik.
- **Az 1. lépés a választóban:** a lap tetején egy „Bevezető" sor mutatja a három tételt,
  hogy ne kelljen kategóriát nyitni vagy görgetni; a kereső és a kategóriák a túra alatt
  halványak. A `Hozzáadás` gomb csak mind a három pipa után (`Hozzáadás (3)`) koppintható.
  Amíg a mintatányér kiválasztása tart, a „Bevezető" sor helyén nincs semmi, és a lap halvány.
- **A 3. lépés** a fehérjeforrás grammjának helyben szerkesztését használja (4.2): a buborék
  megnevezi a beírandó számot. A kiemelt elem csak a gramm-mező; a sor rögzítő ikonja a túra
  alatt nem koppintható, hogy a rögzítés a beírással történjen. A túra akkor lép tovább, ha a
  beírt értékkel (bármekkora is) olyan ⚠ jön, amely a mintatányér (b) feltételét teljesíti
  (Tech 7.6: fehérje-címsor, a rögzített alapanyag egymagában az ok, és nincs arány-, 0 g- vagy
  kerekítés-sor). Ha ✓ marad, a buborék többet kér; ha más ⚠ jön
  (pl. a zsír vezet), a megadott számot kéri újra. A mező saját hibaszövegei (pl. 0 g) a
  szokásos módon jelennek meg: amíg látszik, a kiemelés a mezőt és alatta a hibasort együtt
  fogja körbe, és a buborék ettől a dobozkától tér ki (a sor többi része a túra alatt
  továbbra sem koppintható).
- **Mentés és `+ Új tányér` a túra alatt** nem koppintható: a mintatányér nem kerül sehova.
- **Az iOS-tipp és a „nem tudok menteni" sáv** a túra alatt rejtve, utána a helyükön.
- **Nyitott visszavonás-sáv** („Törölve: … Visszavonás") mellett a túra nem indul el; megvárja,
  amíg a sáv eltűnik, hogy a visszavonás elérhető maradjon, és ha közben egy lap nyitva van, a
  lap bezárását is (Tech 7.6).
- **Mozgás:** a kiemelés 200 ms alatt úszik át a következő elemre; `prefers-reduced-motion`
  mellett ugrik.
- **320 px, 200%-os betű:** a buborék szövege tördelődik, a gombok egymás alá kerülnek;
  vízszintes görgetés nincs.

### 8.4 Helyi tippek

- Egy kis buborék a célelem mellett, kis nyíllal rá. **Nem sötétít, nem modális**, a képernyő
  közben teljesen használható; a gombokat nem takarja. Lapon belüli célelemnél (4. tipp: a
  választó) a buborék a lapon belül jelenik meg, így az `Értem` nyitott lap mellett is
  koppintható (Tech 7.6).
- Egy `Értem` gombbal zárható. Látottnak számít akkor is, ha a felhasználó a célelemet
  használja (pl. a névre koppint az 1. tippnél).
- Egyszerre legfeljebb egy; ha több is esedékes, a PRD 6.8 sorrendjében az első, a következő
  akkor, amikor az előző lezárult, és a helyzete még fennáll vagy újra előjön.
- Képernyőolvasónak „Tipp" nevű régió, mint az iOS-tipp (2.); megjelenéskor nem veszi el a
  fókuszt, csak bejelenti (`aria-live="polite"`), hogy főzés közben ne ugorjon el semmi.
- Szövegek: Folyamatok 7.

## 9. Vizuális irány

- **Hangulat:** nyugodt, papírszerű, a számokra fókuszáló. Nem fitnesz-app (PRD 2: nem a
  konditeremből érkezik), nem gamifikált. Nincs konfetti, sorozat, pontszám.
- **Színek (javaslat):** meleg törtfehér háttér, sötét grafitszöveg; egy akcentus
  (mélyzöld) a rögzítésre és az elsődleges gombra; borostyán a ⚠-re. Piros sehol, mert
  semmi nem „hiba".
- **Betű:** rendszerbetű (SF Pro / Roboto), a grammokhoz táblázatos számjegyek. Méretek:
  gramm 24, név 17, másodlagos 14, makrósor 15 (a Keret „Egy étkezésre" blokkja is,
  soronként egy értékkel, 4.4).
- **Számformátum:** tizedesvessző („6,6 g"), gondolatjel a sávban („5–10"), szóköz a
  kettőspont körül az aránynál („2,2 : 1").
- **Akadálymentesség:** a rendszer betűméretét követi; az állapot soha nem csak színnel
  jelenik meg (ikon + szöveg is); képernyőolvasónak a sor így hangzik: „Tojás, 137 gramm,
  nyersen, rögzítve".
- **Mértékegységek felolvasva** (PRD 6.1, 2026-11-29): kiírva „kcal" és „g", a
  képernyőolvasó „kilokalória"-t és „gramm"-ot mond: a makrósorban, a cél-sávban, az
  „Egy étkezésre" blokkban, a mezők mértékegységében, és a ⚠ sorok, a kalóriasor, a rögzítés
  oka és a mentés lap ⚠ sorának felolvasott változatában („6,6 grammal a sáv fölött"). Az
  előnézetek és a listák („137 g tojás · …") úgy szólnak, ahogy kiírva állnak.

---

## 10. Döntések (2026-09-27 óta)

| Kérdés | Döntés |
|---|---|
| Melyik telefonon fut? | Platformfüggetlen (2. fejezet) |
| Lássa-e a makrókat ✓ állapotban is? | Igen (4.4) |
| Kell-e kattintható prototípus a teszthez? | Igen: `ux/prototipus/ketara-prototipus.html` |
| Hol vannak a fiókbeállítások? (2026-10-08) | ~~A Keret alján~~ — 2026-11-13: nincs fiók (PRD v1.2) |
| Hogy néz ki számítógépen? (2026-10-08) | Ugyanaz az oszlop, középre igazítva (2. fejezet) |
| Kövesse-e a prototípus a v1.1-et? (2026-10-24) | Igen, a PR #4-ben frissítve (11. fejezet) |
| Marad-e fiók, belépés, szinkron? (2026-11-13) | Nem: minden az eszközön (PRD v1.2, 5. és 6.6) |
| Kérje-e iPhone-on a kezdőképernyőre tételt? (2026-11-13) | Igen, egyszeri, bezárható sávval (2. fejezet) |
| Kell-e Rost mező a Saját alapanyagra? (2026-11-13) | Nem, csak egy emlékeztető sor a szénhidrát alatt (6. fejezet) |
| Csak Safariban jelenjen-e meg az iOS-tipp? (2026-11-15) | Nem: minden iOS-böngészőben, kivéve az alkalmazásba építetteket; az első Kereten is (2. és 8.1) |
| Milyen legyen a bevezető? (2026-11-21) | Vezetett első tányér mintatányéron a saját Kerettel, plusz hat egyszeri helyi tipp (8.3, 8.4) |
| Kihagyható-e, újranézhető-e? (2026-11-21) | Minden lépésen `Kihagyom`; újra a Keret aljáról (8.1) |
| Hogy néz ki? (2026-11-21) | A túrán kiemelés sötét fátyollal; a tippek nem takarnak, nem sötétítenek (8.3, 8.4) |
| Milyen sorrendben jönnek a makrók? (2026-11-28) | Kalória, zsír, szénhidrát, fehérje, mindenhol (alfa-visszajelzés; 3., 4.4, 6., 8.1) |
| Hogyan található meg egy csomagolt termék? (2026-12-26) | Beolvasott vagy beírt vonalkóddal is, a választóban (5., 5.1) |
| Hogyan látszik, hogy a kalória nem kötelező? (2026-11-28) | A sor nevében: „Kalória (nem kötelező)"; a súgó marad (8.1) |
| Mutassa-e a makrósor a kalóriát? (2026-11-28) | Igen, elöl, kcal-sáv nélkül is: „kcal · Zs · CH · Fe · arány" (4.4) |
| Mikor jelez a kalória? (2026-11-28, review) | Ha a kiírt egész kcal a sáv kerekített határain kívül esik; a kcal-sor ugyanezt a különbséget mondja (4.4, F 5.3) |
| Kell-e „g" a makró-értékek után? (2026-11-29) | Igen, mindenhol, ahol makró-érték áll: makrósor, cél-sáv, „Egy étkezésre" blokk (4.4) |
| Milyen rövidítés legyen? (2026-11-29) | Zs, SzH, F — a CH és a Fe helyett (4.4) |
| Mit mond a képernyőolvasó a mértékegységre? (2026-11-29) | „kilokalória" és „gramm"; a ⚠ sorokban és a kalóriasorban is, az előnézetekben és listákban nem (9.) |

## 11. A prototípusról

- Egyetlen HTML-fájl, telefonon a böngészőben megnyitva teljes képernyős; asztali gépen
  telefonkeretben jelenik meg.
- **Valódi megoldót futtat** (a PRD 6.3 szabályai: relatív eltérés, döntetlennél a
  korábbi sorok, sávon belül minden szabad sor ≥ 1 g, ⚠ sorrend arány → kilógás → legkevesebb
  0 g → referencia, ±1 g majd ±2 g kerekítés, a kcal a ⚠ ágban nem dönt, feloldás-előzetes),
  így a tesztelő saját kombinációkat is kipróbálhat.
- 2026-10-24-én a v1.1-re frissítve: `Kész` a `Mentés így` helyett, „sok" esetén csere,
  „(nyersen)" a sorokban, ◯/🔒 ikonok, `Hozzáadás (3)`, legfeljebb 8 alapanyag, egy tizedes
  a célban, a kiértékelés címsorral és gombokkal, „Ha feloldod mindet" előzetes, új
  ⚠-szövegek.
- Tartalmaz egy kb. 30 tételes minta-alapanyaglistát (illusztratív tápértékek, nem a
  végleges 40–60 tételes lista) és két mentett mintatányért.
- Az állapotot a böngésző helyben megőrzi; „Prototípus alaphelyzetbe" gomb a
  Tányérjaim alján állítja vissza.
- Nem része: haptika, rendszerértesítések. A fiókrész (Belépés, Hozzájárulás, süti-sáv,
  Fiók blokk) sosem került bele, és a v1.2 óta a termékben sincs. A végfelhasználó a prototípus
  viselkedését 2026-10-08-án elfogadta; a v1.1 változásait (fent) azóta nem látta.
- Az interaktív bevezető (8.3, 8.4) nincs benne; azt az app maga mutatja meg (backlog E14).
- A 2026-11-28-i makró-sorrend (kalória, zsír, szénhidrát, fehérje; „Kalória (nem
  kötelező)"; kcal a makrósor elején, backlog S13.1) sincs benne: a prototípus a régi
  sorrendet mutatja. Az elfogadott v1.1-es állapot marad; a mérvadó az app és ez a terv. A
  2026-11-29-i „g" a makró-értékek után és a Zs, SzH, F rövidítés (backlog S13.2) szintén
  nincs benne. A 2026-12-12-i „Tányér-kalkulátor" cím és vissza gomb (backlog S13.4) sincs
  benne: a prototípusban nincs cím, és a lapokon „Vissza" áll. A „Kész" helyetti `+ Új
  tányér` (backlog S13.5) sincs benne, és a felül álló cél-sáv (backlog S13.6) meg a
  vonalkód (backlog E15) sem.
