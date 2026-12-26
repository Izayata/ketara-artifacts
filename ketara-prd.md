# Ketara — PRD v1.10

*Élő dokumentum. Helyben frissül, ahogy a döntések megszületnek.*
*Kísérőanyag: `ketara-folyamatok-kepernyok.md` — folyamatok, képernyők, szövegek.*
*Tech terv: `ketara-tech-terv.md`.*
*Utolsó frissítés: 2026-12-26 (4., 5., 6.2, 6.5, 6.6, 7., 10., 11.: vonalkód — beolvasás kamerával és keresés beírt számmal; csomagolt termékek a listában; backlog E15). Előtte 2026-12-12 (6.8, 7.: a bevezető végén, és kihagyáskor is, egy buborék megmutatja, hol indítható újra; backlog S13.7). Előtte 2026-12-12 (4., 6.2, 6.3, 6.4, 6.5, 6.6, 6.8, 7., 11.: a „Kész" gomb helyett „+ Új tányér" a fő képernyőn; a „legutóbb használt" csak mentésre frissül; backlog S13.5). Előtte 2026-11-29 (6.1, 6.3, 6.4, 7.: mértékegységek — kiírva „kcal" és „g" minden makró-érték után, felolvasva „kilokalória" és „gramm"; rövidítések Zs, SzH, F). Előtte 2026-11-28 (1., 4., 6.1, 6.4, 7.: a makrók sorrendje kalória, zsír, szénhidrát, fehérje; a kalória „nem kötelező” jelölése — alfa-visszajelzés). Előtte 2026-11-21 (4/15, 6.6, 6.8, 7., 9.12: interaktív bevezető — vezetett első tányér és helyi tippek)*

---

## 1. Probléma

Egy ember dietetikustól kapott, írásos szabály szerint étkezik — **ketogén étrendet**.
A papír megadja a napi
kcal-sávot (ha van), zsír-, szénhidrát- és fehérjesávot, az étkezések számát,
valamint az étkezésenkénti zsír–fehérje arányt. A szabály **négy éve változatlan**.

A papír azonban nem mondja meg, **hány grammot vegyen abból, ami éppen előtte van.**
Ezt minden étkezés előtt ki kell számolni — ma papíron, kézzel, **étkezésenként
10–15 percben**. Négy éve, naponta többször.

A 10–15 perc nem szorzásból jön: egy szorzás húsz másodperc. Az idő nagy része
**keresés** — kombinációk próbálgatása, amíg a tányér belefér a sávba. A termék valódi
munkája tehát a keresés, nem a számolás.

## 2. Felhasználó

**Elsődleges:** felnőtt, aki négy éve követi ugyanazt a dietetikusi szabályt, otthon főz,
szűk és ismétlődő alapanyagkörből, és minden étkezés előtt papíron számol.
Nem sportoló, nem fitneszes, nem a konditeremből érkezik.

**Másodlagos:** v1-ben nincs. Szándékosan.

**Elérés:** a Ketara **böngészőben futó weboldal**, **ingyenes** és **magyar nyelvű**.
Nincs fiók, nincs belépés, nincs szerver: minden adat azon az eszközön marad, amelyen a
felhasználó beírta. A termék a fenti elsődleges felhasználóra készül: egy ember, egy
telefon, a saját dietetikusi papírjával.

**Kifejezetten nem:** a makrót követő testépítő; az edző és a rábízott kliensek; aki
étrendet *kap* kész grammokkal (annak nincs mit számolni).

## 3. Ígéret

> Megmondja, hány grammot vegyél az előtted lévő alapanyagokból, hogy a dietetikusod
> sávján belül maradj — 10–15 perc keresgélés helyett fél perc alatt.

## 4. Scope — v1

1. **Keret beállítása** — egyszeri művelet: opcionális kcal-sáv, napi zsír-,
   szénhidrát- és fehérjesáv (alsó és felső határ), a **napi étkezések száma**, valamint az
   étkezésenkénti zsír–fehérje arány. A keret ritkán változik. A Keret képernyő
   szerkeszthető, de a termék nem kínálja ismétlődő feladatként.
2. **Alapanyaglista** — v1-ben kb. 150 kézzel gondozott, keto-súlypontú alapanyag (kb. 80 alap és kb. 70 csomagolt), 100 g-ra vetített
   tápértékkel, **nyers súlyra**. A tápértékek forrása az **USDA FoodData Central**
   (közkincs, nyers értékek); a neveket magyarra fordítjuk. A szénhidrát **rosttal együtt**
   értendő (az USDA „by difference” értéke), mert az orvos így számol. Összetétele **keto-súlypontú**: zsiradékok, húsok,
   tojás, sajtok, alacsony szénhidráttartalmú zöldségek; a gabonaköret és a gyümölcs
   kategória is megmarad. Kevés tétel, szűk kör — ez könnyíti az összeállítást. Nem
   korlátozódik magyar alapanyagokra: a lista alapanyag szerint épül, nem konyha szerint.
   **Csomagolt termékek** is lehetnek benne (E15): minden vonalkódos termék **saját sort** kap, a
   saját címkéje értékeivel, ahogy a terméket árulják. A név közös lehet („Vaj"), a **márka**
   külön mező, és a név mellett látszik; a név és a márka együtt egyedi. Ugyanannak a terméknek a különböző kiszerelései egy sorban vannak, több
   vonalkóddal. A vonalkód nélküli alapanyag (pl. tojás) név szerint kereshető. A címke szénhidrátjához a rostot hozzáadjuk;
   ahol a címkén nincs rost, ott 0-nak számít, külön jelzés nélkül.
   Minden sor a hat **kategória** egyikébe tartozik (6.3), és opcionálisan egyedi
   (gondozói) alapérték-felülírást kaphat. Ezt a lista gondozója állítja be, a
   felhasználó nem.
3. **Saját alapanyag felvitele, szerkesztése, törlése** — név + **kategória** + 100 g
   tápérték, nyers súlyra. A kategória kötelező: ebből jön az alapérték. A gondozott lista
   biztosan hiányos lesz.
4. **Tányér összeállítása** — legalább 3 alapanyag kiválasztása.
5. **Rögzítés** — egy vagy több alapanyag grammjának fixálása. A megoldó a maradékot
   számolja ki köré.
6. **Alapanyag cseréje** — egy sor lecserélése másikra, azonos kategórián belül
   („nincs brokkoli, van zöldbab"). Önálló mozdulat, nem törlés+hozzáadás. (A csere-
   választó „Másik kategóriából…" lehetősége viszont törlés + hozzáadás, 6.2b.)
7. **Megoldás** — a sávon belüli megoldások közül a **referenciatányérhoz legközelebbi**
   (relatív eltérésben mérve, 6.3), egész grammra kerekítve.
8. **Két kimeneti állapot** — sávon belül, illetve legközelebbi elérhető + a kilógás
   mértéke + a helyreállítás útja.
9. **Új tányér** — a fő képernyőről bármikor üres tányérral kezdhet újra; a nem mentett
   tányér előtt rákérdez. Nem jegyez meg semmit (6.5).
10. **Tányér mentése** egyedi néven, a grammokkal együtt; átnevezése és törlése.
11. **Mentett tányér előhívása** és újraszámolása.
12. **Tányér frissítése** — mentett tányérból indulva a horgony felülírható az új
    összetétellel és grammokkal, egy gombbal.
13. **Tárolás az eszközön** — a keret, a saját alapanyagok, a tányérok és a „legutóbb
    használt" mennyiségek az eszközön maradnak (6.6). Hálózat nélkül is működik.
14. **Egészségügyi figyelmeztetés** — a Ketara számol, nem tanácsot ad (6.7).
15. **Interaktív bevezető** — a Keret után egy mintatányéron végigvezet a lényegen
    (választó, grammok, rögzítés, ⚠, feloldás), a ritkább funkciókról pedig az első
    alkalomkor egy-egy tipp szól (6.8).
16. **Vonalkód** — az alapanyag a választóban a telefon kamerájával beolvasott vagy a keresőbe
    beírt vonalkóddal is megtalálható (6.2). Hálózat nélkül is működik.

## 5. Out of scope — és miért

| Kimarad | Miért |
|---|---|
| Napi naplózás, étkezésnyilvántartás | Étkezésenként dolgozunk. A napkövetés külön termék, és ott a KalóriaBázis 150 000 tétellel és félmillió felhasználóval van jelen. |
| Open Food Facts vagy más külső termékadatbázis | A vonalkód (4/16) csak a gondozott listában és a saját alapanyagok közt keres. A külső keresés hálózatot kérne, és a beolvasott kód elhagyná az eszközt (6.6). Az OFF adatait önkéntesek viszik fel, pontosságra nincs garancia — dietetikusi sávnál ez érzékeny. |
| Célkalkulátor (BMR/TDEE) | A számokat a dietetikus adja. Fél terméknyi munka megspórolva. |
| Edző / kliens szerepek, közös vagy megosztott használat | Másik termék. Egy eszköz, egy ember. |
| Fiók, belépés, szinkron, szerver, adatbázis | A termék iránti igény még nincs igazolva; a háttérrendszer építése és üzemeltetése ennek kockázatos és drága előfeltétele. Az adat az eszközön marad (6.6). Ha az igény igazolódik, újra napirendre kerül. |
| Webanalitika, használati mérés | Nincs szerver, ahova küldeni lehetne, és süti-hozzájárulást sem kell kérni. A feltételezéseket felhasználói teszt méri (9.). |
| Adatok exportja, mentési fájl | Dísz (10.). Az adat elvesztésének kockázata vállalt (6.6). |
| Főtt–nyers súlyátváltás, receptek | **Véglegesen kimarad**, nem csak v1-ből: minden számolás nyers alapanyaggal történik. |
| Mikrotápanyagok, rost, só, vitaminok | A papíron nincsenek. |
| Fizetés, előfizetés | A termék ingyenes. |
| Alkalmazásbolti (iOS / Android) kiadás | Böngészőből fut, nincs mit telepíteni. |
| Más nyelvek | Indulásnál csak magyar; a szövegek később fordíthatók (10. Dísz). |

## 6. Viselkedés

### 6.1 Keret beállítása
**A felhasználó:** beírja a napi sávokat, az étkezések számát és az étkezésenkénti
zsír–fehérje arányt.
**A termék:** eltárolja, és kiszámolja az **étkezési célt**. Nem kérdezi újra.

**Szabályok:**
- Étkezési cél = napi sáv ÷ étkezések száma, mindkét határra. A kijelzés egy
  tizedesjegyű (70 ÷ 3 → „23,3"; egész számnál tizedes nélkül, „20"); a megoldó a pontos
  értékkel számol.
- Minden makróhoz alsó és felső határ tartozik — a szénhidráthoz is: a papíron a
  szénhidrát is tartományként szerepel, így az alullövés is ⚠.
- **Sorrend:** a Keret sávjai és a makrók mindenhol, ahol felsorolva látszanak (Keret, az
  étkezésenkénti blokk, a Tányér cél-sávja és makrósora, a Saját alapanyag mezői, a szövegek),
  ebben a sorrendben jönnek: **kalória** (ahol van), **zsír, szénhidrát, fehérje**. Ez a
  felhasználó papírjának és megszokásának sorrendje (alfa-visszajelzés, 2026-11-28). A
  megoldó belső sorrendje (pl. egyenlő kilógásnál melyik makró az ok, 6.4) ettől független.
  A Tányér makrósora a tányér **kalóriáját is** mutatja, elöl (4/4/9-cel, egész kcal-ra),
  akkor is, ha a Keretben nincs kcal-sáv: „kcal · Zs · SzH · F · arány" (UX 4.4).
- **Rövidítések és mértékegységek** (a felhasználó döntései, 2026-11-29): ahol a makró rövid
  alakja áll, ott **Zs** (zsír), **SzH** (szénhidrát), **F** (fehérje). Kiírva **„kcal"** és
  **„g"**: minden látható makró-érték után ott a „g" (makrósor „Zs 45,1 g", cél-sáv és az
  étkezésenkénti blokk „Zs 45–70 g"), a kalória után a „kcal". **Felolvasva** (képernyőolvasó)
  a teljes szó: „kilokalória" és „gramm" — a külön felolvasott szövegekben (makrósor, cél-sáv,
  étkezésenkénti blokk, a mezők mértékegysége), és a ⚠ sorokban, a kalóriasorban, a
  rögzítés okában („6,6 grammal a sáv fölött"). Az előnézetek és a listák („137 g tojás · …")
  úgy szólnak, ahogy kiírva állnak (UX 9.).
- A kcal-sáv **opcionális**, és a Keret ezt a sor nevében mondja: „Kalória (nem kötelező)"
  (UX 8.1); a felhasználó tudja, szerepel-e a papíron. Ha megadja, **puha
  feltétel** (fehérje és szénhidrát 4 kcal/g, zsír 9 kcal/g): a megoldó a sávon belüli megoldások
  közül azt keresi, amelyik kcal-ban is belefér. Ha ilyen nincs, a makrók szerinti legjobb
  megoldást adja; az eredmény **✓ marad**, alatta egy sor kcal-megjegyzéssel. Ha nem adja
  meg, az ellenőrzés elmarad.
- Az étkezések számát a felhasználó adja meg a Keretben; a terméknek nem kell előre
  tudnia.
- Minden étkezés célja ugyanaz: a napi sáv egyenletesen oszlik el, és a zsír–fehérje
  arány is minden étkezésre azonos. Az app soha nem kérdezi, hányadik étkezés jön.
  Étkezésválasztó képernyő nincs.
- A zsír–fehérje arány minimumát ({min}) a felhasználó adja meg a Keretben; **alapértéke
  2 : 1** (a jelenlegi papíron legalább 2 g zsír / 1 g fehérje). Minden szabály és szöveg a
  megadott értékkel számol, nem beégetett 2-vel.
- Az arány **kemény alsó korlát**: sávon belüli megoldás csak az, ahol a zsír legalább a
  fehérje {min}-szerese. Több zsír megengedett, a zsírsáv tetejéig. Ha az arány nem
  teljesül, az ⚠.
- **Keret-ellenőrzés mentéskor**, két szinten:
  - *Logikai hiba* (mindig): alsó határ nagyobb a felsőnél, vagy a zsírsáv teteje kisebb,
    mint {min} × a fehérjesáv alja — ilyenkor egyetlen tányér sem lehet sávon belül. A
    termék megnevezi a hibás sort, és nem menti el.
  - *Gyanús érték* (visszakérdez, igen után elfogadja): a napi kcal-sáv felső határa 1200
    alatt (csak ha van kcal-sáv), a napi fehérjesáv felső határa 50 g alatt, vagy bármely
    sáv szélessége (felső − alsó) kisebb a felső határa 10%-ánál. **Ezek
    helykitöltő számok**, konfigurációs értékként tárolva; a dietetikus megerősíti vagy
    lecseréli őket az indulás előtt, alkalmazásfrissítés nélkül.

### 6.2 Tányér összeállítása
**A felhasználó:** kiválaszt legalább 3 alapanyagot. Bármelyikhez megadhat rögzített
grammot.
**A termék:** minden változtatás után újraszámol.
**Szabály:** 3 alapanyag alatt nem számolunk — három makrósávhoz jellemzően három
mozgó mennyiség kell. A rögzített alapanyagok mégis beleszámítanak a háromba (a
felhasználó döntése, 2026-09-27): ha a rögzítések miatt kevés mennyiség mozdulhat, és
így nincs sávon belüli tányér, azt a ⚠ kezeli.
Ha minden alapanyag rögzített, a termék nem old meg, csak kiértékel: megmondja, hol tart
a sávokhoz képest. A kiértékelés is ✓ vagy ⚠ címsort kap, és ugyanúgy ott van alatta a
mentés helye és a `+ Új tányér` (6.5).
**Felső korlát:** egy tányéron legfeljebb **8 alapanyag** lehet. A választó a nyolcadik
után nem enged többet: *„Egy tányéron legfeljebb 8 alapanyag lehet."*

**Márka (E15).** Ahol az alapanyag listában vagy sorban áll (választó, csere, a tányér sora), a
márka kisebb betűvel a név mellett vagy alatt látszik. A kereső a márkát is nézi. Mondatokban csak a
név áll („31 g vajat"); ha a tányéron két azonos nevű alapanyag van, a márka zárójelben
odakerül, hogy ne lehessen összekeverni őket.

**Vonalkód (E15).** A választó keresője mellett egy gomb a kamerát nyitja; a vonalkód a keresőbe
be is írható.
- **Hol keres:** a gondozott lista nem kivezetett soraiban és a saját alapanyagokban. Ha mindkettőben
  megvan, beolvasásnál a saját nyer (a felhasználó azt vitte fel tudatosan); a beírt keresés mindkettőt mutatja.
- **Találat beolvasásnál:** az alapanyag felkerül a tányérra, mintha a felhasználó koppintott
  volna rá. Ha már rajta van, vagy a tányér tele van, a termék ezt mondja meg.
- **Nincs találat:** a termék felajánlja, hogy a felhasználó sajátként vigye fel; a vonalkód már
  ki van töltve, a tápértéket a csomagolásról írja be. A következő beolvasás már megtalálja.
- **Milyen kód:** a boltok 8 és 13 jegyű kódja (EAN-8, EAN-13), és a 12 jegyű amerikai (UPC-A),
  amely elé 0 kerül. Az utolsó számjegy ellenőrző szám: az elírást ez fogja meg.
- **Kimért áru:** a 02-vel és 20–29-cel kezdődő 13 jegyű kódot a bolt adja, és gyakran a súly is
  benne van, ezért nem azonosítja a terméket. Ezt a termék megmondja, és név szerinti keresést kér.
- **A kamera képe nem hagyja el az eszközt,** és nem tárolódik. Ha nincs kamera vagy nincs
  engedély, a beírás ugyanazt tudja.

### 6.2b Alapanyag cseréje
**A felhasználó:** egy soron a cserét választja.
**A termék:** felkínálja ugyanannak a kategóriának a tagjait (a tányéron már szereplő
alapanyagok nélkül), majd helyben lecseréli és újraszámol.
**Szabály:** a csere **leveszi a rögzítést** az adott sorról. 180 g brokkolit rögzíteni nem
ugyanaz, mint 180 g zöldbabot. Az új alapanyag referenciája a saját legutóbbi használata,
ennek hiányában az egyedi felülírása, végül a kategória alapértéke (6.3).

**Másik kategóriából…** A csere-választó alján. Ez nem csere: a sor törlődik (a
rögzítésével együtt), és a választó minden kategóriával megnyílik. Az új alapanyag a saját
referenciájáról indul, nem a régi grammjáról.

### 6.3 A megoldó választási szabálya
**A szabály:** a sávon belüli megoldások közül azt választja, amelyik a
**referenciatányérhoz** legközelebb esik.

**A távolság mértéke: relatív eltérés.** Minden nem rögzített alapanyagra
|adag − referencia| ÷ referencia, és ezek **összege** (nem négyzetösszege). Így 3 g
változás 30 g olajon ugyanannyit számít, mint 20 g változás 200 g tojáson, és jellemzően
csak egy-két alapanyag mozdul, a többi a megszokott mennyiségén marad. Ez lineáris
program: gyors, pontos, és ugyanarra a bemenetre mindig ugyanazt adja.

**Döntetlen:** ha több megoldás egyformán közel van, az a győztes, amelyikben a **korábban
felvett** sorok maradnak közelebb a referenciához (a tányér sorrendje szerint, az első sor
előre). Így az eredmény nem a számolás belső sorrendjén múlik, és a mentett tányér nem tér
el ok nélkül.

**Megengedett mennyiségek.** Sávon belüli megoldásnak csak az számít, ahol minden nem
rögzített alapanyag **legalább 1 g**. 0 g csak a ⚠ ágban jelenhet meg, ha másképp nem
közelíthető a sáv. A ⚠ ágban is minden nem rögzített alapanyag **vagy 0 g, vagy legalább
1 g**. Ehhez a megoldó a 0 g-ra tett sorok halmazait a legkevesebbtől kezdve sorra veszi,
halmazonként egy **kis lineáris programmal** (legfeljebb 8 sornál ez is észrevétlen).

**Ha nincs sávon belüli megoldás** (⚠), a megoldó ebben a sorrendben dönt:
1. a zsír–fehérje arány minimuma — kemény feltétel, amíg teljesíthető; ha nem
   teljesíthető, a **hiányzó zsír grammban** ({min} × fehérje − zsír) a lehető legkisebb;
2. a sávokból való **teljes kilógás grammban** a lehető legkisebb (szénhidrát, fehérje,
   zsír kilógásának összege);
3. a lehető **legkevesebb 0 g-ra szoruló** alapanyag;
4. ezek közül a referenciához legközelebbi (relatív eltérés, mint fent).

A kcal-sáv a ⚠ ágban nem dönt: ha a kcal is kilóg, az csak a megjegyzés-sorban jelenik
meg (6.1).

A referencia forrása, ebben a sorrendben:
1. ha mentett tányérból indult: a **tányérban tárolt** mennyiség — a tányér egy megőrzött
   **összetétel** (mely alapanyagok, hány grammal), és ez az egyetlen dolog, amit hordoz.
   A referencia a tárolt **abszolút** gramm: ha a felhasználó egy alapanyagot a tárolttól
   eltérő grammra rögzít, a többi alapanyag referenciája nem skálázódik vele. Tárolt gramm
   soha nem 0, mert 0 g-os sor nem kerül tányérba (6.5);
2. egyébként amennyit a felhasználó **legutóbb** használt ebből az alapanyagból. A
   „legutóbb használt" **csak mentésre** frissül (Tányér mentése, {Név} frissítése, Mentés
   új néven); a sima újraszámolás és az új tányér nem írja felül, így a referencia nem
   sodródik, és a próbálgatás sem íródik be (a felhasználó döntése, 2026-12-12). Ára: aki
   soha nem ment, annál a referencia mindig az alapérték marad (3.), a megoldó nem tanul a
   mennyiségeiből; a 2. tipp (6.8) ezért kínálja fel a mentést.
   0 g-os sor nem írja felül a „legutóbb használt" értéket;
3. ha nincs ilyen, az alapanyag **egyedi felülírása**, végül a **kategória alapértéke**.

**Kategóriák** (zárt lista, hat darab; minden alapanyag pontosan egybe tartozik, és a csere
ezen belül működik): fehérjeforrás (hús, hal, tojás) · gabonaköret · zöldség · zsiradék
(olajok, vaj, zsír, olajos magvak, diófélék) · gyümölcs · tejtermék (sajtok, túró, tejföl,
tejszín).

**Kategória-alapértékek** (kiinduló számok a keto sávhoz, a lista összeállításakor
véglegesítendők): fehérjeforrás 100 g · gabonaköret 10 g nyersen · zöldség 100 g ·
zsiradék 30 g · gyümölcs 50 g · tejtermék 50 g. Ahol a kategória alapértéke nyilvánvalóan
rossz (saláta 100 g helyett 50 g), az alapanyag **egyedi felülírást** kap.

Az alapérték csak horgony: az első mentés után a felhasználó saját mennyisége
veszi át a helyét. Ezért elég, ha irányban jó.

**Kerekítés:** a megoldó törtgrammal számol, a kiírás egész gramm. A **kiírt, kerekített
tányér** a mérvadó: erre számolja a makrókat és a ✓/⚠ állapotot. Ha a kerekítés kiléptetne
egy sávból vagy az arányból, a megoldó a szomszédos egész grammok (±1 g) kombinációi közül
a legjobbat választja, ugyanazzal a sorrenddel, mint fent. Ha ezek között nincs sávon
belüli, ±2 g-ig keres; ha így sincs, az eredmény ⚠ a fenti sorrend szerint, és a szöveg a
kerekítést nevezi meg okként. A makróértékek és a kilógás **egy
tizedesjeggyel** jelennek meg („6,6 g"), az arány is („2,2 : 1"). Kilógás soha nem
látszik „0,0 g"-nak: a legkisebb kiírt kilógás 0,1 g.

### 6.4 A két kimenet

Példa (illusztratív számok, nem a valós keret). Keret egy étkezésre:
**zsír 45–70 g · szénhidrát 5–10 g · fehérje 20–25 g · zsír ≥ 2 × fehérje.**
Tápértékek 100 g-ban, nyersen: tojás Zs 10 g · SzH 0,7 g · F 12,6 g · brokkoli Zs 0,4 g ·
SzH 7 g · F 2,8 g · olaj Zs 100 g. Alapanyagok: tojás (fehérjeforrás), brokkoli (zöldség), olaj
(zsiradék). Nincs előzmény, a referencia a kategória-alapérték: **100 g tojás · 100 g
brokkoli · 30 g olaj**.

**Sávon belül** (518 kcal · Zs 45,1 g · SzH 8,0 g · F 20,1 g · arány 2,2 : 1). Csak a tojás
mozdul érdemben (+37 %), a brokkoli marad, az olaj +1 g:
```
✓  137 g tojás · 100 g brokkoli · 31 g olaj (nyersen)
   Minden érték a sávon belül.
   [ Tányér mentése ]         [ + Új tányér ]
```

**Legközelebbi elérhető** — a felhasználó rögzítette a tojást 240 g-ra. Eredmény: 715 kcal ·
Zs 63,2 g · SzH 5,0 g · F 31,6 g · arány 2,0 : 1. A megoldó először a kilógást csökkenti: a
brokkolit addig viszi le, amíg a szénhidrátsáv alja engedi (48 g), az olajat annyira emeli,
amennyit az arány kér (39 g):
```
⚠  240 g tojás 🔒 · 48 g brokkoli · 39 g olaj (nyersen)
   Fehérje: 6,6 g-mal a sáv fölött.
   Rögzítve: Tojás 240 g (nyersen). Ez önmagában 30,2 g fehérjét hoz; a sáv teteje 25 g.

   Ha feloldod: Tojás
   137 g tojás · 100 g brokkoli · 31 g olaj (nyersen) → minden érték a sávon belül.

   [ Tojás feloldása ]        [ + Alapanyag ]
   [ Tányér mentése ]         [ + Új tányér ]
```

**Szabályok a ⚠ állapotra:**
- Mindig megnevezi, **melyik makró, mennyivel, melyik irányba** csúszik ki. Ha az arány
  sérül, azt is: „Zsír–fehérje arány: 1,5 : 1, a minimum {min} : 1."
- **A ⚠ sorainak rögzített sorrendje**, mindegyik legfeljebb egyszer: arány → a kilógó
  makrók, a grammban nagyobb eltérés elöl → 0 g-ra szorult sor → kerekítés → kcal. Az első
  sor a címsor. Utána jön az ok (pl. a rögzítés), az előzetes, végül a gombok.
- Ha a kilógás oka egy rögzítés, ezt kimondja. A felhasználó különben a rossz elemet
  próbálja javítani.
- A feloldó gomb **megnevezi az alapanyagot** („Tojás feloldása"), nem generikus.
- **Több rögzítésnél** a megoldó egyenként kipróbálja minden rögzítés feloldását (rögzítésenként
  egy kis futás). Azt az egyet ajánlja fel, amelyiknek a feloldása sávba hoz; ha több is,
  amelyik a referenciához közelebbi tányért ad; ha egyik sem, amelyiknek az eredménye a 6.3
  ⚠-sorrendje szerint a legjobb (előbb az arány, aztán a kilógás grammban). A „Rögzítések feloldása" gomb csak akkor jelenik meg mellette, ha **egyetlen
  feloldás sem** hoz sávba. Ez **minden** rögzítést felold, és az eredményét ugyanígy előre
  mutatja.
- A feloldás **eredményét előre mutatja**, kattintás előtt — akkor is, ha a feloldás sem
  oldja meg. A termék akkor jó, ha megmondja, melyik lépés vezet valahova.
- A feloldás nem törli az alapanyagot: csak visszaadja a grammját a megoldónak.
- Ha nincs rögzítés, a feloldó gomb nem létezik. Helyette a helyreállítás iránya számít,
  ebben a sorrendben:
  - ha az **arány** sérül: zsiradék hozzáadását javasolja (a választó a Zsiradékon nyílik);
  - különben a **grammban legnagyobb eltérés** dönti el az irányt, akkor is, ha egy másik
    makró az ellenkező irányba csúszik ki;
  - ha az a makró **kevés**: a termék azt a kategóriát nevezi meg, amelynek **mintaalapanyaga**
    hozzáadva (próbafuttatásban) a legjobban csökkenti a kilógást, és a hozzáadás gomb azon
    a kategórián nyitja meg a választót. Kategóriánként egy mintaalapanyag van, a gondozó
    jelöli ki; így hat próbafutás elég, a teljes listát nem kell végigpróbálni;
  - ha az a makró **sok**: azt a nem rögzített alapanyagot nevezi meg, amely a legtöbbet
    adja belőle, és kategórián belüli cserét javasol, a csere-választót azon a soron nyitva;
  - ha egyik kategória mintaalapanyaga sem csökkenti a kilógást: a zsákutca szövege (7.).
- A termék egyszer, világosan megmondja a kilógást, és nem kérdez rá kétszer: a felhasználó
  dönti el, mit eszik meg. A mentés helye és a `+ Új tányér` ⚠ esetén is ott van.
- Ha a ⚠ oka a kerekítés (6.3), a szöveg ezt mondja ki.

### 6.5 Mentés
**Saját alapanyag:** név + kategória + 100 g tápérték, nyers súlyra. A szénhidrát itt is
rosttal együtt értendő; mivel a magyar csomagolás rost nélkül adja meg, a szénhidrát mező
alatt egy sor emlékeztet, hogy a külön feltüntetett rostot adja hozzá. Márkája és vonalkódja is lehet
(egyik sem kötelező; vonalkódból egy, 6.2). A név a márkával együtt egyedi. Bekerül a listába, név és vonalkód szerint kereshető.
Szerkeszthető (név, márka, kategória, tápérték, vonalkód) és törölhető. Ha a törölt alapanyag
mentett tányérokban szerepel, a megerősítő kérdés felsorolja őket; törléskor a sor kikerül
belőlük. Az így üressé váló tányér törlődik; a 3-nál kevesebb sorral maradó tányér megmarad,
és hiányos állapotban nyílik (a hiányzó alapanyagokat kéri).

**Új tányér** (a korábbi „Kész" helyén, a felhasználó döntése, 2026-12-12): a fő
képernyőn, amint van legalább egy alapanyag, ✓ és ⚠ esetén is. Kiüríti az aktuális tányért,
hogy bármikor újat lehessen kezdeni. Ha a tányéron nem mentett munka van, előbb ugyanaz a
kérdés jön, mint a Tányérjaimban: *„A mostani tányér nincs elmentve. Lecseréled?"*
(Lecserélem / Mégse). **Nem jegyez meg semmit:** tányért nem hoz létre, a „legutóbb használt"
mennyiségeket nem írja (azokat csak a mentés írja, 6.3). A „Kész" azért ment ki, mert az
alfa-tesztelők nem értették, mit csinál: a hatása (a grammok megjegyzése) láthatatlan volt.

**Tányér:** egyedi név + az alapanyagok a kiszámolt grammokkal. Foglalt névnél a termék
szól („Már van ilyen nevű tányér."). **0 g-os sor nem kerül a tányérba**; a mentés lapja ezt
kiírja: *„Kimarad a tányérból, mert 0 g: {Alapanyag}."* A tárolt grammok **nem kész válasz, hanem horgony**: a
grammok minden étkezésnél újra kiszámolódnak, mert a valóság (mennyi hús van itthon, van-e
brokkoli) minden alkalommal más. A tányér azt őrzi meg, milyen **összetételben** szereti
ezeket együtt. A rögzítéseket **nem** tárolja: a rögzítés aznapi, ízlés szerinti választás
(9.10), ezért a tányér mindig rögzítés nélkül nyílik. A tányér átnevezhető és törölhető.

**A mentés helye** a kimenet alatt: új tányérnál *„Tányér mentése"*; mentett tányérból
indulva, ha eltér a tárolttól, *„{Név} frissítése"* és *„Mentés új néven"*; ha nem tér el,
nincs mentőgomb. A `+ Új tányér` mindig ott van mellette.

**Tányér frissítése:** ha mentett tányérból indult, és **a sorok halmaza** (csere,
hozzáadás, törlés) **vagy bármelyik kiírt (egész) gramm** eltér a tárolttól, a mentés helyén
két lehetőség áll: *„{Név} frissítése"* és *„Mentés új néven"*. A frissítés az összetételt
is felülírja. Tűréshatár nem kell: a megoldó determinisztikus, ugyanarra a bemenetre ugyanazt
adja, így eltérés csak valódi okból lehet (javított keret, módosított tápérték, rögzítés,
csere). A horgony így csak szándékosan mozdul el — nem sodródik csendben, és nem is ragad be
véglegesen.

### 6.6 Tárolás az eszközön
**A felhasználó:** megnyitja az oldalt, és használja. Nem regisztrál, nem lép be.
**A termék:** minden adatot az eszközön, a böngészőben tárol. Semmi nem hagyja el az
eszközt.

**Szabályok:**
- **Az első indítás sorrendje:** Keret → vezetett első tányér (6.8) → üres Tányér (a
  `+ Alapanyag` és a `Tányérjaim` gombbal).
- **Az eszközön tárolt adat** (kanonikus lista; minden szöveg — figyelmeztetés,
  szószedet — ezt használja): a keret, a saját alapanyagok, a mentett tányérok és a
  „legutóbb használt" mennyiségek. A gondozott alapanyaglista a termék része, nem a
  felhasználó adata.
- **Az aktuális tányér** (a sorai, grammjai és rögzítései) is megmarad: ha a felhasználó
  főzés közben bezárja az appot, újranyitáskor ugyanaz a tányér várja, a rögzítésekkel
  együtt. Csak egy új tányér törli (`+ Új tányér` a fő képernyőn vagy a Tányérjaimban), vagy
  egy mentett tányér megnyitása váltja le. A korábbi „Kész" utáni állapotot (a következő
  megnyitás üres tányérral indul) a régi adatnál még egyszer tiszteletben tartja.
- **Hálózat nélkül is működik**: a megoldó, a gondozott lista, a vonalkód-olvasó és az adatok az eszközön
  vannak. A konyhában ez nem luxus.
- **Egy eszköz, egy böngésző.** Másik eszközön vagy másik böngészőben a Ketara üresen
  indul; az adatok nem költöznek át.
- **Vállalt kockázat:** ha a felhasználó törli a böngésző adatait, vagy elveszíti a
  telefont, az adatai elvesznek. A keret újra beírható a papírról; a tányérok és a saját
  alapanyagok elvesznek. Export v1-ben nincs (10. Dísz).
- **Az adat védelme a böngészőtől:** első indításkor a termék tartós tárolást kér a
  böngészőtől. iPhone-on a Safari egy weboldal adatait 7 nap használat nélkül törölheti,
  ha az oldal nincs a kezdőképernyőre téve; ezért iPhone-on és iPaden, minden olyan
  böngészőben, amely a kezdőképernyőre tud tenni (az alkalmazásba épített böngészőkben,
  pl. a Facebookéban nem), ha a Ketara nem a kezdőképernyőről fut, a Tányér tetején és az
  első indítás Keretén egy **egyszeri, bezárható tipp** kéri, hogy tegye a
  kezdőképernyőre. Az első Kereten azért, mert a kezdőképernyőre tett app üres adatokkal
  indul, a böngészőben beírt Keret nem jön át. Bezárás után nem jön vissza. Androidon és számítógépen nem
  jelenik meg.
- **Ha a böngésző nem enged menteni** (pl. privát böngészés), a termék működik, de egy
  sávban kiírja, hogy bezáráskor minden elveszik.
- **Visszavonható törlés** (tányér, sor): a törlés ~5 mp-ig visszavonható, megerősítő
  kérdés nélkül.

### 6.7 Egészségügyi figyelmeztetés
- A Ketara számol, nem tanácsot ad; nem helyettesíti a dietetikust. A Keret képernyőn
  látható, egy sorban.
- Adatvédelmi tájékoztató és süti-hozzájárulás nem kell: nincs fiók, nincs analitika, és
  semmi nem hagyja el az eszközt. Ha ez változik, a jogi szövegek is visszakerülnek.

### 6.8 Interaktív bevezető
**A felhasználó:** a Keret kitöltése után egy mintatányéron kipróbálja, hogyan működik az app,
vagy kihagyja.
**A termék:** egyszer, kérés nélkül végigvezet a lényegen; utána csak akkor szól, amikor egy
ritkább funkció először előjön.

**Vezetett első tányér (túra):**
- **Mikor indul:** a Keret első mentése után. Akinek a bevezető megjelenése előtt már volt
  Kerete, annál a következő megnyitáskor **egyszer magától** indul.
- **Mintatányér a saját Kerettel:** tojás, brokkoli, olaj (a lista gondozója cserélheti), a
  felhasználó saját sávjaival számolva. Ha a felhasználó Keretével ebből a készletből nem
  mutatható meg a ✓ és a rögzítésből jövő ⚠, a termék a következő jelöltet próbálja; ha
  egyik sem jó, **rövid túra** jön a rögzítés és a feloldás bemutatása nélkül (1., 2., 6. és
  7. lépés), az első jelölt alapanyagaival, rögzítés nélkül.
- **Hét lépés, mindegyiket a felhasználó csinálja meg;** a túra csak a mozdulata után lép
  tovább: (1) a három alapanyag kiválasztása, (2) a grammok, a ✓ és a makrósor, (3) a
  fehérjeforrás grammjának beírása (rögzítés), olyan értékkel, amely biztosan kilépteti a
  fehérjesávból, és a ⚠ címsora a fehérjéről szól, (4) a ⚠ panel: címsor, ok, előzetes,
  (5) feloldás → ✓, (6) záró szöveg, (7) hol indítható újra: a túra kiemeli az „Étkezési
  cél" sávot (onnan nyílik a Keret, és annak alján a `Bevezető újra`).
- **A mintatányér nem a felhasználó adata:** a végén eltűnik, nem frissíti a „legutóbb
  használt" mennyiségeket, nem kerül a Tányérjaim közé. Ha a túra indulásakor volt aktuális
  tányér, az érintetlen marad: a túra alatt nem látszik, utána ugyanúgy ott van, a
  rögzítésekkel együtt.
- **Kihagyás és újranézés:** minden lépésen `Kihagyom` (a 7. lépésen nincs, ott a
  `Kezdjük` zár). Kihagyáskor (és a rendszer-visszalépéssel, ami ugyanaz) a mintatányér
  azonnal eltűnik, a felhasználó tányérja visszajön, és utána ugyanaz a „hol indítható
  újra" buborék jelenik meg az „Étkezési cél" sávon, kiemeléssel, `Értem` gombbal: aki
  kihagyta, az is tudja, hol nézheti meg később (2026-12-12). Ha egyszer elindult, magától nem jön vissza (akkor sem, ha az app közben
  bezárult); a Keret alján a `Bevezető újra` gomb bármikor újraindítja, ha a Keret el van
  mentve.
- **Kiemelés:** a túra alatt a képernyő elsötétül, csak a következő lépés eleme koppintható.

**Helyi tippek:** egy-egy bezárható buborék, mindegyik **egyszer**, amikor a helyzet először
előjön; a túra alatt egyik sem, egyszerre legfeljebb egy. Nem sötétít, nem állít meg.
1. Sor-műveletek: az első saját ✓ tányérnál — a névre koppintva csere vagy törlés.
2. Tányér mentése: ✓ új tányérnál, az 1. tipp után, amíg nincs mentett tányér és
   „legutóbb használt" mennyiség (ezek csak a mentéstől jönnek) — mentve legközelebb a mai
   célra újraszámolva nyílik. Az első mentés után már nem jön.
3. Mentett tányér: az első Tányérjaimból megnyitottnál — a mai célra újraszámolódik.
4. Saját alapanyag: a választóban az első „nincs ilyen" keresésnél — a csomagolás 100 g-os
   adatai kellenek.
5. ⚠ rögzítés nélkül: az első olyannál, ahol van elsődleges gomb — az segít a legtöbbet. Ha
   nincs (8 alapanyag), a tipp nem jelenik meg, és nem számít látottnak.
6. Több rögzítés: az első ⚠-nál legalább két rögzítéssel, az elsődleges feloldó gombon — elég
   egyet feloldani; ha az sem segít, mindet.

Aki a bevezető megjelenése előtt már használta az appot (van mentett tányérja vagy „legutóbb
használt" mennyisége), annál az 1–3. tipp látottnak számít; a 4–6. megmarad.

A „Bevezető újra" csak a túrát indítja újra; a már látott tippeket nem hozza vissza.

## 7. Peremesetek

| Eset | Mit tesz a termék |
|---|---|
| 3-nál kevesebb alapanyag | Nem számol. Megmondja, hány alapanyag hiányzik még (egy vagy kettő), nem hibaüzenettel. |
| Nincs sávon belüli megoldás | Legközelebbi elérhető + melyik makró mennyivel, melyik irányba csúszik ki + a helyreállítás útja. |
| Nincs sávon belüli megoldás, nincs rögzítés, egy makró kevés | A legtöbbet segítő **kategóriát** nevezi meg („Kevés a zsír — adj hozzá a Zsiradék közül."), és a hozzáadás gomb azon a kategórián nyitja meg a választót (6.4). |
| Nincs sávon belüli megoldás, nincs rögzítés, egy makró sok | A kilógó makróból legtöbbet adó alapanyagot nevezi meg, és kategórián belüli cserét javasol („Sok a szénhidrát — Brokkoli cseréje segít."). |
| Nincs sávon belüli megoldás, nincs rögzítés, az arány sérül, vagy egy makró kevés és egy másik sok | Előbb az arány (zsiradék hozzáadása), különben a grammban nagyobb eltérés dönti el az irányt (6.4). |
| A zsír kevesebb, mint a fehérje {min}-szerese | ⚠: megnevezi az arányt és a minimumot („Zsír–fehérje arány: 1,5 : 1, a minimum {min} : 1"). |
| A rögzített mennyiség önmagában kilépteti a sávból | Külön üzenet: a rögzítés a hibás elem. Felajánlja a feloldást, az eredmény előzetesével. |
| A feloldás sem elég | Kimondja, hogy ebből a készletből nem jön ki. Nem küldi a felhasználót vakon próbálgatni. |
| A megoldás negatív mennyiséget adna | Nem mutatunk mínuszt. Sávon belüli megoldásban minden nem rögzített alapanyag legalább 1 g. 0 g csak akkor jelenik meg, ha másképp nem közelíthető a sáv; az ⚠ akkor is, ha minden makró a sávon belül van (6.3): „0 g-ra szorult: {Alapanyag}. Ebben a tányérban nem fér el — cseréld vagy vedd ki." |
| A kerekítés kiléptet, ±2 g sem segít | ⚠, a szöveg a kerekítést nevezi meg okként (6.3). |
| Minden alapanyag rögzítve | Nem old meg, kiértékel: hol tart a sávokhoz képest, ✓/⚠ címsorral, a mentés helye és a `+ Új tányér` alatta. |
| A 9. alapanyag | Nem kerül fel: „Egy tányéron legfeljebb 8 alapanyag lehet." |
| Saját alapanyag értelmetlen tápértékkel | Ellenőrzés: 100 g-ban a zsír+szénhidrát+fehérje nem haladhatja meg a 100 g-ot. |
| Beolvasott vagy beírt vonalkód nincs a listában | Felajánlja a felvitelt sajátként, kitöltött vonalkóddal (6.2). |
| Beírt vonalkód hiányos vagy elírt | Megmondja, nem kínál felvitelt. |
| Kimért áru bolti címkéje (02, 20–29 kezdet, 13 jegy) | Megmondja, hogy ez nem azonosítja a terméket; név szerint kell keresni. |
| Nincs kamera-engedély vagy nincs kamera | Megmondja, és a vonalkód beírását ajánlja. |
| Saját alapanyag olyan vonalkóddal, amely már egy másik alapanyagé | Nem menti, megnevezi a másikat. |
| Lehetetlen keret (alsó > felső, vagy a zsírsáv teteje < {min} × fehérjesáv alja) | Nem menti. Megnevezi a hibás sort. |
| Gyanúsan alacsony vagy szűk keret (6.1 helykitöltő küszöbei) | A termék nem hajtja végre szó nélkül. Egyszer visszakérdez; igen után elfogadja. |
| A makrók sávon belül, a kcal nem | ✓ marad, alatta egy sor: „Kalória: {n} kcal-lal a sáv {fölött / alatt}." A megoldó előbb kcal-ban is megfelelő megoldást keres (6.1). |
| Első indítás | Keret → vezetett első tányér (6.8) → üres Tányér, a `+ Alapanyag` és a `Tányérjaim` gombbal. Nincs tányér, nincs előzmény. |
| Meglévő felhasználó a bevezető megjelenése után | A következő megnyitáskor egyszer elindul a túra, kihagyható; a félbehagyott tányér a túra alatt nem látszik, utána ugyanúgy ott van (6.8). |
| Az app a túra közben bezárul | Újranyitáskor a felhasználó saját tányérja nyílik, a túra kihagyottnak számít; a Keretről újraindítható. |
| Két nyitott fül, az egyikben fut a túra | Az utána megnyitott fül nem indít túrát, a felhasználó tányérját mutatja. Ha a frissítéskor mindkettő már nyitva volt, mindkettőn elindulhat; ez ártalmatlan. |
| A Keret a túra közben megváltozik (másik fülről) | A túra véget ér, kihagyottnak számít; a Keretről újraindítható. |
| `Bevezető újra` nem mentett Keret-módosítással vagy nyitott visszavonás-sávval | A gomb csak mentett Kerettel és visszavonás-sáv nélkül aktív; addig halvány. |
| A mintatányér a felhasználó Keretével nem mutatja meg a ✓-t és a ⚠-t | A következő jelölt jön; ha egyik sem jó, rövid túra az első jelölttel, a rögzítés és a feloldás bemutatása nélkül (6.8). |
| Nincs hálózat | Minden helyben működik. |
| iPhone vagy iPad, böngészőben, nem a kezdőképernyőről | Egyszeri, bezárható tipp: tedd a kezdőképernyőre, különben egy hét szünet után az adatok törlődhetnek (6.6). |
| A böngésző nem enged menteni | Működik, de kiírja, hogy bezáráskor minden elveszik (6.6). |
| Másik eszköz vagy másik böngésző | A Ketara üresen indul, a Keret kitöltésével; az adatok nem költöznek át (6.6). |
| A böngésző adatai törölve | Mint az első indítás: a keret, a tányérok és a saját alapanyagok elvesztek (vállalt kockázat, 6.6). |
| Saját alapanyag törlése, amit mentett tányér használ | A megerősítés felsorolja a tányérokat; törléskor a sor kikerül belőlük. Az üressé váló tányér törlődik; a 3-nál kevesebb sorú megmarad, és hiányos állapotban nyílik. |
| ⚠ tányér mentése 0 g-os sorral | A 0 g-os sor nem kerül a tányérba; a mentés lapja kiírja (6.5). |
| Foglalt tányérnév | „Már van ilyen nevű tányér." Nem menti, amíg más nevet nem kap. |
| A horgony elavult | A felhasználó frissítheti a tányért egy gombbal. A termék nem dönti el helyette, hogy melyik összetétel az érvényes. |
| Csere rögzített soron | A rögzítés lekerül, a termék ezt kiírja: „A rögzítés lekerült, mert az alapanyag változott." |
| Nyers–főtt félreértés | **Minden** kiírt mennyiség mellett ott áll a „(nyersen)", egyetlen formában: sorban „Csirkemell 90 g (nyersen)", mondatban és felsorolásban „90 g csirkemell (nyersen)", egy felsorolás végén egyszer. Az ok-mondatokban is („Rögzítve: Tojás 240 g (nyersen)."). Alapanyagonkénti „főzve változik" jelölés nincs: minden számolás nyers súllyal történik. A nyers súly héj, csont és tisztítási hulladék nélkül értendő. |

## 8. Nyitott kérdések

### 8.1 Nyitott

1. **A Keret-ellenőrzés küszöbei** (napi 1200 kcal, napi 50 g fehérje, 10%-os sávszélesség)
   helykitöltők. *Hogyan derül ki:* a dietetikus megerősíti vagy lecseréli őket az
   indulás előtt.

2. **Az egészségügyi figyelmeztetés szövege.** *Hogyan derül ki:* a dietetikus átnézi az
   indulás előtt.

3. **Van-e igény a termékre a projektgazda körén túl?** Ettől függ, hogy a fiók, a
   szinkron és a mérés (5.) valaha visszakerül-e. *Hogyan derül ki:* felhasználói teszt a
   prototípussal, néhány más ketogén étrendet követő emberrel.

### 8.2 Lezárva

**Lezárva v0.2-ben:** a napi sáv étkezésekre osztása · nyers vagy főtt súly (mindig nyers)
· mit csinál ma, amikor nem jön ki · mennyi ideig tart ma (10–15 perc étkezésenként).

**Lezárva v0.3-ban:** a zsír–fehérje arány minden étkezésre azonos → nincs étkezésválasztó
· az alapérték kategóriaszintű.

**Lezárva v0.4-ben:** a grammok nem ismétlődnek, csak a készlet → a megoldó minden
étkezésnél fut, a Tányér a főképernyő, a mentett tányér kiindulópont · a makrók
egyenletesen oszlanak el (napi makró ÷ étkezésszám) · az alapanyag cseréje v1-es funkció.

**Lezárva v0.5-ben:** mentett tányérnál a tárolt grammok a referencia; a horgony
szándékos frissítéssel mozdítható.

**Lezárva v0.7-ben:** a szénhidrát kezelése a meglévő sávos matekkal rendben van — a
felhasználóval átbeszélve, nem kell változtatni rajta.

**Lezárva v0.8-ban:** a szénhidrát a papíron tartomány (alsó és felső határ) · az arány
legalább 2 g zsír / 1 g fehérje, kemény alsó korlát · a keret rögzített, nem félévente változik · v1-ben 40–60
alapanyag · a minimum 3 alapanyagba a rögzítettek is beleszámítanak · a gabonaköret és
a gyümölcs kategória megmarad · a 0 g-ra szoruló alapanyag ⚠, sávon belül is · a
rögzítés ízlés szerinti választás („ennyi tojást akarok"), nem a hűtőben lévő darab súlya,
így a Tányér képernyő marad · az étkezések számát és a kcal-sávot a felhasználó adja meg,
a kcal-sáv opcionális · a kategória-alapértékek a keto sávhoz csökkentve.

**Lezárva v0.9-ben:** a referenciától való távolság relatív eltérés (összeg) · ⚠ esetén a
sorrend: arány → legkisebb kilógás → legközelebbi · több rögzítésnél a legjobb egyetlen
feloldást ajánlja, a „Rögzítések feloldása" csak ha egyik sem elég · a kcal puha feltétel,
kilógásnál ✓ + megjegyzés · a „legutóbb használt" mentéskor frissül · a zsír–fehérje
minimum szerkeszthető, alapértéke 2 : 1 · a Keret-ellenőrzés logikai szintje végleges, a
küszöbök helykitöltők · rögzítés nélküli ⚠-nél a legtöbbet segítő kategóriát nevezi meg · minden mennyiség mellett „(nyersen)" · a ✓/⚠ a kiírt egész grammokra számol (±1 g igazítással), a makrók egy tizedessel · a mentett tányér akkor tér el, ha bármelyik kiírt gramm eltér · a
40–60 alapanyag eldöntött; hogy elég-e, az első felhasználói teszt mutatja meg.

**Lezárva v1.0-ban:** a végfelhasználó elfogadta a prototípus működését · nyilvános
weboldal, böngészőből · fiók és szinkron, belépés e-mailes linkkel · tápérték-forrás:
USDA FoodData Central · csak magyar nyelv · webanalitika süti-hozzájárulással ·
ingyenes.

**Lezárva v1.1-ben:** a „legutóbb használt" a Kész gombra is frissül; a „Mentés így" a
Kész-be olvadt · sávon belül minden szabad alapanyag ≥ 1 g, a 0 g csak ⚠ tartalék, és nem
lesz referencia · a tányér összetételt hordoz, abszolút grammal, skálázás nélkül; a
rögzítést nem tárolja · tányér átnevezése, törlése, egyedi név; saját alapanyag
szerkesztése és törlése · a kategóriák zárt listája · a „Másik kategóriából…" törlés +
hozzáadás · ⚠ sorrend: arány → kilógás → 0 g-os sorok → referencia; a kcal a ⚠ ágban nem
dönt · rögzítés nélküli „sok" esetén csere · ±2 g-os kerekítési keresés · belépés linkkel
vagy kóddal, 1 éves munkamenet · szinkron-tétel, eszközoldali idő, a törlés győz ·
fióktörlés minden eszközön · hozzájárulás-kapu verzióval; visszavonás = fióktörlés; 16
éves korhatár · adatletöltés teherhordó · 24 hónapos megőrzés · anonim analitika.
Az auditból (2026-10-24): megőrzés használat, nem belépés szerint · 0 g-os sor nem kerül
tányérba · zárolt adat és kilépési út a hozzájárulás-képernyőn · a ⚠ ágban is 0 g vagy
≥ 1 g, 0 g-os halmazonként kis LP · döntetlennél a korábbi sorok · rögzítés nélküli ⚠:
előbb arány, aztán a legnagyobb eltérés, kategóriánként egy mintaalapanyag · a ⚠ sorainak
rögzített sorrendje · a kiértékelésnek is van címsora és Kész gombja · a 3-nál kevesebb
sorú tányér megmarad · törölt alapanyagra mutató sor összefésüléskor kimarad · az aktuális
tányér csak az eszközön · kijelentkezés előtt szinkron, offline figyelmeztetés ·
visszavonható törlés csak az ablak után szinkronizál · egy tizedes a célban · belépési
token 15 perc, 5 próba · legfeljebb 8 alapanyag tányéronként · a prototípus v1.1-re
frissítve.

**Lezárva v1.2-ben (2026-11-13):** nincs fiók, belépés, szinkron, szerver, adatbázis és
analitika — az igény még nincs igazolva · minden adat az eszközön, egy eszköz, egy böngésző
· export nincs, az adatvesztés vállalt kockázat · a jogi szövegekből csak az egészségügyi
figyelmeztetés marad · a v1.1 megoldó- és képernyőszabályai változatlanok.

**Lezárva v1.3-ban (2026-11-13, tech terv):** a kcal-sáv mindenhol 4/4/9-cel számol, a
gondozott lista kcal-értéke csak ellenőrző adat · egyszeri iOS-tipp a kezdőképernyőre
tételhez, tartós tárolás kérése · a gondozott listát a projektgazda állítja össze.

## 9. Feltételezés-nyilvántartás

| # | Feltételezés | Miből ered | Bizalom | Legolcsóbb teszt |
|---|---|---|---|---|
| 9.1 | A dietetikusi jelölésmód általánosan felismerhető | a projektgazda állítja, egy forrásból — **lejjebb vitte, hogy az étrend ketogén: a jelölés a ketón belül általános, nem minden dietetikus papírján**. **v1.2: ettől függ, van-e igény a projektgazda körén túl (8.1/3)** | **alacsony** | nézz meg egy nem ketós étrendet ugyanettől a dietetikustól; felhasználói teszt: néhány más ketós felhasználó ki tudja-e tölteni a Keretet a saját papírjáról |
| 9.2 | A felhasználónak vannak stabil, megszokott **összetételei** (a grammok nem ismétlődnek, az összetételek igen) | **a felhasználó megerősítette**: a készlet ismétlődik, a grammok nem | magas | — |
| 9.3 | A papíros számolás fájdalmas | **megmérve: 10–15 perc étkezésenként** | **magas** | — |
| 9.4 | Minden számolás nyers alapanyaggal | **a felhasználó mondta** | magas | — |
| 9.5 | Fél perc alatt használhatónak kell lennie | tervezői következtetés, nem felhasználói adat | közepes | felhasználói teszt: stopperrel mérve a tányér összeállításának ideje |
| 9.6 | Saját alapanyagot és saját tányért is menteni akar | **a felhasználó mondta** | magas | — |
| 9.7 | Rögzített adag köré akarja számoltatni a többit | **a felhasználó mondta** | magas | — |
| 9.8 | A makrók **egyenletesen** oszlanak el az étkezések között | **a felhasználó megerősítette** (napi makró ÷ étkezésszám) | magas | — |
| 9.9 | v1-ben kb. 150 alapanyag elég (a méret eldöntött, az elégségesség nem) | becslés | közepes | megfigyelés / megkérdezés: hányszor nyúl a „Saját alapanyag" felé az első héten |
| 9.10 | A rögzített mennyiség ízlés szerinti választás („ennyi tojást akarok"), nem a hűtőben lévő darab súlya | **a felhasználó megerősítette** | magas | — |
| 9.11 | A mentés nála **szándékos gesztus**, nem „hátha jó lesz" — ezért érdemes a tárolt összetételt horgonynak tekinteni | a 08-29/A opció (a mentett tányér grammjai a referencia) választásából | közepes | megfigyelés / megkérdezés: hány tányért ment el az első héten, és hányat használ újra |
| 9.12 | A vezetett első tányér után egy új felhasználó segítség nélkül össze tud állítani egy tányért, és egy ⚠-ból ki tud jutni | tervezői következtetés; a projektgazda tanítás nélkül is érti az appot, a tesztelők nem | közepes | felhasználói teszt (S12.3): a tesztelő a túra után magyarázat nélkül összeállít egy saját tányért; hol akad el |

## 10. Vágásvonal

**Teherhordó** — ha kiveszed, az ígéret törik:
- Keret beállítása (sávok + étkezésszám + arány) — enélkül nincs mihez számolni
- Alapanyaglista tápértékekkel, nyers súlyra — enélkül nincs miből
- Saját alapanyag felvitele — a lista biztosan hiányos lesz, és az első hiány megöli a bizalmat
- Tányér összeállítása 3+ alapanyagból — ez a bemenet
- Megoldó a referenciatányér-szabállyal — ez a termék
- A ⚠ állapot a kilógás megnevezésével és a helyreállítás előzetesével — a hibás eset gyakoribb lesz, mint a jó
- Rögzítés — a felhasználó kérte, és ez illeszkedik ahhoz, ahogy valójában eszik
- Tányér mentése — **a megoldó horgonya**. (Javítás v0.4-ben: korábban „gyorsítás és
  horgony" szerepelt itt; mivel a grammok minden étkezésnél újraszámolódnak, a gyorsítás
  mellékes, a horgony az egyetlen valódi indok.)
- Alapanyag cseréje — „nincs brokkoli, van zöldbab" gyakori művelet, a felhasználó mondta
- Tárolás az eszközön — a mentett tányér a horgony; ha minden megnyitáskor elveszne, a horgony is

**Dísz** — jó, de nem szükséges:
- Vonalkód (4/16) — gyorsabb, mint név szerint keresni, de az ígéret nélküle is teljesül; a felhasználó kérésére bekerül
- Tányérok rendezése mappákba, kedvencek
- Előzmények, statisztika, grafikonok
- Sötét mód, témák
- Alapanyag-fotók
- Megosztás
- Adatok exportja / mentési fájl — védené az adatot a telefon elvesztésétől, de az ígéret nélküle is teljesül
- Több nyelv

## 11. Szószedet

| Fogalom | Jelentés |
|---|---|
| **keret** | a dietetikus által adott napi cél, sávokkal, étkezésszámmal és zsír–fehérje aránnyal |
| **sáv** | egy makró alsó és felső határa |
| **étkezési cél** | a napi sáv étkezésszámmal osztott része |
| **alapanyag** | amiből számolunk; 100 g-ra vetített tápértékkel, nyers súlyra |
| **vonalkód** | a csomagolás 8 vagy 13 jegyű száma; egy alapanyaghoz több is tartozhat (kiszerelések), de egy kód a gondozott listában csak egy alapanyagé |
| **adag** | egy alapanyag kiszámolt mennyisége grammban |
| **tányér** | alapanyagok mentett kombinációja, egyedi névvel; a tárolt grammok **horgonyok, nem kész válaszok** — minden használatnál újraszámolódnak |
| **csere** | egy alapanyag helyettesítése másikkal azonos kategórián belül; leveszi a rögzítést. A „Másik kategóriából…" nem csere, hanem törlés + hozzáadás |
| **arány** | mindig a zsír–fehérje arány; a minimuma {min} : 1 |
| **összetétel** | egy tányér alapanyagai a tárolt grammjaikkal; a megoldó horgonya |
| **új tányér** | az aktuális tányér kiürítése (`+ Új tányér`); nem mentett munkánál előbb rákérdez, semmit nem jegyez meg |
| **legutóbb használt** | egy alapanyag utolsó mentés szerinti grammja; a referencia, ha nem mentett tányérból indult |
| **rögzítés** | a felhasználó által fixált adag, amit a megoldó nem mozdíthat |
| **feloldás** | a rögzítés visszavonása: az adag újra szabaddá válik a megoldónak |
| **referenciatányér** | a megszokott mennyiségek, amikhez a megoldó a legközelebbi megoldást keresi (relatív eltérésben mérve) |
| **alapérték** | a referencia, amikor még nincs korábbi használat: az egyedi (gondozói) felülírás vagy a kategória alapértéke |
| **legközelebbi elérhető** | a kimenet, ha a sáv nem érhető el: a 6.3 ⚠-sorrendje szerinti legjobb tányér (előbb az arány, aztán a legkisebb teljes kilógás); mindig a kilógás mértékével együtt |
| **aktuális tányér** | az épp szerkesztett tányér a rögzítéseivel; újranyitáskor megmarad, egy új tányér törli |

---

## Döntésnapló

| Dátum | Döntés | Indok |
|---|---|---|
| 2026-08-23 | **08-23/A: Tányér-megoldó** — étkezésenként dolgozunk, nem napi rendszerben | a döntés pillanata a főzés előtti perc |
| 2026-08-23 | **Referenciatányér** a megoldó választási szabálya (az „egész grammhoz legközelebbi" elvetve) | az egész gramm nem szűr; a mentett tányér viszont horgony |
| 2026-08-23 | **Kézzel gondozott alapanyaglista**, OFF-integráció kimarad | kis, gondozott lista kell neki, nem 150 000 tétel (a méretet lásd 2026-09-27) |
| 2026-08-23 | **Keret = egyszeri beállítás**, nem ismétlődő képernyő | a szabály 4 éve változatlan |
| 2026-08-23 | **Rögzítés** bekerül v1-be | a felhasználó kérte, szó szerint |
| 2026-08-29 | **Étkezési cél = napi sáv ÷ étkezésszám** | az étkezésszám adott, a makrók aszerint oszlanak el |
| 2026-08-29 | **Mindig nyers súly**; a főtt–nyers átváltás véglegesen kimarad | a felhasználó így számol |
| 2026-08-29 | Az alapanyaglista **nem korlátozódik magyar alapanyagokra** | az étel bárhonnan származhat |
| 2026-08-29 | A ⚠ állapot **megnevezi a rögzítést mint okot**, és a feloldás eredményét előre mutatja | ma is az alapanyagon vagy az arányon változtat; a termék mondja meg, melyik vezet valahova |
| 2026-08-29 | **08-29/B: kategória-alapérték** (6 szám, egyedi felülírással) | a horgony az első használat után felülíródik, a pontossága elpazarolt munka |
| 2026-08-29 | **Nincs étkezésválasztó képernyő** | a zsír–fehérje arány minden étkezésre azonos, tehát minden étkezés célja ugyanaz |
| 2026-08-29 | **A Tányér a főképernyő**, a mentett tányér kiindulópont | a grammok nem ismétlődnek, csak a készlet — a megoldó minden étkezésnél fut |
| 2026-08-29 | **Alapanyag cseréje** bekerül v1-be, önálló mozdulatként | „nincs brokkoli, van zöldbab" — a felhasználó mondta |
| 2026-08-29 | **08-29/A: a mentett tányér grammjai a referencia**, nem az alapanyag legutóbbi használata | különben a mentés funkció kiürül; az összetétel az egyetlen, amit a tányér hordoz |
| 2026-08-29 | **Tányér frissítése** gomb — a horgony szándékosan mozdítható | ez a 08-29/A opció elfogadott árának a javítása |
| 2026-09-27 | Az étrend **ketogén** — ez magyarázza az étkezésenkénti zsír–fehérje arányt | a felhasználó étrendje keto; az arány a ketogén étrend központi mechanikája |
| 2026-09-27 | **A termék neve: Ketara** (keto + Tar, ami egy név) | kitalált szó, ami semmivel nem ütközött ki; magyarul és angolul azonosan olvasható. Vállalt ár: a név a ketóhoz köti a terméket, miközben a megoldó bármelyik dietetikusi papírhoz működik |
| 2026-09-27 | **A keret rögzített**, nem félévente változik | a felhasználó megerősítette |
| 2026-09-27 | **v1-ben 40–60 alapanyag** | a felhasználó megerősítette |
| 2026-09-27 | **A CH tartomány**, nem csak felső korlát | a felhasználó megerősítette: a papíron így szerepel |
| 2026-09-27 | **Zsír–fehérje arány: legalább 2 g zsír / 1 g fehérje**, kemény alsó korlát; több zsír megengedett | a felhasználó a klienssel egyeztette |
| 2026-09-27 | **A minimum 3 alapanyagba a rögzítettek is beleszámítanak** | a felhasználó döntése |
| 2026-09-27 | **A gabonaköret és a gyümölcs kategória megmarad** a keto listában | a felhasználó döntése |
| 2026-09-27 | **A 0 g-ra szoruló alapanyag ⚠**, akkor is, ha minden makró sávon belül van | a felhasználó megerősítette |
| 2026-09-27 | **A rögzítés ízlés szerinti választás**, nem a hűtőben lévő mennyiség; a Tányér képernyő nem rendeződik át | a felhasználó megerősítette |
| 2026-09-27 | **Az étkezésszám és a kcal-sáv a felhasználó bevitele**; a kcal-sáv opcionális | a felhasználó tudja, mi van a papíron |
| 2026-09-27 | **A kategória-alapértékek a keto sávhoz csökkentve** | a régi értékek egyedül is túllépték egy keto étkezés CH-sávját |
| 2026-09-27 | **A távolság relatív eltérés** (az eltérések összege, nem négyzetösszege) | igazságos a kis tételekhez, jellemzően csak egy-két alapanyag mozdul, és lineáris programként gyors és determinisztikus |
| 2026-09-27 | **⚠ esetén előbb a kilógás minimuma**, utána a referencia | a ⚠ a legközelebbi *elérhető* tányért ígéri |
| 2026-09-27 | **Több rögzítésnél a legjobb egyetlen feloldás** a gomb; „Rögzítések feloldása" csak ha egyik sem elég | egy világos lépés a ⚠ képernyőn, néhány extra futás áráért |
| 2026-09-27 | **A kcal puha feltétel**: ha lehet, belefér; ha nem, ✓ + megjegyzés | az opcionális mező ne buktassa a dietetikus makrópapírját |
| 2026-09-27 | **„Legutóbb használt" mentéskor frissül** | meglévő mozdulat, csak a megtartott tányér számít, a referencia nem sodródik |
| 2026-09-27 | **A zsír–fehérje minimum szerkeszthető**, alapértéke 2 : 1 | nem kerül többe, és más papírt is lefed |
| 2026-09-27 | **Keret-ellenőrzés: logikai szint + helykitöltő küszöbök** konfigurációban | a fejlesztés ma indulhat, a klinikai számok a dietetikusnál maradnak |
| 2026-09-27 | **A mentett tányér eltér, ha bármelyik kiírt gramm eltér** | a legegyszerűbb szabály, és a determinisztikus megoldó mellett nincs zaj |
| 2026-09-27 | **A nem keto mintatányérok cseréje keto példákra** | a rizses minta épp azt a tányért mutatta, amit a termék lehetetlennek mond |
| 2026-09-27 | **Rögzítés nélküli ⚠: a kategóriát nevezi meg**, a választó azon nyílik | a megoldó tudja, melyik makró hiányzik; a teljes lista végigpróbálása nem kell |
| 2026-09-27 | **Minden mennyiség mellett „(nyersen)"** | nem kell alapanyagonkénti jelölés, és minden számolás úgyis nyers |
| 2026-09-27 | **A ✓/⚠ a kiírt grammokra számol**, a makrók egy tizedessel | amit lát, az egyezik az állapottal; nincs „0 g-mal fölötte" |
| 2026-09-27 | **A 40–60 alapanyag eldöntött**; az elégségességet az első teszt méri | a méret döntés, az elégségesség csak használatból derül ki |
| 2026-10-08 | **A prototípus működését a végfelhasználó elfogadta** | a 6.1–6.5 viselkedése a prototípus szerint végleges (a 6.6–6.8 aznap került be, a prototípus nem tartalmazza). A v1.1 a 6.3–6.5-öt módosította; a prototípus 2026-10-24-én követte (lásd ott) |
| 2026-10-08 | **Nyilvános weboldal**, böngészőből | a felhasználó döntése; nincs alkalmazásbolt |
| 2026-10-08 | **Fiók és szinkron** — a v0.9-es „nincs fiók" kizárás visszavonva | a felhasználó döntése; az adat nem veszhet el a telefonnal |
| 2026-10-08 | **Belépés e-mailes linkkel**, jelszó nélkül | a legkevesebb építeni- és védenivaló, mindenkinek van e-mail-címe |
| 2026-10-08 | **Tápértékek: USDA FoodData Central** | közkincs, szabadon közölhető, nyers értékek; a neveket fordítjuk |
| 2026-10-08 | **Csak magyar nyelv** induláskor | minden szöveg kész magyarul; később bővíthető |
| 2026-10-08 | **Teljes webanalitika**, süti-hozzájárulással; étrendi adat nem kerül bele | a felhasználó döntése; a 9.5, 9.9, 9.11 feltételezések így mérhetők |
| 2026-10-08 | **Ingyenes** | v1-ben nincs fizetési munka |
| 2026-10-24 | **Kész gomb**: a „legutóbb használt" erre is frissül; a „Mentés így" beleolvad | aki ment nélkül főz, annál is tanuljon a megoldó, a referencia mégse sodródjon |
| 2026-10-24 | **Sávon belül minden szabad alapanyag ≥ 1 g**; 0 g csak ⚠ tartalék, nem lesz referencia | ne rejtsen el ✓ tányért, és ne osszon nullával |
| 2026-10-24 | **Fióktörlés minden eszközt töröl**; szinkronban a törlés győz | a „minden adata törlődik" ígéret így igaz |
| 2026-10-24 | **Hozzájárulás-kapu verzióval; visszavonás = fióktörlés** | e-mailes linknél a fiók a hozzájárulás előtt létrejön; külön helyi mód nincs |
| 2026-10-24 | **A tányér összetételt hordoz, abszolút grammal**; rögzítéskor nincs skálázás; a rögzítés nem mentődik | ez a megoldó és a prototípus viselkedése; a rögzítés aznapi döntés |
| 2026-10-24 | **Saját alapanyag törlése a tányérokból is kiveszi a sort** | egy lépés, és a megerősítés megmutatja, mi változik |
| 2026-10-24 | **A kcal a ⚠ ágban nem dönt** | ✓ és ⚠ esetén ugyanúgy viselkedjen |
| 2026-10-24 | **Rögzítés nélküli „sok": csere a legtöbbet adó alapanyagra** | a kísérőanyag szövege már ezt mondta; a tányér felismerhető marad |
| 2026-10-24 | **„Másik kategóriából…" marad**, törlés + hozzáadásként | valós igény, a csere szabályai nem változnak |
| 2026-10-24 | **Belépés linkkel vagy 6 jegyű kóddal** | telefonon a link gyakran rossz böngészőben nyílik |
| 2026-10-24 | **Anonim analitika**, felhasználói azonosító nélkül | a tesztekhez számok kellenek, nem személyek |
| 2026-10-24 | **Megőrzés: 24 hónap használat nélkül → értesítés → 30 nap → törlés** | védhető határ, és nem lepi meg, aki hosszabb szünetet tart; a használat (megnyitás, szinkron) számít, mert a belépés egy évig megmarad |
| 2026-10-24 | **Egy „(nyersen)" formátum mindenhol**, a sorokban is | egységes; a prototípus sorait igazítani kell |
| 2026-10-24 | **0 g-os sor nem kerül a tányérba** | a tárolt gramm a referencia; 0 nem lehet az |
| 2026-10-24 | **Hozzájárulás-képernyő kilépési úttal**; új szövegverziónál a meglévő adat zárolva | aki nem fogadja el, ne ragadjon be, és az adata se tűnjön el szó nélkül |
| 2026-10-24 | **A ⚠ ágban is 0 g vagy ≥ 1 g**; a 0 g-os halmazok sorra véve, halmazonként kis LP | a „legkevesebb 0 g" lépés így pontosan kiszámolható |
| 2026-10-24 | **Döntetlennél a korábban felvett sorok maradnak a referenciánál** | determinisztikus, és a felhasználó sorrendjét követi |
| 2026-10-24 | **Rögzítés nélküli ⚠: arány → legnagyobb eltérés; kategóriánként egy mintaalapanyag** | minden esetre van szabály, és hat próbafutás elég |
| 2026-10-24 | **A ⚠ sorai rögzített sorrendben**, egyszer-egyszer | a legfontosabb van elöl, és két képernyő nem mondhat mást |
| 2026-10-24 | **Az aktuális tányér csak az eszközön**; a rögzítések újranyitáskor megmaradnak | főzés közben bezárt app ne veszítse el a munkát; másik eszközre nem kell |
| 2026-10-24 | **Kijelentkezés előtt szinkron**; offline, el nem küldött változásnál figyelmeztetés | a kilépés ne veszítsen el adatot szó nélkül |
| 2026-10-24 | **Belépési token: link és kód együtt, 15 perc, 5 hibás kód** | egyszerű és biztonságos |
| 2026-10-24 | **Legfeljebb 8 alapanyag egy tányéron** | a 0 g-os halmazok sorra vétele így kicsi marad; a valós tányérok ennél kisebbek |
| 2026-10-24 | **A prototípus v1.1-re frissítve**: Kész, ≥ 1 g, 0 g-os lépés, ±2 g, kcal a ⚠-n kívül, „sok" csere, döntetlen, (nyersen), ◯/🔒, legfeljebb 8 | a 10-08-i elfogadás óta változott viselkedés így kipróbálható |
| 2026-11-13 | **Vissza a termék- és UX-definícióhoz: nincs fiók, belépés, szinkron, szerver, adatbázis, analitika.** Visszavonja a 2026-10-08-i fiók/szinkron és analitika döntést, valamint a 10-24-i fiók-, hozzájárulás-, belépés-, megőrzés- és analitika-döntéseket | a projektgazda döntése: igény nélkül egy teljes alkalmazás megépítése kockázatos és drága. A v1.1 megoldó- és képernyőszabályai maradnak |
| 2026-11-13 | **Minden adat az eszközön**, export nélkül; az adatvesztés vállalt kockázat | a 0.9-es „egy telefon, egy ember" visszaáll; az export dísz |

| 2026-11-13 | **Egyszeri iOS-tipp a kezdőképernyőre tételhez**; tartós tárolás kérése | az iOS Safari 7 nap használat nélkül törli a nem telepített oldal adatait; export nincs, így ez a legvalószínűbb adatvesztés |
| 2026-11-13 | **A kcal mindenhol 4/4/9**; a gondozott lista kcal-értéke ellenőrző adat | egy szabály a gondozott és a saját alapanyagra (tech terv 5.3) |
| 2026-11-13 | **Szénhidrát rosttal együtt**; a Saját alapanyag lapon egy emlékeztető sor, hogy a csomagoláson külön álló rostot hozzá kell adni (nincs külön Rost mező) | az orvos a rosttal együtti CH-t nézi; a magyar csomagolás rost nélkül adja meg |
| 2026-11-15 | **Az iOS-tipp minden iOS-böngészőben** (az alkalmazásba építettek kivételével), **és az első Kereten is** | iOS 16.4 óta minden böngésző a kezdőképernyőre tud tenni; a kezdőképernyőre tett app üres adatokkal indul |
| 2026-11-21 | **Interaktív bevezető (6.8):** vezetett első tányér mintatányéron a saját Kerettel, hat lépés, amit a felhasználó csinál meg; `Kihagyom`, újraindítás a Keretről; meglévő felhasználóknál egyszer magától indul; hat egyszeri helyi tipp; a túrán kiemelés, a tippek nem takarnak | a felhasználó döntései (interjú, backlog E14); az app eddig semmit nem magyarázott el, a külső tesztelők nem ismerik |
| 2026-11-28 | **A makrók sorrendje mindenhol: kalória, zsír, szénhidrát, fehérje**; a Keret kalóriasora „Kalória (nem kötelező)"; a makrósor elején a tányér kalóriája, kcal-sáv nélkül is | alfa-visszajelzés: a felhasználó papírja és megszokása ezt a sorrendet követi; elöl álló kalóriánál a puszta súgó nem elég, hogy üresen hagyható |
| 2026-11-29 | **Mértékegységek és rövidítések:** kiírva „kcal" és „g" (minden makró-érték után), felolvasva „kilokalória" és „gramm" (a ⚠ sorokban és a kalóriasorban is; az előnézetek és listák nem); rövidítések Zs, SzH, F (a CH és a Fe helyett) | a felhasználó döntései: a makrósorból hiányzott a „g", a felolvasás vegyes volt; az SzH és az F a magyar szóból jön |
| 2026-12-12 | **A „Kész" gomb helyett „+ Új tányér"** a fő képernyőn (kiüríti a tányért, nem mentett munkánál a Tányérjaimból ismert kérdéssel); a „legutóbb használt" csak mentésre frissül | alfa-visszajelzés: a „Kész" hatása láthatatlan volt, a tesztelők nem értették; a felhasználó döntései (név, kérdés, csak a mentés jegyez meg). Visszavonja a 2026-10-24-i döntést („a legutóbb használt a Kész-re is frissül"): aki nem ment, annál a megoldó az alapértékből indul |
| 2026-12-12 | **A bevezető megmutatja, hol indítható újra (6.8):** új 7. lépés (a rövid túrán a 4.), amely kiemeli az „Étkezési cél" sávot; ugyanez a buborék kihagyáskor is, `Értem` gombbal | a felhasználó visszajelzése: nem derült ki, hol lehet újrajátszani; a záró szöveg a „Keret"-et nevezte meg, ami a fő képernyőn nem látszik |
| 2026-12-26 | **Vonalkód a választóban (6.2):** beolvasás kamerával és keresés beírt számmal; a korábbi kizárás (5.) csak a külső adatbázisra marad | a felhasználó döntése |
| 2026-12-26 | **Ismeretlen vonalkód → felvitel sajátként**, kitöltött kóddal | a felhasználó döntése: hálózat nélkül működik, és a következő beolvasás már megtalálja |
| 2026-12-26 | **Kis keto-lista:** a 4656 tételes bolti gyűjtésből csak kb. 150 kerül be | a felhasználó döntése: böngészhető és kézzel ellenőrizhető marad; ami kimarad, sajátként vihető fel |
| 2026-12-26 | **A címkén nem szereplő rost 0-nak számít**, jelzés nélkül | a felhasználó döntése; a kis lista ilyen tételei főleg húsok és tejtermékek, ahol a rost közel nulla |
| 2026-12-26 | **A márka külön mező:** a név lehet azonos, a márka mellette látszik | a felhasználó kérése |
| 2026-12-26 | **Minden vonalkódos termék saját sort kap** a listában, a címkéje értékeivel; a vonalkód nélküli alapanyag nem beolvasható | a felhasználó döntése: a beolvasás pontosan azt a terméket adja, amelyik a kézben van |

## Javítások

- **v1.9 (2026-12-12):** 6.8: a túra 7. lépése (hol indítható újra, az „Étkezési cél" sáv
  kiemelésével), és kihagyáskor ugyanez a buborék `Értem` gombbal; döntésnapló-sor.
- **v1.7 (2026-11-29):** 6.1: új szabály a rövidítésekről (Zs, SzH, F) és a mértékegységekről
  (kiírva „kcal", „g"; felolvasva „kilokalória", „gramm"); 6.1, 6.3, 6.4, 7. és a lezárt kérdések: a „CH" és a
  „Fe" kiírva vagy az új rövidítéssel, a 6.4 példa értékei „g"-vel; döntésnapló-sor.

- **v1.6 (2026-11-28):** 6.1: a makrók megjelenítési sorrendje kalória, zsír, szénhidrát,
  fehérje, és a kalóriasor neve „Kalória (nem kötelező)"; a makrósor elején a tányér
  kalóriája; 1. és 4.: a Keret sávjainak felsorolása; 7.: a 100 g-os ellenőrzés; 6.4: a
  példa értékei ebben a sorrendben; döntésnapló-sor.

- **v1.5 (2026-11-21):** új 4/15 és 6.8 (interaktív bevezető); 6.6 és 7.: az első indítás
  sorrendjében a túra; hat új peremeset; 9.12 feltételezés; döntésnapló-sor.

- **v1.4 (2026-11-15):** 6.6 és 7.: az iOS-tipp nem csak Safariban, hanem minden
  iOS-böngészőben megjelenik (az alkalmazásba építettek kivételével), és az első Kereten
  is; döntésnapló-sor.

- **v1.3:** a tech terv (`ketara-tech-terv.md`) interjújából: 6.6 kiegészítve az iOS-tippel,
  a tartós tárolással és a mentést nem engedő böngészővel; két új peremeset (7.).

- **v1.2:** a 2026-11-13-i döntés (fiók, szinkron, szerver, analitika nélkül) szerint
  törölve a 6.6 Fiók és szinkron, a 6.7 jogi szövegeiből az adatvédelmi tájékoztató és a
  süti-hozzájárulás, a 6.8 Használati mérés, a belépés, hozzájárulás, kijelentkezés,
  szinkron és fióktörlés peremesetei, a vágásvonal fiók- és GDPR-sorai és a szószedet
  „fiók" sora. Az új 6.6 az eszközön tárolt adatot írja le. A 9.5, 9.9 és 9.11 legolcsóbb
  tesztje az analitika helyett ismét a megfigyelés. A v1.0 és v1.1 alábbi bejegyzései
  történetiek; a fiókra, szinkronra és analitikára vonatkozó részük már nem érvényes.

- **v1.1 (audit):** a PR független auditja (`reviews/ketara-pr4-audit.md`, 40 pont) alapján.
  A megőrzés a belépést mérte, pedig a belépés egy évig megmarad. A ⚠ tányér 0 g-os sora
  0-s referenciát adott volna. A hozzájárulás-kapu mögött ragadt, aki nem fogadta el az új
  szöveget. A „legkevesebb 0 g" lépés nem volt egyetlen LP-vel számolható, a döntetlen nem
  volt definiálva, a rögzítés nélküli ⚠ vegyes esetekre nem adott szabályt, és a ⚠ sorainak
  nem volt sorrendje. A kiértékelésből hiányzott a címsor és a Kész. A 3-nál kevesebb sorúvá
  váló tányér sorsa, a törölt alapanyagra mutató sor szinkronja, az aktuális tányér
  tárolása, az offline kijelentkezés és a visszavonható törlés szinkronja definiálatlan
  volt. A szószedet a legközelebbi elérhetőt az arány nélkül írta le; a 6.7
  „regisztrációt" említett, amilyen képernyő nincs; az első indítás sora elavult volt; a
  sablonok névelője hibás alakot adott („a olajat"). A prototípus a v1.1 előtti
  viselkedést mutatta.

- **v1.1:** független átnézés (`reviews/ketara-prd-v1.0-cold-review.md`, 27 pont) alapján.
  A 6.3 egyszerre mondta, hogy a „legutóbb használt" csak mentéskor frissül, és hogy az első
  használat után átveszi az alapérték helyét — a Kész gomb feloldja. A 0 g, a ±1 g-os
  kerekítés kudarca, a nem teljesíthető arány mérése és a kcal helye a ⚠ sorrendben
  definiálatlan volt. A fióktörlés és az offline szinkron ütközött, a szinkron-tétel nem
  volt meghatározva. A hozzájárulás-kapu kihagyható volt, visszavonás nem volt leírva. Az
  „arány" két jelentése szétválasztva (a tányérnál „összetétel"). A mentőgombok ⚠ esetén
  ellentmondtak. Hiányzott a tányér átnevezése/törlése, a saját alapanyag
  szerkesztése/törlése, a kategóriák zárt listája, a „sok" eset rögzítés nélkül, a belépés
  másik böngészőben, a megőrzési idő, a korhatár és az adatletöltés (az export „dísz" volt).
  A 7. fejezetben beégetett „2 : 1" volt; az 1. fejezet a kcal-sávot mindig adottnak írta; a
  3-as minimum indoklása ellentmondott a rögzítettek beszámításának; a fiók tartalma négy
  helyen négyféle volt; a „saját alapérték-felülírás" kétértelmű volt; a „csak elgépelésre
  szerkeszthető" keret nem volt kikényszeríthető. A Döntésnapló 08-23-i sora utólag át volt
  írva, és két „A opció" szerepelt; a 8. fejezet nyitott kérdései szét voltak szórva; a 6.4
  ⚠ példájában a zárójel a tányér makróit a tojáséinak mutatta, és a „négy tojás" nem 240 g;
  a „(nyersen)" formátuma eltért a két dokumentumban; a mérés a vágásvonalból, a Keret-
  elhagyás eseménye a 6.8-ból hiányzott.

- **v1.0:** az 5. fejezet „Felhasználói fiók, felhőszinkron" kizárása a fiók és szinkron
  bevezetésével érvényét vesztette, törölve. Az „Edző / kliens szerepek, több
  felhasználó" sor pontosítva: több felhasználó van (nyilvános weboldal), közös fiók nincs.
  A 9.5, 9.9 és 9.11 legolcsóbb tesztje a megfigyelés helyett az analitika.

- **v0.9:** a 6.4-es példák nem következtek egyetlen rögzített szabályból sem (a
  referencia nem volt megadva; a ⚠ példa nem a legkisebb kilógást mutatta, és 42 g olaj
  is elég lett volna 43 helyett). A távolság, a ⚠ sorrend és a kerekítés most definiált, a
  példák ezek szerint újraszámolva. A rögzített tojás jele 📌-ről 📍-re javítva (a kísérőanyag
  jelölése szerint). A 75 g rizses példa keto alapanyagra cserélve. A 40–60 alapanyag
  egyszerre volt nyitott és lezárt kérdés — lezárva.
- **v0.8:** a 6.4-es ✓ példa lehetetlen volt: rizsből, tojásból és olajból a sáv nem
  érhető el (ezt a ⚠ példa maga is kimondja). A példa végigszámolt, a 2 : 1-es
  zsír–fehérje arányt tartó keto számokra cserélve (tojás, brokkoli, olaj), a
  tápértékekkel együtt. A 4. fejezet
  számozása javítva. A 6.1-es nyitott CH-jegyzet törölve (v0.7-ben lezárult). A 6.5-ből
  hiányzott a kötelező kategória. Az alapanyaglista mérete 150–250-ről 40–60-ra javítva.
  A keret nem félévente szerkeszthető, hanem rögzített.
- **v0.6:** a 9.1-es feltételezés bizalma közepesről alacsonyra került. A jelölésmód
  „általános" volta a ketogén gyakorlaton belül értendő, nem a dietetikai gyakorlat
  egészében.
- **v0.4:** a 10. fejezetben a tányér mentésének indoklása pontatlan volt („gyorsítás és
  horgony"). A gyorsítás nem indok, mert a grammok újraszámolódnak.
- **v0.2:** a v0.1 6.4-es példája számszerűen hibás volt („zsír 3 g-mal a sáv alatt",
  miközben az olaj 0 g-ra szorult — ez csak a sáv **fölött** fordulhat elő). Végigszámolt
  példára cserélve.
