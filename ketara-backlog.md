# Ketara — Fejlesztési backlog (alfa) v0.13

*Élő dokumentum. A pipák a haladást mutatják; egy ticket akkor kész, ha a kódja a
`main`-en van, és a CI zöld.*
*Alapja: PRD v1.10, Folyamatok és képernyők v0.28, UX-terv v0.20, Tech terv v0.10.*
*Utolsó frissítés: 2026-12-26 (új E15 — Vonalkód; S3.4: vonalkód és címkés sorok; S3.4 kész, az S15.2 és az S15.6 részben: ketara-app PR #26). Előtte 2026-11-14 (E5 kész: ketara-app PR #7; E6 kész: PR #8; E7 kész és M3: PR #9; E8 kész: PR #10; E9 kész: PR #11; E10 kész: PR #12; 2026-11-15: E11 kész: PR #14, #15; 2026-11-21: új E14 — Interaktív bevezető; 2026-11-28: E13 első storyja, S13.1 — a makrók sorrendje; 2026-11-29: S13.1 kész: ketara-app PR #16; új S13.2, és a felolvasott mértékegységek köre a felhasználó döntése szerint; 2026-12-11: T13.2.3 az „Egy étkezésre" blokk soronként egy értékkel; S13.2 kész: ketara-app PR #17; E14 előtt: T14.6.1 a túra 3. lépésének és a 4. tippnek felolvasott változata, F 7.; E14 kész (a T14.6.2 kivételével): ketara-app PR #19; T14.6.2 kész, az E14 teljes; új S13.3 — a `+ Új tányér` gomb alakja, és kész: ketara-app PR #20; 2026-12-12: új S13.4 — a fő képernyő neve, „Tányér-kalkulátor", és kész: ketara-app PR #21; új S13.5 — a „Kész" helyett „+ Új tányér", és kész: ketara-app PR #22; új S13.6 — a cél-sáv felül, egységes fejléc a Tányéron és a Tányérjaimban, és kész: ketara-app PR #23; új S13.7 — a bevezető megmutatja, hol indítható újra, és kész: ketara-app PR #24; 2026-12-13: új S13.8 — a kereső egyetlen fókuszkerete, és kész: ketara-app PR #25)*

---

## Hogyan olvasd

- **Epic (E)** — egy nagy egység, általában a Tech terv 14. munkasorrendjének egy lépése.
- **Story (S)** — egy felhasználói vagy fejlesztői szempontból értelmes eredmény, „Kész, ha"
  feltétellel. Akkor pipáld ki, ha minden ticketje kész, és a feltétel teljesül.
- **Ticket (T)** — egy PR-nyi munka. Az azonosító (pl. `T2.3.1`) mehet a branch nevébe és a
  commit üzenetbe.
- 👤 = **a te feladatod** (beállítás, döntés, adat), nem kód.
- A hivatkozások: **PRD** = `ketara-prd.md`, **F** = `ketara-folyamatok-kepernyok.md`,
  **UX** = `ketara-ux.md`, **Tech** = `ketara-tech-terv.md`.
- Kód, azonosítók, commitok angolul; felületi szöveg magyarul (Tech 2.).

## Áttekintés

| Epic | Tartalom | Függ | Tech 14. lépés |
|---|---|---|---|
| E0 | Előfeltételek és döntések 👤 | — | előtte |
| E1 | Repó-alap, CI, deploy | E0 | 0 |
| E2 | Megoldó (TS-port, tesztek) | E1 | 1 |
| E3 | Alapanyaglista és konfiguráció | E1 | 2 |
| E4 | Tárolás az eszközön | E1 | 3 |
| E5 | App-váz: állapot, útvonalak, szövegek, alapkomponensek | E1, E4 | 3–4 |
| E6 | Keret és első indítás | E5 | 4 |
| E7 | Tányér: sorok, választó, számolás, rögzítés, csere, ✓ | E2, E3, E5 | 5 |
| E8 | ⚠ panel és helyreállítás | E7 | 6 |
| E9 | Kész, mentés, Tányérjaim | E7 | 7 |
| E10 | Saját alapanyag | E7 | 7 |
| E11 | PWA, offline, iOS-tipp, biztonság | E7 | 8 |
| E12 | Alfa-kiadás és teszt | E6–E11; S12.3: E14 | 9 |
| E13 | Alfa-javítások (az S12.2-ből és az alfa-visszajelzésekből) | E12; S13.1: E6–E10 | 9; S13.1 az E14 előtt |
| E14 | Interaktív bevezető: vezetett első tányér és helyi tippek | E7–E11, S13.1 | 9 előtt (a külső tesztelők előtt) |
| E15 | Vonalkód: beolvasás és keresés | E3, E7, E10, E11 | 9 után |

**Mérföldkövek**

- [x] **M1 — Üres oldal élesben:** E0 (a Pages-hez szükséges része) + E1 kész; a Pages URL-en
  megnyílik a „Ketara" oldal.
- [ ] **M2 — A motor kész:** E2 + E3 kész; a megoldó a prototípussal egyezik, az alapanyaglista
  ellenőrizve.
- [x] **M3 — Első használható tányér:** E4–E7 kész; a PRD 6.4 ✓ példája a képernyőn.
- [x] **M4 — Teljes v1-scope:** E8–E11 kész; a 2. folyamat (ismétlődő étkezés) végigmegy,
  repülőgép-módban is indul.
- [ ] **M5 — Alfa:** E12 és E14 kész; tesztelők használják.

A végleges alapanyaglista (S3.4) az M2 után **párhuzamosan** készülhet; addig az app a
prototípus listájával tesztelhető.

---

## E0 — Előfeltételek és döntések 👤

*Cél: minden, ami nem kód, de a fejlesztést vagy a kiadást blokkolja. Forrás: Tech 11., 12., 15.;
PRD 8.1.*

- [x] **S0.1 — GitHub beállítva a deployhoz** · *Kész, ha:* a `ketara-app` repóból GitHub
  Actions-szel lehet Pages-re deployolni.
  - [x] T0.1.1 👤 GitHub Pro előfizetés a `Izayata` fiókra (privát repóból csak így van Pages).
  - [x] T0.1.2 👤 `ketara-app` → Settings → Pages → *Source: GitHub Actions*.
  - [x] T0.1.3 👤 Branch-védelem a `main`-en: PR kötelező, a CI zöldje kötelező (a CI-job neve
    az E1 után ismert).
  - [ ] T0.1.4 👤 Helyi gépen: Node 26 és pnpm telepítve (`node -v` → v26.x, `pnpm -v`).
    Csak ha helyben is futtatnád az appot; a CI nélküle is működik.
- [x] **S0.2 — Saját domain eldöntve** (Tech 12., 15./1) · *Kész, ha:* tudjuk, marad-e a
  `izayata.github.io/ketara-app`, vagy saját domain jön. **A külső tesztelők előtt kell**, mert
  a tárolt adat a címhez kötött.
  - [x] T0.2.1 👤 Döntés: kell-e saját domain, és mi legyen. → **Egyelőre nem** (2026-11-13); az alfa a `izayata.github.io/ketara-app` címen fut.
  - [x] ~~T0.2.2 👤 Ha igen: domain megvásárlása, DNS-rekordok a Pages-hez.~~ Nem kell.
  - [x] ~~T0.2.3 Ha igen: `CNAME` a buildbe, Vite `base` átállítása `/`-re (Tech 9.).~~ Nem kell.
  - *Ha később mégis jön domain: a tesztelők addigi adatai a régi címen maradnak (Tech 12.).*
- [ ] **S0.3 — Dietetikusi átnézés** (PRD 8.1/1–2, Tech 15./2) · *Kész, ha:* a küszöbök, a
  figyelmeztetés szövege és a szénhidrát-értelmezés megerősítve. Nem blokkolja a fejlesztést,
  csak az alfát (E12).
  - [ ] T0.3.1 👤 A Keret-ellenőrzés küszöbei (1200 kcal, 50 g fehérje, 10%) megerősítve vagy
    lecserélve → `data/config.json`.
  - [ ] T0.3.2 👤 Az egészségügyi figyelmeztetés szövege jóváhagyva → `src/texts/hu.ts`.
  - [x] T0.3.3 👤 Nettó vagy teljes szénhidrát? → **Rosttal együtt** (2026-11-13), mert az orvos
    ezt nézi; a Tech terv v0.2 5.1 szerint.
  - [x] T0.3.5 👤 Saját alapanyag: kell-e „Rost” mező? → **Nem, csak egy emlékeztető sor** a
    szénhidrát alatt (2026-11-13; PRD 6.5, Folyamatok 6.2, T10.1.5).
  - [ ] T0.3.4 👤 A kategória-alapértékek (100 / 10 / 100 / 30 / 50 / 50 g) rendben vannak-e.
- [x] **S0.4 — Alfa-tesztelők** (PRD 8.1/3, Tech 15./3) · *Kész, ha:* megvan 3–5 ketogén
  étrendet követő tesztelő és egy időpont.
  - [x] T0.4.1 👤 Tesztelők kiválasztása és megkeresése.

---

## E1 — Repó-alap, CI, deploy

*Cél: üres, de élesben futó React-app minden minőségi kapuval. Forrás: Tech 3., 4., 11.*

- [x] **S1.1 — Projekt felállítása** · *Kész, ha:* `pnpm dev` egy „Ketara" oldalt mutat, a
  mappaszerkezet a Tech 4. szerinti.
  - [x] T1.1.1 Vite + React 19 + TypeScript (`strict`), pnpm; a Tech 4. mappaszerkezete üres
    `index.ts`-ekkel (`src/solver`, `src/domain`, `src/data`, `src/storage`, `src/texts`,
    `src/ui`, `data/`, `scripts/`, `tests/`).
  - [x] T1.1.2 ESLint + Prettier; `tsc --noEmit` script.
  - [x] T1.1.3 ESLint import-szabály a rétegekre: a `solver` semmit nem importál, a `domain` nem
    importál Reactot és böngésző-API-t, csak a `storage` nyúl a `localStorage`-hoz (Tech 3.).
  - [x] T1.1.4 Vite `base: '/ketara-app/'`; `lang="hu"` az `index.html`-ben.
  - [x] T1.1.5 README lecserélése: a félretett Cloudflare-terv helyett az alfa-terv, a
    dokumentumok aktuális verzióival (Tech 13.).
  - [x] T1.1.6 Verziók rögzítése: **Node 26** (Active LTS 2027 októberéig) a `.nvmrc`-ben és a
    `package.json` `engines.node` mezőjében (`>=26 <27`); **pnpm** pontos verzióval a
    `packageManager` mezőben. A Node 25-től a Corepack nem része a Node-nak, ezért a pnpm-et
    külön kell telepíteni (helyben `npm i -g pnpm`, a CI-ban `pnpm/action-setup`).
  - [x] T1.1.7 `pnpm-lock.yaml` commitolva (a `.gitignore` nem zárja ki); a CI
    `pnpm install --frozen-lockfile`-lal telepít, így eltérő lockfile-nál elbukik. A
    `.gitignore` Cloudflare-részének törlése (a félretett tervből maradt).
- [x] **S1.2 — Teszt-keretrendszer** · *Kész, ha:* `pnpm test` és `pnpm e2e` fut egy-egy
  mintateszttel.
  - [x] T1.2.1 Vitest + fast-check; egy mintateszt.
  - [x] T1.2.2 Playwright mobil nézettel (pl. Pixel 7 és iPhone 14 emuláció) a buildelt appon
    (`vite preview`); egy mintateszt.
- [x] **S1.3 — CI minden PR-on** · *Kész, ha:* egy hibás PR piros, egy jó zöld.
  - [x] T1.3.1 `.github/workflows/ci.yml`: Node a `.nvmrc`-ből (`actions/setup-node`), pnpm
    (`pnpm/action-setup`), `pnpm install --frozen-lockfile` → `tsc` → ESLint → (később `validate-data`) →
    Vitest → `vite build` → Playwright (Tech 11.).
  - [x] T1.3.2 pnpm-cache a CI-ban, hogy gyors maradjon.
  - [x] T1.3.3 👤 Az első CI-futás után a CI-job felvétele kötelező ellenőrzésként a `main` védelmébe (T0.1.3 második fele).
- [x] **S1.4 — Deploy a `main`-ről** · *Kész, ha:* merge után pár percen belül az új verzió a
  Pages URL-en van. (Függ: S0.1.)
  - [x] T1.4.1 `.github/workflows/deploy.yml`: build → `actions/upload-pages-artifact` →
    `actions/deploy-pages`.
  - [x] T1.4.2 Verzió és commit-hash a buildbe (`package.json` `0.x` + rövid hash, Vite
    `define`) (Tech 11.).
- [x] **S1.5 — Karbantartás** · *Kész, ha:* a Dependabot havonta nyit PR-t.
  - [x] T1.5.1 `.github/dependabot.yml` (npm + GitHub Actions, havonta).

---

## E2 — Megoldó (TS-port)

*Cél: a prototípus megoldója TypeScriptben, viselkedésváltozás nélkül, bizonyítottan.
Forrás: PRD 6.3–6.4, Tech 6.*

*Tesztszintek az E2-ben: egységtesztek modulonként (S2.2), a modulokat együtt futtató példa-,
orákulum- és tulajdonság-tesztek (S2.3–S2.5), benchmark (S2.6). Felületi (Playwright) teszt az
E2-ben nincs, mert még nincs felület; ezek az S7.7, S8.5 és S9.5.*

- [x] **S2.1 — Típusok és a tiszta interfész** · *Kész, ha:* a megoldó bemenete és kimenete
  tiszta adat, globális állapot nélkül.
  - [x] T2.1.1 Típusok: `SolverItem` (id, makrók 100 g-ra, referencia, rögzített gramm),
    `MealTarget` (sávok, arány, opcionális kcal-sáv), `SolverResult` (grammok, kiértékelés,
    státusz, okok, feloldás-javaslatok).
  - [x] T2.1.2 `MealTarget` számítása a napi keretből (napi sáv ÷ étkezésszám, pontos értékkel;
    PRD 6.1).
- [x] **S2.2 — A modulok portja** (Tech 6.1, 6.4/2) · *Kész, ha:* minden modul átkerült, és
  **minden modulnak saját egységteszt-fájlja van** (`tests/solver/unit/<modul>.test.ts`), amely
  a modult közvetlenül hívja, nem csak a `solvePlate`-en keresztül, és zöld. Minden ticket
  „Egységteszt" sora a minimum.
  - [x] T2.2.1 `simplex.ts`: kétfázisú szimplex, Bland-szabály, `≤ / ≥ / =` sorok, `1e-9` tűrés.
    *Egységteszt:* ismert optimum `≤`, `≥` és `=` sorokkal; negatív jobb oldal; nem megoldható
    és nem korlátos → `null`; redundáns egyenlőség (mesterséges változó kivezetése); Bland
    belépő és kilépő szabálya (holtversenynél rögzített csúcs; degenerált példán nem ciklizál);
    a bemenet nem változik.
  - [x] T2.2.2 `evaluate.ts`: makrók, kcal (4/4/9), arány, kilógás grammban egy grammkiosztásra.
    *Egységteszt:* összegek 100 g-ra, kcal 4/4/9, kilógás és hiány makrónként, a hiányzó zsír
    az arányhoz, `1e-9` alatti zaj nulla, fehérje nélkül az arány végtelen, a kcal nem dönt a
    sávról, a referencia-távolság csak a nem rögzített sorokra számol.
  - [x] T2.2.3 `stages.ts`: sávon belüli LP (minden szabad sor ≥ 1 g), kcal mint puha feltétel
    (előbb kcal-lal, aztán nélküle); a ⚠ ág a 0 g-os halmazokkal, a legkevesebbtől; a halmazok
    közül az arány → kilógás → 0 g-os sorok száma → referencia sorrend dönt.
    *Egységteszt:* sávon belüli törtgrammos tányér, minden szabad sor ≥ 1 g; kcal-mód `null`,
    ha a kcal nem teljesíthető, és a kcal-sávon belül marad, ha igen; ⚠ mód előbb az arányt,
    aztán a kilógást csökkenti; a 0 g-os halmaz sora 0 g; döntetlennél a korábbi sor marad a
    referenciánál; azonos arány és kilógás mellett a ⚠ ág a kevesebb 0 g-os sort választja, és
    az azonos méretű halmazokat is mind megnézi.
  - [x] T2.2.4 `compare.ts`: a ⚠-sorrend kulcsa (arány → kilógás → 0 g-os sorok → sávon belül:
    kcal → referencia → sorrend szerinti döntetlen; PRD 6.1, 6.3).
    *Egységteszt:* a kulcs elemeinek sorrendje és egymás előtti elsőbbsége; a kcal csak sávon
    belül számít; a 0 g-os sor a sávon belüli tányért is hátrébb sorolja; a `less` szigorú
    (döntetlennél a korábbi marad); hat tizedesre kerekítés.
  - [x] T2.2.5 `rounding.ts`: egész grammra kerekítés, ±1 g, majd ±2 g keresés; ha így sincs
    sávon belüli, ⚠ a kerekítés okával.
    *Egységteszt:* sima kerekítés megmarad, ha sávon belüli; ±1 g javít; ±2 g sem segít → nem
    sávon belüli, és ±1 g-os sávon belüli találat után nincs ±2 g-os keresés; a rögzített gramm
    nem változik, a 0 g-os sor 0 marad, a többi ≥ 1 g; ha a kerekítés gyorsított pontozót
    használ, az véletlen bemeneten ugyanazt adja, mint a sima `evaluate` + kulcs keresés.
  - [x] T2.2.6 `solvePlate.ts`: teljes futás — 3 alatt nem számol; minden rögzítve →
    kiértékelés; egyenkénti feloldás-előzetes rögzítésenként; „mindet feloldva" előzetes, ha
    egyik sem hoz sávba (PRD 6.4).
    *Egységteszt:* minden ág (3 alatt nem számol, 3-mal igen; minden rögzítve ✓ és ⚠; ✓; ⚠
    rögzítés nélkül; egy rögzítés zsákutcával; több rögzítés „mindet feloldva" előzetessel, és
    anélkül, ha egy feloldás elég); a kerekítés mint ok csak akkor, ha az LP sávon belüli volt;
    a kcal-sávot előbb próbálja; 0 g-os sorral sosem ✓; egyforma feloldásoknál a korábbi rögzítést ajánlja; két
    egyforma sornál a korábbi marad a referenciánál, és a sorok cseréje csak ezt cseréli fel;
    a rögzített gramm az előzetesekben sem változik.
  - [x] T2.2.7 `mealTarget.ts` (T2.1.2): *Egységteszt:* napi sáv ÷ étkezésszám mindkét határra,
    pontos értékkel (70 ÷ 3); kcal-sáv nélkül `null`; az arány-minimum változatlan.
  - [x] T2.2.8 *Egységtesztek ereje:* a `pnpm mutate:solver` (`scripts/mutate-solver.mjs`)
    rögzített listájának minden szándékos egysoros hibáját (jelenleg 31; pl. Bland kilépő
    szabályának elhagyása, a feloldás-döntetlen megfordítása) legalább egy egységteszt elkapja.
    Itt egységteszt csak a `tests/solver/unit/` fájlja; a példa-, orákulum- és
    tulajdonság-tesztek nem számítanak. A futás eredménysora („31/31 mutations caught …") a PR
    leírásába kerül. Új modul vagy új szabály esetén a lista is bővül; ami nem változtat a
    viselkedésen (egyenértékű hiba), nem kerül a listába, csak megjegyzésként.
- [x] **S2.3 — A PRD példái mint tesztek** (Tech 6.4/1) · *Kész, ha:* a dokumentumok minden
  számszerű példája rögzített tesztként zöld.
  - [x] T2.3.1 PRD 6.4 ✓ példa: 137 g tojás / 100 g brokkoli / 31 g olaj; CH 8,0 · Fe 20,1 ·
    Zs 45,1 · 2,2 : 1.
  - [x] T2.3.2 PRD 6.4 ⚠ példa: 240 g rögzített tojás → 48 g brokkoli / 39 g olaj, fehérje
    6,6 g-mal fölötte; az előzetes a ✓ példát adja.
  - [x] T2.3.3 A Folyamatok 5. fejezetének összes számszerű vázlata.
  - [x] T2.3.4 A PRD 7. peremesetei, amelyek számot adnak (0 g-ra szorulás, kerekítés miatti ⚠,
    kcal-megjegyzés, minden rögzítve).
- [x] **S2.4 — Orákulum-teszt** (Tech 6.4/3) · *Kész, ha:* több ezer véletlen tányéron a TS-port
  grammra pontosan egyezik a prototípussal.
  - [x] T2.4.1 A prototípus `solver.js`-ének bemásolása `tests/oracle/`-be (forrás: projekt
    mappa `ux/prototipus/src/solver.js`; a `ketara-artifacts` repóban nincs benne), változtatás
    nélkül, a forrás és a dátum megjelölésével.
  - [x] T2.4.2 Véletlen tányér-generátor: 3–8 alapanyag, véletlen keret, véletlen rögzítések,
    kcal-sávval és anélkül; rögzített seed, hogy egy hiba újrajátszható legyen.
  - [x] T2.4.3 Összevetés: grammok, státusz, ⚠-okok, feloldás-javaslat. Eltérésnél a teszt
    kiírja a bemenetet.
- [x] **S2.5 — Tulajdonság-alapú tesztek** (Tech 6.4/4) · *Kész, ha:* a fast-check tesztek
  zöldek.
  - [x] T2.5.1 ✓ esetén minden makró és az arány a sávon belül van a kiírt egész grammokon.
  - [x] T2.5.2 Sávon belül minden szabad sor ≥ 1 g; nincs negatív gramm; a rögzített gramm nem
    változik.
  - [x] T2.5.3 Determinizmus: ugyanarra a bemenetre ugyanaz a kimenet (PRD 6.5).
- [ ] **S2.6 — Teljesítmény** (Tech 6.3) · *Kész, ha:* a legrosszabb eset (8 alapanyag, több
  rögzítés, ⚠; a tippekkel együtt, amint azok elkészülnek az E8-ban) a CI-ban mérve belefér a
  keretbe. *2026-11-13-i mérés (ketara-app PR #3):* a legrosszabb eset kb. 230–300 ms, a cél
  nem teljesül, ezért a T2.6.2 szükséges (az E7-tel, amikor a felület először hívja a
  megoldót); a PR #3 600 ms-os korlátja csak regresszió-őr, nem ez a küszöb.
  - [ ] T2.6.1 Benchmark-teszt a CI-ban; cél: egy teljes újraszámolás 50 ms alatt egy
    középkategóriás telefonon (a CI-gépen ennek megfelelő, szigorúbb küszöb).
  - [x] T2.6.2 *Csak ha a cél nem teljesül:* a megoldó Web Workerbe burkolása.

  *T2.6.2 kész: ketara-app PR #13 (TD-2, 5 review-kör). A megoldó és a ⚠-tippek próbái
  Web Workerben futnak; a sorok azonnal frissülnek, az előző eredmény halványítva látszik,
  amíg az új megérkezik, a Kész és a mentés addig vár. Az S2.6 és a T2.6.1 nyitva marad: a
  megoldó maga még mindig lassabb az 50 ms-os célnál, csak már nem a fő szálon fut.*

---

## E3 — Alapanyaglista és konfiguráció

*Cél: a gondozott lista és a konfiguráció JSON-ban, ellenőrizve, a buildbe fordítva.
Forrás: PRD 4.2, 6.1, 6.3; Tech 5.*

- [x] **S3.1 — Formátum és típusok** · *Kész, ha:* a TS-típusok a Tech 5.1–5.2 mezőit írják le,
  és a buildbe importálható a lista.
  - [x] T3.1.1 `src/data/types.ts`: `Ingredient` (id, name, accusative, category, kcal, protein,
    fat, carbohydrate, defaultGrams?, sample?, source, retired?), `IngredientList` (version,
    updated, items).
  - [x] T3.1.2 `data/config.json` + típus: a hat kategória (azonosító, magyar név, alapérték),
    a Keret gyanús-érték küszöbei, az arány alapértéke (2), a tányéronkénti maximum (8) (Tech 5.4).
  - [x] T3.1.3 Betöltő: a lista és a konfiguráció `import`-tal a buildbe, a kivezetett tételek
    szűrése a választóhoz.
- [x] **S3.2 — Ellenőrző szkript** (Tech 5.5) · *Kész, ha:* a `pnpm validate-data` minden
  szabályt ellenőriz, és a CI-ban fut.
  - [x] T3.2.1 Kötelező mezők, 0–100 közötti számok, `carbohydrate + protein + fat ≤ 100`.
  - [x] T3.2.2 Egyedi, `kebab-case` id-k; egyedi nevek (kis- és nagybetűtől függetlenül);
    létező kategória; kategóriánként pontosan egy nem kivezetett `sample`.
  - [x] T3.2.3 Eltűnt id tiltása: összevetés a `main` ág fájljával (id nem törölhető, csak
    `retired`).
  - [x] T3.2.4 Figyelmeztetések (nem hiba): 4/4/9-es kcal 15%-nál jobban eltér a tárolttól;
    40 alatti vagy 60 feletti tételszám; a `version` nem nőtt, pedig a tartalom változott.
  - [x] T3.2.5 Bekötés a `ci.yml`-be.
- [x] **S3.3 — Kiinduló lista a prototípusból** · *Kész, ha:* a prototípus 40 tétele JSON-ban,
  a validálás zöld (figyelmeztetés lehet).
  - [x] T3.3.1 A prototípus alapanyagainak átírása az új formátumba (id, tárgyeset, kategória,
    felülírás); a hiányzó `source.fdcId` mezők jelölése, hogy a végleges lista pótolja.
  - [x] T3.3.2 Rövid leírás a repóban (`data/README.md`): a mezők, a szabályok (id soha nem
    változik, törlés helyett `retired`, verzióemelés), hogyan futtasd a validálást.
- [x] **S3.4 — A végleges alapanyaglista 👤** (PRD 4.2) · *Kész, ha:* kb. 150 tétel (kb. 80 alap USDA FDC
  forrással, kb. 70 csomagolt a címkéről, E15), a validálás figyelmeztetés nélkül zöld, a lista PR-ral a `main`-en.
  - [x] T3.4.1 👤 A tételek kiválasztása: keto-súlypont, mind a hat kategória lefedve.
  - [x] T3.4.2 👤 Tápértékek a USDA FoodData Centralból, nyers értékek, 100 g-ra; `fdcId` minden
    tételnél. A `carbohydrate` = „Carbohydrate, by difference” változatlanul (rosttal
    együtt, Tech 5.1). Olyan rekordot válassz, amelyben ez megvan.
  - [x] T3.4.3 👤 Magyar név és tárgyeset; egyedi alapérték-felülírás, ahol a kategória
    alapértéke nyilvánvalóan rossz (pl. saláta 50 g).
  - [x] T3.4.4 👤 Kategóriánként egy mintaalapanyag (`sample`) kijelölése (a ⚠-tippekhez, PRD 6.4).
  - [x] T3.4.5 👤 Vonalkódok szövegként (8 vagy 13 számjegy); minden
    vonalkódos termék saját sor, a márka külön oszlopban; több kód csak kiszerelésekhez; a 2-vel kezdődő
    13 jegyű (kimért áru) kimarad. Címkés soroknál a szénhidrát és a rost külön, ahogy a
    csomagoláson áll (Tech 5.1). A fájlba írás előtt az S15.2 kell.
  - *Kész: ketara-app PR #26 (2026-12-27), 151 tétel: 83 alap, 68 csomagolt.*

---

## E4 — Tárolás az eszközön

*Cél: minden felhasználói adat a `localStorage`-ban, verziózott sémával. Forrás: PRD 6.6,
Tech 7.*

- [x] **S4.1 — Séma és store** · *Kész, ha:* az állapot egy kulcs alatt mentődik és töltődik
  vissza, tesztekkel.
  - [x] T4.1.1 `src/storage/schema.ts`: `StoredState` (`schemaVersion`, `keret`,
    `customIngredients`, `plates`, `lastUsed`, `currentPlate`, `ui`) (Tech 7.2).
  - [x] T4.1.2 `src/storage/store.ts`: interfész (`load`, `save`, `subscribe`) és
    `localStorage`-implementáció a `ketara` kulcson; memóriás implementáció a tesztekhez.
  - [x] T4.1.3 Sérült vagy ismeretlen adat kezelése: nem omlik össze, a hibás részt eldobja, a
    többit megtartja.
- [x] **S4.2 — Migrációk** · *Kész, ha:* van migrációs lánc, és egy próba-migráció tesztje zöld.
  - [x] T4.2.1 `src/storage/migrations.ts`: `schemaVersion` szerinti sorrendes migrálás,
    visszafelé nem.
- [x] **S4.3 — Robusztusság** · *Kész, ha:* két fül, letiltott tárolás és tartós tárolás kérése
  működik.
  - [x] T4.3.1 Két nyitott fül: a `storage` esemény újratölti az állapotot; az utolsó írás nyer
    (Tech 7.3).
  - [x] T4.3.2 Ha az írás hibát dob (privát böngészés): memóriában fut tovább, és jelzi a UI-nak
    (a sáv: S11.4) (PRD 6.6, Tech 7.4).
  - [x] T4.3.3 `navigator.storage.persist()` első indításkor (Tech 7.5).
- [x] **S4.4 — Hivatkozások épsége** · *Kész, ha:* eltűnt alapanyagra hivatkozó tányér nem
  omlik össze.
  - [x] T4.4.1 Ismeretlen vagy kivezetett `ingredientId` a tányérban: a kivezetett működik tovább,
    az ismeretlen kimarad, és a tányér hiányos állapotban nyílik (PRD 6.5, Tech 7.2).

---

## E5 — App-váz

*Cél: állapotkezelés, útvonalak, szövegek, formázás és a közös UI-elemek, mielőtt a képernyők
jönnek. Forrás: Tech 3., 9., 10.; UX 2., 3., 9.*

*Kész: ketara-app PR #7 (négy független átnézés után). Eltérések és előrehozott munka:*
- *Új réteg: `src/state/` (tiszta reducer, React nélkül), Tech 3.*
- *Saját hash-router (`src/ui/navigation/`), nem `react-router`; a döntés a Tech 9.-ben.*
- *Rendszerbetű, ahogy a T5.4.1 kéri; iOS-en a rendszer betűméretét követi.*
- *A reducer már tartalmazza a T7.1.1 (referencia-sorrend), a T7.1.2 („legutóbb használt"
  csak Kész/mentés/frissítés) és a T7.6.1 (`currentPlate` mentése) logikáját; az E7-ben ezeket
  a képernyő köti be, és ott kapnak pipát.*
- *Négy új szöveg került a Folyamatok 7.-be (csere visszavonása, három tárolási sáv).*
- *Az E7 elején javítandó (4. átnézés, N4-1, N4-2): egy alsó lapról indított navigáció és egy
  ~10 ms-on belüli vissza-gomb kiléptet az appból; a lap megnyitása után megjelenő tárolási
  sáv nem lesz `inert`.*

- [x] **S5.1 — Állapot** · *Kész, ha:* egy store kezeli az app állapotát, és minden változás
  kiíródik.
  - [x] T5.1.1 `useReducer` + context; akciók a domain-műveletekre (Keret mentése, sor
    hozzáadása, rögzítés, csere, Kész, mentés…).
  - [x] T5.1.2 Írás a store-ba minden változás után; a visszavonható törlés ~5 mp-ig csak
    memóriában vár (Tech 7.2).
  - [x] T5.1.3 Újraszámolás minden tányér-változásra (megoldó hívása a reducerből vagy egy
    effectből, egy helyen).
- [x] **S5.2 — Útvonalak** (Tech 9.) · *Kész, ha:* a hash-útvonalak működnek, és az Android
  vissza-gomb az alsó lapot zárja be, nem az appot.
  - [x] T5.2.1 Hash-router (`#/`, `#/tanyerjaim`, `#/keret`, `#/sajat`, `#/sajat/:id`); döntés
    `react-router` vagy kis saját megoldás között.
  - [x] T5.2.2 Alsó lap megnyitása history-bejegyzést tesz le; vissza → a lap bezárul.
  - [x] T5.2.3 Első indítás: ha nincs keret, a Keret nyílik (F 3.).
- [x] **S5.3 — Szövegek és formázás** (Tech 10.) · *Kész, ha:* minden felületi szöveg a
  `hu.ts`-ben van, és a formázók tesztjei zöldek.
  - [x] T5.3.1 `src/texts/hu.ts`: a Folyamatok 7. táblázatának minden sora, sablonfüggvényként a
    változókkal ({Alapanyag}, {n,n}, {min} …).
  - [x] T5.3.2 `src/domain/format.ts`: tizedesvessző (`Intl.NumberFormat('hu-HU')`), egy
    tizedes a makróknál, egész számnál tizedes nélkül a célnál („23,3", „20"); a kilógás minimum
    „0,1 g"; arány „2,2 : 1"; sáv „5–10".
  - [x] T5.3.3 A „(nyersen)" egyetlen formája egy helyen: sorban, mondatban, felsorolás végén
    (PRD 7.).
  - [x] T5.3.4 Ékezet- és kisbetű-független keresés, `localeCompare(…, 'hu')` rendezés.
- [x] **S5.4 — Vizuális alap és közös komponensek** (UX 9.) · *Kész, ha:* a képernyők ezekből
  épülnek, és a prototípus kinézetét adják.
  - [x] T5.4.1 Design-tokenek CSS-változókban a prototípusból (törtfehér, grafit, mélyzöld
    akcentus, borostyán ⚠, nincs piros); rendszerbetű, táblázatos számjegyek; méretek
    (24 / 17 / 15 / 14).
  - [x] T5.4.2 Elrendezés: egy oszlop, asztali gépen középre igazítva; álló tájolás (UX 2.).
  - [x] T5.4.3 `BottomSheet` komponens (fejléc, ✕, görgethető tartalom, fókuszkezelés).
  - [x] T5.4.4 `UndoSnackbar`: 5 mp-es sáv „Visszavonás" gombbal, és rövid visszajelzések
    („Mentve: …", „Megjegyeztem. …").
  - [x] T5.4.5 `ConfirmSheet` a három megerősítő kérdéshez (UX 8.2).
  - [x] T5.4.6 Számmező: `inputmode="decimal"`, vessző és pont is elfogadott.
  - [x] T5.4.7 Akadálymentesség: valódi gombok és címkék, 44 px érintési cél, a rendszer
    betűméretének követése.

---

## E6 — Keret és első indítás

*Cél: a felhasználó egyszer beírja a dietetikus számait, és látja az étkezési célt.
Forrás: PRD 6.1, 6.7; F 3., 6.4; UX 8.*

*Kész: ketara-app PR #8 (öt független átnézés után). Eltérések:*
- *A gyanús érték kérdése megnevezi a sávot („A fehérjesáv teteje alacsonyabb…", „A zsírsáv
  nagyon szűk…"), és a „Biztosan így van a papíron?" egyszer, a végén szerepel (F 7.).*
- *Négy mező-hibaszöveg a prototípusból; az étkezésszám 1–10 lehet.*
- *Egy sor hibája akkor jelenik meg, ha a felhasználó elhagyta a sort (nem gépelés közben). A
  halvány Mentés megnyomható: ilyenkor minden hibát mutat, és a javítandó mezőre ugrik.*
- *Nincs „Keret mentve." visszajelzés; az új sáv a fejlécben látszik.*
- *Fejléc: „Étkezési cél" felirat a cél-sáv fölött. Reszponzív ellenőrzés: 320/360 px-en 200%-os
  betűmérettel sincs vízszintes görgetés (e2e).*
- *Készüléken még nem ellenőrzött: a VoiceOver/TalkBack felolvassa-e a mezőt a halvány Mentés
  megnyomása után (alfa-tesztelőkkel).*

- [x] **S6.1 — A Keret képernyő** · *Kész, ha:* a Keret kitölthető, menthető, újranyitva a
  mentett értékekkel jön.
  - [x] T6.1.1 Mezők párban (CH, fehérje, zsír, kcal alsó–felső), étkezésszám, arány (csak a
    zsír oldala, alapérték 2); „Tovább" a következő mezőre ugrik.
  - [x] T6.1.2 A kcal-sáv opcionális, fölötte: „Ha a papíron van."
  - [x] T6.1.3 „Egy étkezésre ez jön ki:" blokk élőben frissül gépelés közben.
  - [x] T6.1.4 Első indításkor fölül a bevezető mondat, a gomb `Ez stimmel, kezdjük`; később
    `Mentés`.
  - [x] T6.1.5 Alul a figyelmeztetés egy sorban, és a verziósor: „Ketara {verzió} ·
    Alapanyaglista: {n}. változat" (Tech 11.).
- [x] **S6.2 — Keret-ellenőrzés** (`src/domain/keret.ts`) · *Kész, ha:* a logikai hibák nem
  menthetők, a gyanús értékekre egyszer visszakérdez; tesztekkel.
  - [x] T6.2.1 Logikai hiba: alsó > felső; zsírsáv teteje < {min} × fehérjesáv alja. A hibás sor
    alatt borostyán szöveg, mentés tiltva.
  - [x] T6.2.2 Gyanús érték a `config.json` küszöbeivel (kcal felső < 1200, ha van; fehérje felső
    < 50 g; sávszélesség < a felső 10%-a): párbeszéd `Igen, így van` / `Javítom`, alacsony és
    szűk változattal.
- [x] **S6.3 — Első indítás végig** · *Kész, ha:* üres böngészőben a Keret → üres Tányér út
  végigmegy (e2e teszt).
  - [x] T6.3.1 Mentés után üres Tányér a `+ Alapanyag` és a nagy `Tányérjaim` gombbal (F 5.1).
  - [x] T6.3.2 A fejléc cél-sávja (CH · Fe · Zs ⚙) a Keretet nyitja (UX 3.).
  - [x] T6.3.3 Playwright: első indítás → Keret → Tányér.

---

## E7 — Tányér: sorok, választó, számolás, rögzítés, csere, ✓

*Cél: a termék fő útja a ✓ ágig. Forrás: PRD 6.2, 6.2b, 6.3; F 1., 5.1–5.3, 5.5, 6.1;
UX 4.1–4.5, 4.7, 5.*

- [x] **S7.1 — A referencia** (`src/domain/reference.ts`) · *Kész, ha:* a referencia forrásának
  sorrendje tesztelve.
  - [x] T7.1.1 Sorrend: mentett tányér tárolt grammja → „legutóbb használt" → egyedi felülírás →
    kategória-alapérték (PRD 6.3).
  - [x] T7.1.2 A „legutóbb használt" frissítése: csak Kész, Tányér mentése, frissítés és Mentés új
    néven; 0 g nem írja felül; a sima újraszámolás nem.
- [x] **S7.2 — A Tányér képernyő állapotai** · *Kész, ha:* üres, alulhatározott, sávon belüli és
  minden rögzített állapot a Folyamatok 5. szerint jelenik meg.
  - [x] T7.2.1 Zónák: fejléc (Tányérjaim · név · cél-sáv), sorok, `+ Alapanyag`, makrósor,
    a képernyő aljához tapadó eredménypanel (UX 4.1).
  - [x] T7.2.2 Üres állapot (F 5.1) és alulhatározott: „— g", „Még egy / két alapanyag kell a
    számoláshoz." (F 5.2).
  - [x] T7.2.3 Sor: név, kategória, gramm + „(nyersen)", táblázatos számjegyek; 0 g borostyánnal;
    képernyőolvasó-szöveg (UX 4.2, 9.).
  - [x] T7.2.4 Felvillanás 1 mp-ig, ha egy gramm megváltozott újraszámolás után.
  - [x] T7.2.5 Makrósor minden állapotban: CH · Fe · Zs · arány; sávon kívül borostyán + ↑/↓
    (UX 4.4).
  - [x] T7.2.6 ✓ eredménypanel: „Minden érték a sávon belül.", kcal-megjegyzés, ha kell; gombok
    `Tányér mentése` és `Kész` (a mentés helye az E9-ben teljes).
  - [x] T7.2.7 Minden rögzítve: kiértékelés ✓/⚠ címsorral, „Nincs mit kiszámolni — minden adag
    rögzítve." (F 5.5, UX 4.7).
- [x] **S7.3 — Alapanyag-választó** (alsó lap) · *Kész, ha:* több alapanyag egy menetben
  felvehető, a 8-as korlát működik.
  - [x] T7.3.1 Legutóbb használt (max. 8 chip), a hat kategória helyben kinyíló listával.
  - [x] T7.3.2 Keresés (nem kap automatikusan fókuszt); állapotok: üres, találatok, nincs találat
    („Felviszed sajátként?" → a beírt szöveg a névmezőbe, E10). *A „+ Saját alapanyag" gomb
    megvan; a saját alapanyag lapja és a szöveg átadása az E10-ben jön.*
  - [x] T7.3.3 Többes választás pipával, `Hozzáadás ({n})`; a tányéron lévők halványan, pipával.
  - [x] T7.3.4 8 alapanyagnál a többi halvány, és a korlát szövege látszik (PRD 6.2).
  - [x] T7.3.5 A választó egy adott kategórián nyitva is indítható, fejléc-sorral (a ⚠-hoz, E8).
- [x] **S7.4 — Rögzítés** · *Kész, ha:* ikonnal és grammbeírással is rögzíthető, a megoldó köré
  számol.
  - [x] T7.4.1 ◯ / 🔒 ikon: koppintás rögzíti a jelenlegi grammot, újabb feloldja; rögzítettnél
    félkövér, akcentusszínű gramm és „rögzítve" (UX 4.2).
  - [x] T7.4.2 A gramm beírása soron belül, numerikus billentyűzettel; jóváhagyáskor rögzít.
- [x] **S7.5 — Sor-műveletek és csere** · *Kész, ha:* törlés és csere visszavonható, a csere
  leveszi a rögzítést.
  - [x] T7.5.1 Sor-műveletek lap a névre koppintva: `Rögzítés` / `Feloldás` · `Csere` · `Törlés`.
  - [x] T7.5.2 Törlés visszavonással („Törölve: {Alapanyag}. Visszavonás").
  - [x] T7.5.3 Csere-lap: a kategória tagjai a tányéron lévők nélkül; csere helyben, a sor
    sorrendje marad; az új alapanyag a saját referenciájáról indul (PRD 6.2b).
  - [x] T7.5.4 Rögzített sor cseréje: „A rögzítés lekerült, mert az alapanyag változott." +
    Visszavonás.
  - [x] T7.5.5 „Másik kategóriából…": a sor törlődik, a választó minden kategóriával nyílik.
- [x] **S7.6 — Az aktuális tányér megmarad** (PRD 6.6) · *Kész, ha:* bezárás és újranyitás után
  ugyanaz a tányér vár, a rögzítésekkel.
  - [x] T7.6.1 `currentPlate` mentése minden változáskor, visszatöltés induláskor.
- [x] **S7.7 — E2E: a ✓ példa** · *Kész, ha:* a Playwright-teszt a PRD 6.4 ✓ példáját a
  képernyőn látja (137 / 100 / 31 g).
  - [x] T7.7.1 Playwright: Keret → tojás, brokkoli, olaj → ✓ és a grammok.

*E7 kész: ketara-app PR #9 (7 review-kör). Ismert, nem javított: TD-1 a ketara-app
`tech-debt.md`-ben (ritka kerekítési ⚠, Kész után 1 g eltolódás). A T2.6.2 (Web Worker)
nyitva maradt; 2026-11-15-én elkészült (ketara-app PR #13).*

---

## E8 — ⚠ panel és helyreállítás

*Cél: ⚠ esetén a termék megmondja, mi csúszik ki, miért, és melyik lépés visz vissza.
Forrás: PRD 6.4, 7.; F 1., 5.4, 7.; UX 4.6, 4.7.*

- [x] **S8.1 — A ⚠ sorai** · *Kész, ha:* a ⚠ sorai a rögzített sorrendben, mindegyik egyszer,
  helyes szöveggel jelennek meg; tesztekkel.
  - [x] T8.1.1 Sorrend: arány → kilógó makrók (grammban nagyobb elöl) → 0 g → kerekítés → kcal;
    az első a címsor (félkövér, borostyán).
  - [x] T8.1.2 Ok-mondat, ha a rögzítés az ok: felső és alsó él szövege (F 7.).
  - [x] T8.1.3 0 g-ra szorult sor és a kerekítés-ok szövege.
- [x] **S8.2 — Feloldás és előzetes** · *Kész, ha:* a ⚠ példa (240 g rögzített tojás) a
  képernyőn a helyes előzetessel és gombbal jelenik meg.
  - [x] T8.2.1 Egy rögzítés: „Ha feloldod: {Alapanyag}" keretezett előzetes (sikeres vagy
    részleges), gomb `{Alapanyag} feloldása` (elsődleges).
  - [x] T8.2.2 Több rögzítés: a legjobb egyetlen feloldás felajánlása; `Rögzítések feloldása` és
    „Ha feloldod mindet:" csak akkor, ha egyik egyedi feloldás sem hoz sávba.
  - [x] T8.2.3 „Ebből a készletből nem jön ki" eset, ha a feloldás sem elég (PRD 7.).
- [x] **S8.3 — Tippek rögzítés nélkül** (`src/domain/hints.ts`) · *Kész, ha:* a négy ág
  (arány, kevés, sok, zsákutca) tesztelve, és a gombok a helyes lapot nyitják.
  - [x] T8.3.1 A prototípus `app.html`-jéből a tipp-logika portja a domainbe (Tech 6.1).
  - [x] T8.3.2 Arány sérül → `+ Zsiradék`, a választó a Zsiradékon nyílik.
  - [x] T8.3.3 Kevés → a hat mintaalapanyag próbafuttatása, a legjobban segítő kategória;
    `+ {Kategória}` a választót azon nyitja, „A {makróhoz} ezek segítenek a legtöbbet."
  - [x] T8.3.4 Sok → a legtöbbet adó nem rögzített alapanyag; `{Alapanyag} cseréje` a
    csere-lapot azon a soron nyitja.
  - [x] T8.3.5 Zsákutca: „Ezekből az alapanyagokból nem jön ki." és a megmaradó lépés,
    elsődleges gomb `+ Alapanyag`. Tele tányérnál (8 sor) külön tipp: cserélj vagy vegyél ki
    egyet (ketara-app PR #10).
- [x] **S8.4 — A panel elrendezése** · *Kész, ha:* hosszú ⚠ esetén a panel belül görög, a
  gombsor alul marad; a `Kész` és a mentés helye mindig ott van (UX 4.1, 4.6).
  - [x] T8.4.1 Panel görgetés és gombsor-hierarchia. Csak az elsődleges gomb, a mentés és a
    `Kész` fix; a többi lépés az előzetesek után görög (UX 4.6, PR #10).
- [x] **S8.5 — E2E: a ⚠ példa** · *Kész, ha:* Playwright: tojás 240 g-ra rögzítve → 48 / 39 g,
  „Fehérje: 6,6 g-mal a sáv fölött.", feloldás után a ✓ példa.
  - [x] T8.5.1 Playwright-teszt.

---

## E9 — Kész, mentés, Tányérjaim

*Cél: az ismétlődő étkezés (F 2.) végigmegy. Forrás: PRD 6.5, 6.6; F 2., 5.3, 6.3; UX 4.5,
4.8, 7.*

- [x] **S9.1 — Kész** · *Kész, ha:* a Kész frissíti a „legutóbb használt" értékeket, a tányér a
  képernyőn marad, a következő megnyitás üres tányérral indul.
  - [x] T9.1.1 Kész ✓ és ⚠ esetén is; 0 g-os sor kivételével frissíti a `lastUsed`-ot;
    „Megjegyeztem. Legközelebb ebből indulok."
  - [x] T9.1.2 A `currentPlate` törlése a következő megnyitásra (PRD 6.6).
- [x] **S9.2 — Tányér mentése** · *Kész, ha:* a tányér egyedi néven menthető, 0 g-os sor nélkül.
  - [x] T9.2.1 Mentés lap kitöltött, kijelölt névjavaslattal („Tojás, brokkoli, olaj").
  - [x] T9.2.2 Foglalt név: „Már van ilyen nevű tányér.", a mentés addig nem aktív.
  - [x] T9.2.3 ⚠ esetén a lap emlékeztet a címsorra; 0 g-os sor kimarad, és a lap kiírja.
  - [x] T9.2.4 Mentés után „Mentve: {Név}", a tányér mentett tányérként folytatódik (fejlécben
    a neve); a `lastUsed` frissül.
- [x] **S9.3 — Mentett tányér frissítése** (`src/domain/plates.ts`) · *Kész, ha:* a mentés helye
  a három esetben helyes (új / eltér / nem tér el); tesztekkel.
  - [x] T9.3.1 Eltérés-vizsgálat: a sorok halmaza vagy bármelyik kiírt egész gramm.
  - [x] T9.3.2 `{Név} frissítése` (az összetételt is felülírja; „Frissítve. Legközelebb innen
    indul.") és `Mentés új néven`; ha nincs eltérés, csak `Kész`.
- [x] **S9.4 — Tányérjaim** · *Kész, ha:* a lista, a megnyitás, az átnevezés és a törlés
  működik.
  - [x] T9.4.1 Lista: név + alapanyagok, legutóbb használt elöl; üres állapot szövege (F 6.3).
  - [x] T9.4.2 Megnyitás: alapanyagok betöltve, rögzítés nélkül, újraszámolva; fejléc alatt
    „{Név} — a mai célra újraszámolva."
  - [x] T9.4.3 Nem mentett munka esetén: „A mostani tányér nincs elmentve. Lecseréled?"
    (`Lecserélem` / `Mégse`); ugyanez a `+ Új tányér`-nál.
  - [x] T9.4.4 „…" menü: `Átnevezés` (egyedi név) · `Törlés` visszavonással.
  - [x] T9.4.5 Hiányos tányér (3-nál kevesebb sor) megnyitása: a hiányzó alapanyagokat kéri
    (PRD 6.5).
- [x] **S9.5 — E2E: ismétlődő étkezés** · *Kész, ha:* Playwright: tányér összeállítása → mentés
  → új tányér → Tányérjaim → megnyitás → csere → frissítés.
  - [x] T9.5.1 Playwright-teszt.

*Megjegyzések (ketara-app PR #11):* a `Kész` a mentett tányér „legutóbb használt" idejét nem
állítja (PRD 6.5: a Kész nem módosít tányért; a megnyitás számít használatnak). A „nem mentett
munka" a képernyőn látottból számolódik, nincs külön jelző. Hosszú nyomás nincs; a „…" gomb
mindig látszik. Mentés, frissítés és Kész után a tányér nem mozdul (TD-1 elleni védelem, lásd
a ketara-app `tech-debt.md`).

---

## E10 — Saját alapanyag

*Cél: ami a gondozott listából hiányzik, felvihető, szerkeszthető, törölhető.
Forrás: PRD 4.3, 6.5, 7.; F 6.1, 6.2; UX 6.*

- [x] **S10.1 — Felvitel** · *Kész, ha:* saját alapanyag felvihető, kereshető, és a választóból
  jövet rögtön a tányérra kerül.
  - [x] T10.1.1 Lap: név, kategória választógombsor (6 elem, kötelező), CH / fehérje / zsír
    100 g-ra, nyersen; id `u-` + `crypto.randomUUID()`.
  - [x] T10.1.2 Élő ellenőrzés: CH + Fe + Zs ≤ 100, „100 grammban ennyi nem fér el. Nézd meg a
    csomagolást."
  - [x] T10.1.3 Egyedi név (a gondozott és a saját tételek között is, kis- és nagybetűtől
    függetlenül).
  - [x] T10.1.4 „Nincs találat" → a beírt szöveg a névmezőben; mentés után a tányérra kerül.
  - [x] T10.1.5 Emlékeztető sor a szénhidrát mező alatt, mindig látszik: „Ha a csomagoláson külön sorban van a rost, add hozzá a szénhidráthoz." (F 6.2).
- [x] **S10.2 — Szerkesztés és törlés** · *Kész, ha:* a „…" menüből szerkeszthető és törölhető,
  a tányérokra gyakorolt hatással együtt; tesztekkel.
  - [x] T10.2.1 Szerkesztés (ugyanaz a lap, kitöltve): név, kategória, tápérték.
  - [x] T10.2.2 Törlés, ha tányér használja: megerősítő lap a tányérok felsorolásával (`Törlöm` /
    `Mégse`); a sor kikerül a tányérokból, az üressé váló tányér törlődik, a 3 alá eső hiányos
    marad.
  - [x] T10.2.3 Törlés az aktuális tányérról és a `lastUsed`-ból is.

*Megvalósítva: ketara-app PR #12 (4 review-kör). A spechez képest: tányérban nem használt saját
alapanyag törlése kérdés nélkül, visszavonással (UX 8.2), és a választó bezárul, hogy a
visszavonás elérhető legyen; tele tányérnál (8 sor) az új alapanyag csak a listába kerül, és
ezt egy sor megmondja; üres makrómező hiba (0-t kell írni); a beírt név a `#/sajat?nev=…`
címben utazik.*

---

## E11 — PWA, offline, iOS-tipp, biztonság

*Cél: telepíthető, hálózat nélkül is induló app, az adat védelmével. Forrás: PRD 6.6; UX 2.;
Tech 7.4–7.5, 8., 10.*

- [x] **S11.1 — Telepíthetőség** · *Kész, ha:* Androidon és iOS-en a kezdőképernyőre téve
  appként nyílik.
  - [x] T11.1.1 `manifest.webmanifest`: „Ketara", `lang: hu`, `standalone`, álló tájolás.
  - [x] T11.1.2 Ikonok (192, 512, maskable) és Apple touch icon. 👤 Az ikon kinézetéről te
    döntesz; addig ideiglenes ikon. *(2026-11-15: ideiglenes ikon, fehér K a zöld akcentuson;
    a végleges ikon a tiéd, `public/icon.svg` + `scripts/make-icons.mjs` a ketara-app-ban.)*
- [x] **S11.2 — Offline** · *Kész, ha:* repülőgép-módban is indul és számol (e2e teszt).
  - [x] T11.2.1 `vite-plugin-pwa` (Workbox): a build minden fájlja előre gyorsítótárban.
  - [x] T11.2.2 Frissítés csak a következő megnyitáskor, újratöltés és kérdés nélkül (Tech 8.2).
  - [x] T11.2.3 Playwright: offline újranyitás.
- [x] **S11.3 — iOS-tipp** · *Kész, ha:* csak iOS-en, a kezdőképernyőre tenni tudó böngészőben
  (alkalmazásba épített böngészőben nem), nem telepítve jelenik meg, és bezárás után soha többé.
  - [x] T11.3.1 Felismerés (iOS + `Safari/` a user agentben, alkalmazásba épített böngésző nélkül
    + nem standalone; Tech 8.3), sáv a Tányér tetején és az első indítás Keretén, semleges
    színnel, `Értem` gombbal; `ui.iosInstallHintDismissed` (ketara-app PR #14, #15).
- [x] **S11.4 — Ha nem lehet menteni** · *Kész, ha:* privát böngészésben a sáv látszik, az app
  működik.
  - [x] T11.4.1 Sáv: „Ebben a böngészőben nem tudok adatot menteni. Bezáráskor minden elveszik."
- [x] **S11.5 — Biztonság és külső hívások** · *Kész, ha:* futás közben nincs hálózati kérés
  külső címre.
  - [x] T11.5.1 Atkinson Hyperlegible saját hosztolva (a prototípus Google Fonts-a helyett) —
    vagy a UX 9. szerinti rendszerbetű; döntés az első képernyőnél. *(Döntés 2026-11-15:
    **rendszerbetű**, nincs betűfájl, nincs külső betöltés.)*
  - [x] T11.5.2 `Content-Security-Policy` meta-tag `default-src 'self'`-fel.

---

## E12 — Alfa-kiadás és teszt

*Cél: valódi használat a felhasználóval, majd néhány tesztelővel. Forrás: PRD 8.1/3, 9.;
Tech 14./9.*

- [ ] **S12.1 — Kiadás előtti ellenőrzés** · *Kész, ha:* minden pont kipipálva.
  - [ ] T12.1.1 A dietetikusi pontok (S0.3) bekerültek a `config.json`-ba és a szövegekbe.
  - [x] T12.1.2 A végleges alapanyaglista (S3.4) a `main`-en.
  - [ ] T12.1.3 Kézi próba valódi telefonon: iPhone Safari (telepítve és nem), Android Chrome;
    offline; két fül.
  - [ ] T12.1.4 Verzió `0.1.0` címkével (git tag) és rövid változásnaplóval.
- [ ] **S12.2 — Alfa a projektgazdával 👤** · *Kész, ha:* egy hétig a saját étkezéseidhez
  használtad, és a hibák ticketként fel vannak víve.
  - [ ] T12.2.1 👤 Egy hét valódi használat; észrevételek gyűjtése.
  - [ ] T12.2.2 A talált hibák ticketként ebbe a backlogba (új „E13 — Alfa-javítások" epic).
- [ ] **S12.3 — Alfa külső tesztelőkkel 👤** (PRD 9.) · *Kész, ha:* a tesztelők kipróbálták, és
  megvan a válasz a PRD 8.1/3 kérdésére (van-e igény a körön túl). Függ: S0.2 (domain), S0.4,
  E14 (bevezető).
  - [ ] T12.3.1 👤 Rövid útmutató a tesztelőknek (link, telepítés, mire figyeljenek).
  - [ ] T12.3.2 👤 Tesztelés és visszajelzések összegyűjtése a PRD 9. feltételezései mentén.
  - [ ] T12.3.3 A PRD 8.1/3 és 9. frissítése az eredménnyel.

---

## E13 — Alfa-javítások

*Cél: az alfa-használatból jövő javítások. Az S12.2 talált hibái is ide kerülnek (T12.2.2).*

- [x] **S13.1 — A makrók sorrendje: kalória, zsír, szénhidrát, fehérje** (PRD 6.1; F 5., 6.2,
  6.4, 7.; UX 3., 4.4, 6., 8.1) · *Kész, ha:* a Keret, az étkezésenkénti blokk, a Tányér
  cél-sávja és makrósora (elöl a tányér kalóriájával), valamint a Saját alapanyag mezői ebben
  a sorrendben jönnek, a kalóriasor neve „Kalória (nem kötelező)", és a meglévő tesztek az új
  sorrendre állítva zöldek. Az E14 előtt készül el. *Forrás: alfa-visszajelzés, 2026-11-28; a felhasználó
  döntései: a jelölés a sor nevében, a sorrend mindenhol.*
  - [x] T13.1.1 Keret: a sávok sorrendje kalória, zsír, szénhidrát, fehérje; a „Tovább" és a
    hibás mezőre ugrás is ezt követi. A kalóriasor neve (és csoportneve a felolvasónak)
    „Kalória (nem kötelező)"; a két határ mezőneve „Kalória, alsó/felső határ (kcal)" marad;
    a „Ha a papíron van." súgó a sor fölött marad. 320 px-en 200%-os betűvel sincs vízszintes
    görgetés (e2e).
  - [x] T13.1.2 Az „Egy étkezésre ez jön ki:" blokk (látható és felolvasott szöveg) az új
    sorrendben: „CH … · Fe … · Zs … · … kcal" helyett „… kcal · Zs … · CH … · Fe …".
  - [x] T13.1.3 A gyanús érték kérdése a sávokat az új sorrendben nevezi meg (F 7.: „A
    kalória- és a fehérjesáv…", „A zsír-, a szénhidrát- és a fehérjesáv…"); az első
    javítandó mező a `Javítom` után az új sorrend szerinti első.
  - [x] T13.1.4 Tányér: a fejléc cél-sávja „Zs · CH · Fe" (látható és felolvasott). A
    makrósor „kcal · Zs · CH · Fe · arány" (UX 4.4): elöl a tányér kalóriája egész kcal-ra
    („518 kcal", felolvasva „518 kilokalória"), kcal-sáv nélkül is; borostyán ↑/↓ csak akkor,
    ha van kcal-sáv, és a kiírt egész kcal kívül esik a kiírt (egészre kerekített) sávon, így
    legalább 1 kcal-lal; a ✓ alatti kcal-sor ugyanezt a szabályt követi.
  - [x] T13.1.5 Saját alapanyag: a makrómezők sorrendje zsír, szénhidrát, fehérje; a
    rost-súgó a szénhidrát alatt marad; a „Tovább" és a hibás mezőre ugrás ezt követi.
  - [x] T13.1.6 Nem változik (teszttel rögzítve): a megoldó belső makró-sorrendje, az egyenlő
    kilógásnál az ok kiválasztása (CH · Fe · Zs, PRD 6.4) és a ⚠-sorok sorrendje; a tárolt
    adat formája (nincs séma-változás).
  - [x] T13.1.7 Tesztek: egység és komponens az új sorrendre (Keret, étkezésenkénti blokk,
    gyanús érték, cél-sáv, makrósor, Saját alapanyag); a meglévő e2e-k az új sorrendre
    állítva.
- [x] **S13.2 — Egységes mértékegységek és rövidítések: kiírva „kcal" és „g", kimondva
  „kilokalória" és „gramm"; Zs, SzH, F** · *Kész, ha:* minden látható makró-érték (zsír,
  szénhidrát, fehérje) után ott a „g", a kalória után a „kcal"; a rövidítések mindenhol Zs,
  SzH, F (a CH és a Fe helyett); a felolvasott szöveg „kilokalória"-t és „gramm"-ot mond a
  külön felolvasott szövegekben, a ⚠ sorokban és a kalóriasorban (az előnézetek és a listák
  úgy szólnak, ahogy kiírva állnak; T13.2.4); a PRD, a Folyamatok és a UX szövegei, drótvázai ezt mutatják; tesztekkel. *Forrás: a
  felhasználó döntései, 2026-11-29 (a mértékegység-szabály; a „g" a makrósorban és mindenhol,
  ahol makró-érték áll; SzH és F rövidítés), és az S13.1 review 5. köre (R5-N2).*
  - [x] T13.2.1 Tányér, makrósor: a látható cella „Zs 45,1 g", „SzH 8,0 g", „F 20,1 g"
    (példa: `518 kcal · Zs 45,1 g · SzH 8,0 g · F 20,1 g · 2,2 : 1`); egy cella nem törik
    két sorba, a sor a „·" után törik, nem előtte; 320 px-en, 200%-os betűvel sincs
    vízszintes görgetés. A felolvasott szöveg már „gramm"-ot mond (S13.1).
  - [x] T13.2.2 Tányér fejléce, cél-sáv: „Zs 40–50 g · SzH …"; a felolvasott szöveg „… gramm"
    (ma „g"-t mond).
  - [x] T13.2.3 Keret, „Egy étkezésre ez jön ki:" blokk: a látható értékek „Zs 40–50 g", a
    kalória „450–550 kcal"; a felolvasott szöveg „gramm" és „kilokalória" (ma „g" és „kcal").
    Az értékek a makrósor méretével, soronként egy értékkel, „·" nélkül jelennek meg, hogy
    320 px-en, 200%-os betűvel is elférjenek (a nagyon széles sávok kivétele: TD-3).
  - [x] T13.2.4 A többi felolvasott szöveg (a felhasználó döntése, 2026-11-29: „a külön
    felolvasott helyek + a ⚠ és a kalóriasor"): a Keret és a Saját alapanyag mezőinek
    mértékegysége „(gramm)", „(kilokalória)"; a ⚠ sorok, a kalóriasor, a rögzítés oka és a
    mentés lap ⚠ sora felolvasott változatot kap („6,6 grammal a sáv fölött", „40
    kilokalóriával", „0 grammra szorult"). Az előnézetek („Ha feloldod…") és a listák
    („137 g tojás · …") úgy szólnak, ahogy kiírva állnak. Az E14 túra- és tippszövegeiben
    (Folyamatok 7.) nincs „g"-s makró-érték, csak „{n} g (nyersen)" a beírandó grammhoz; az
    az E14-ben kap felolvasott változatot, ha kell.
  - [x] T13.2.5 Dokumentáció: PRD 6.1, Folyamatok 5.1–5.4, 6.2, 6.4 drótvázai és 7. szövegtáblája,
    UX 4.4 (a makrósor tördelése a hosszabb cellákkal); verziók és döntésnapló.
  - [x] T13.2.6 Tesztek: egység és komponens a látható és a felolvasott szövegekre; az e2e-k
    az új szövegre állítva.
  - [x] T13.2.7 Rövidítések: a szénhidrát „SzH" (nem „CH"), a fehérje „F" (nem „Fe"), a zsír
    „Zs" marad. Mindenhol, ahol rövidítés áll: makrósor, cél-sáv, „Egy étkezésre" blokk,
    ⚠ sorok, a dokumentumok (pl. a PRD 6.4 holtverseny-sorrendje „SzH · F · Zs" lesz, maga a
    sorrend nem változik), és a `macroForms` rövid alakjai a `hu.ts`-ben. A felolvasott szöveg
    továbbra is a teljes szót mondja.
- [x] **S13.3 — A `+ Új tányér` gomb akkora, mint a többi gomb** (UX 7.; F 6.3) ·
  *Kész, ha:* a Tányérjaim képernyőn a `+ Új tányér` a többi teljes szélességű gombbal azonos
  alakú (legalább 50 px magas, a szövegéhez igazodik), közvetlenül a lista vagy az üres állapot
  szövege alatt áll, és nem tölti ki a képernyő maradék részét; mentett tányérral és anélkül,
  360 és 320 px-en, 100%-os és 200%-os betűvel is (e2e). *Forrás: alfa-visszajelzés,
  2026-12-11 (az üres Tányérjaim képernyőn a gomb a képernyő nagy részét lefedte).*
  - [x] T13.3.1 A gomb nem nyúlik meg a képernyő oszlopában (mint a többi képernyő teljes
    szélességű gombja); a színe marad: üres listánál másodlagos, mentett tányérnál elsődleges
    (komponensteszt).
  - [x] T13.3.2 e2e: mentett tányérral és anélkül, 360 px 100% és 200%, 320 px 100% és 200%: a
    gomb nem magasabb a szövegénél (legalább 50 px), közvetlenül a lista vagy a szöveg alatt
    áll (csak az oszlop térköze van köztük), és nincs vízszintes görgetés.
- [x] **S13.4 — A fő képernyő neve „Tányér-kalkulátor", a vissza gomb erre mutat** (UX 3., 4.1;
  F 4., 5., 7.) · *Kész, ha:* a fő képernyőn a fejléc fölött kis, halvány cím áll:
  „Tányér-kalkulátor"; a Tányérjaim, a Keret és a Saját alapanyag vissza gombja
  „‹ Tányér-kalkulátor" (a „Vissza" helyett), a felolvasott neve is ez; 320 px-en, 200%-os
  betűvel sem vágódik le semmi, és nincs vízszintes görgetés (e2e). *Forrás:
  alfa-visszajelzés, 2026-12-12 (a „Vissza"-ról nem derült ki, hogy a kalkulátorra visz); a
  felhasználó döntései: a név a gombon és a fő képernyőn is, kis cím a fejléc fölött.*
  - [x] T13.4.1 Fő képernyő: a mai, csak felolvasott „Ketara" `h1` helyett látható `h1`
    „Tányér-kalkulátor" a fejléc fölött, kicsi, halvány; a fókusz-visszaállítás (`header h1`)
    továbbra is erre megy. A dokumentum címe (`<title>`) „Ketara" marad.
  - [x] T13.4.2 A `ScreenHeader` vissza gombja „‹ Tányér-kalkulátor" (ikon + szöveg) mindhárom
    lapon; a rendszer vissza gombja ugyanúgy működik. Az első Kereten továbbra sincs vissza gomb.
  - [x] T13.4.3 A bevezető (E14) kiemelése és buborékja a cím miatt sem takar és nem csúszik el
    (a meglévő túra-e2e-k zöldek).
  - [x] T13.4.4 Tesztek: komponens (a cím és a gomb neve), e2e: 360 és 320 px, 100% és 200%
    betű, a fő képernyő és a három lap: nincs levágott szöveg, nincs vízszintes görgetés.
- [x] **S13.5 — A „Kész" helyett „+ Új tányér" a fő képernyőn** (PRD 6.3, 6.5, 6.6, 6.8; F 1.,
  2., 5., 7.; UX 4.5–4.8, 5., 8.2, 8.3; Tech 7.) · *Kész, ha:* a fő képernyőn nincs „Kész";
  a helyén, ugyanott és ugyanúgy, `+ Új tányér` áll, amely kiüríti a tányért, nem mentett
  munkánál előbb a Tányérjaimból ismert kérdéssel; a „legutóbb használt" mennyiségeket csak
  a mentés írja; a túra és a 2. tipp ennek megfelelően működik; tesztekkel. *Forrás:
  alfa-visszajelzés, 2026-12-12 (a tesztelő nem értette, mit csinál a „Kész"); a felhasználó
  döntései: a név „+ Új tányér", nem mentett munkánál kérdés, csak a mentés jegyez meg.*
  - [x] T13.5.1 Eredménypanel: a `Kész` helyén `+ Új tányér`, ugyanazzal a megjelenéssel (✓
    és ✓-kiértékelés: elsődleges; ⚠ és ⚠-kiértékelés: a panel alján fixen, a mentés helye
    mellett); az 1–2 alapanyagos tányérnál is, másodlagosként (a „Még egy/két alapanyag
    kell…" sor alatt), üres tányérnál nem. A „Megjegyeztem. Legközelebb ebből indulok."
    szöveg megszűnik. 320 px-en, 200%-os betűvel sem vágódik le, és nincs vízszintes
    görgetés.
  - [x] T13.5.2 Művelet: ugyanaz, mint a Tányérjaim `+ Új tányér` gombja (`newPlate`); nem
    mentett munkánál az „A mostani tányér nincs elmentve. Lecseréled?" lap (Lecserélem /
    Mégse), Mégse után semmi nem változik. Fókusz (UX 4.8): a lap nyitásakor a lapon,
    `Mégse` után a `+ Új tányér`-on, ürítés után a képernyő címén („Tányér-kalkulátor");
    ahol eddig a `Kész` kapta (mentés, frissítés, eltűnt mentőgomb), most a `+ Új tányér`.
  - [x] T13.5.3 Adat: a `done` művelet megszűnik; a „legutóbb használt" csak mentésre
    (Tányér mentése, {Név} frissítése, Mentés új néven) frissül. A `CurrentPlate.done` mező
    marad (nincs séma-változás), az app nem ír `true`-t; a régi adatban talált `done: true`
    betöltéskor még egyszer üres tányért ad (Tech 7.), egy régi fülből érkező is. A
    `hasUnsavedWork` `done`-ága marad (a `done: true` tányéron nincs nem mentett munka).
  - [x] T13.5.4 Bevezető: a `+ Új tányér` a túra alatt nem koppintható (mint eddig a
    `Kész`); a 2. tipp az első mentésig jön (PRD 6.8/2), a „Kész"-re utaló feltétel kimarad.
  - [x] T13.5.5 Tesztek: egység (a `newPlate` nem írja a „legutóbb használt"-at; a régi
    `done: true` egyszer üres tányért ad), komponens (a gomb helye és megjelenése ✓, ⚠,
    kiértékelés és 1–2 alapanyag esetén; a kérdés nem mentett munkánál; Mégse; a fókusz
    mentés után és a kérdés körül), e2e (az 1. és a 2. folyamat a `Kész` nélkül; 320 px,
    200%); a `Kész`-re épülő meglévő tesztek átírva.
- [x] **S13.6 — A cél-sáv felül, a fő képernyő és a Tányérjaim fejléce egyforma** (UX 3., 4.1,
  7.; F 4., 5., 6.3, 7.) · *Kész, ha:* a fő képernyőn és a Tányérjaimban legfelül, teljes
  szélességben az „Étkezési cél" sáv áll, a ⚙ a jobb szélén, koppintásra a Keretet nyitja;
  alatta egy sorban a fő képernyőn a „Tányérjaim" gomb és a félkövér „Tányér-kalkulátor"
  cím, a Tányérjaimban a „‹ Tányér-kalkulátor" gomb és a „Tányérjaim" cím; a Keret és a
  Saját alapanyag fejléce nem változik; 320 px-en, 200%-os betűvel sem vágódik le semmi, és
  nincs vízszintes görgetés (e2e). *Forrás: a felhasználó visszajelzése, 2026-12-12 (a két
  képernyő fejléce nem volt egységes); a döntést a képernyőképek alapján hozta
  (`ux/s13-6/` a projektfájlokban).*
  - [x] T13.6.1 Közös cél-sáv gomb (a fő képernyő mai gombjából): teljes szélesség, ⚙ a jobb
    szélen, a felolvasott neve marad („Étkezési cél, Keret: …"); a sáv értékei csak a „·"
    után törnek. Mentett Keret nélkül nem jelenik meg. A Tányérjaimból a Keret a Tányérjaim
    helyére nyílik, így a Keret vissza gombja és `Mentés`-e a Tányérra visz (a gomb neve ezt
    mondja, S13.4).
  - [x] T13.6.2 Fő képernyő: a fejléc fölötti kis, halvány cím (S13.4) megszűnik; a
    „Tányér-kalkulátor" `h1` a Tányérjaim gomb mellé kerül, a lapok címével azonos stílusban.
    A fókusz-visszaállítás (`header h1`) továbbra is erre megy.
  - [x] T13.6.3 Tányérjaim: a `ScreenHeader` fölött ugyanaz a cél-sáv; a Keret és a Saját
    alapanyag lapon nincs.
  - [x] T13.6.4 A bevezető (E14) kiemelései és buborékjai az új fejléc mellett sem takarnak és
    nem csúsznak el (a meglévő túra-e2e-k zöldek).
  - [x] T13.6.5 Tesztek: komponens (a sorrend: cél-sáv, aztán navigáció és cím, mindkét
    képernyőn; Keret nélkül nincs sáv; a sáv a Keretet nyitja a Tányérjaimból is), e2e: 320
    és 360 px, 100% és 200%: semmi nem vágódik le, a ⚙ a sáv jobb szélén, nincs vízszintes
    görgetés.

- [x] **S13.7 — A bevezető megmutatja, hol indítható újra** (PRD 6.8; F 3., 7.; UX 8.3; Tech
  7.6) · *Kész, ha:* a túra 6. lépése után egy új, utolsó lépés (rövid túrán a 4.) kiemeli az
  „Étkezési cél" sávot ezzel a szöveggel: „Ha újra megnéznéd ezt a bevezetőt: koppints az Étkezési célra, és a Keret alján ott a Bevezető újra gomb." (`Kezdjük`); a `Kihagyom` (és a
  rendszer-visszalépés) után a mintatányér eltűnik, és ugyanez a buborék jelenik meg a sávon
  `Értem` gombbal; tesztekkel. *Forrás: a felhasználó visszajelzése, 2026-12-12 (nem derült
  ki, hol lehet újrajátszani); a felhasználó döntései: új utolsó lépés kiemeléssel, kihagyáskor
  is.*
  - [x] T13.7.1 Új túralépés (`replay`) az `end` után; a teljes túra 7, a rövid 4 lépés; a
    lépésszám („… a 7-ből", „… a 4-ből") ehhez igazodik. A 6. lépés gombja `Tovább`, a
    szövegéből kikerül a „Keret alján" mondat; a 7. lépésen nincs `Kihagyom`.
  - [x] T13.7.2 Kihagyás utáni buborék: `Kihagyom` vagy rendszer-visszalépés → a túra véget ér
    (a mintatányér eltűnik), aztán ugyanaz a kiemelés és szöveg az „Étkezési cél" sávon,
    `Értem`, lépésszám nélkül („Bevezető"). `Értem` vagy vissza zárja, a fókusz a címre megy.
    Csak a képernyő állapota (nincs tárolói írás); amíg látszik, tipp nem jön. Ha a túra más
    okból ér véget (új Keret másik fülről), nincs buborék.
  - [x] T13.7.3 Szövegek a Folyamatok 7. szerint (`hu.ts`), felolvasva ugyanígy.
  - [x] T13.7.4 Tesztek: komponens (a 7. lépés célja és gombja, a teljes és a rövid túra
    lépésszáma, a kihagyás utáni buborék és zárása, a fókusz, nincs tipp alatta), e2e (a túra
    végigjárva és kihagyva, 320 px, 200%: a buborék és a kiemelt sáv nem takarja egymást).
- [x] **S13.8 — A kereső fókuszkor egy keretet kap, nem kettőt** (UX 5.) · *Kész, ha:* az
  Alapanyag-lap keresőjébe koppintva vagy Tab-bal lépve csak a teljes sáv (nagyítóval együtt)
  kap keretet, a mező maga nem; tesztekkel. *Forrás: a felhasználó jelzése, 2026-12-13 (két
  kiemelés látszik); a felhasználó döntése: csak a külső keret marad.*
  - [x] T13.8.1 Ok: az app közös `input:focus-visible` kerete (index.css, a buildben a modulok
    után) azonos erősségű, mint a `.search input { outline: none }`, ezért nyert. Javítás:
    `.search input:focus-visible { outline: none }` (ketara-app PR #25).
  - [x] T13.8.2 e2e: koppintásra és Tab-ra a mezőnek nincs kerete, a sávnak van.

---

## E14 — Interaktív bevezető

*Cél: aki először nyitja meg az appot, egy mintatányéron kipróbálja a lényeget (választó,
grammok, rögzítés, ⚠, feloldás), a ritkább funkciókról pedig akkor kap egy-egy tippet, amikor
először előjönnek. Forrás: PRD 6.8; F 3., 7.; UX 8.3; Tech 7.2, 7.6. Függ: E7–E11 (a túra és
a tippek ezek elemeire mutatnak; az iOS-tipp és a mentés-hiba sáva az E11-ből jön) és S13.1 (a
túra szövegei és célelemei már az új makró-sorrendet mutatják). A külső tesztelők (S12.3)
erre várnak; a saját egyhetes alfa (S12.2) közben mehet.*

*Döntések (2026-11-21, interjú): vezetett első tányér + helyi tippek; mintatányér a felhasználó
saját Keretével, a végén eldobva; hat lépés, mindegyiket a felhasználó csinálja meg; minden
buborékon `Kihagyom`, újraindítás a Keret aljáról; a meglévő felhasználóknál frissítés után
egyszer magától indul; mind a hat tipp; a túrán kiemelés, a tippeknél nem takaró buborék.*

*Kész: ketara-app PR #19 (hat független átnézés után); a T14.6.2-t (👤 a szövegek a saját
telefonon) a felhasználó 2026-12-11-én rendben találta. Eltérések:*
- *A mintatányér-választás (`chooseTourPlate`) a `src/state/tour.ts`-ben van, mert a
  `computePlateView` kell hozzá; a tiszta segédek a `src/domain/tour.ts`-ben (Tech 7.6).*
- *A `config.json` a tojás mögött két tartalék jelöltet is ad: csirkemell–brokkoli–olaj és
  lazac–cukkini–olaj.*
- *A tippek a lap folyamában ülnek a célelem mellett (nem lebegő rétegen), így semmit nem
  takarnak, és nagy betűnél is elférnek.*
- *Sérült adat: a hiányzó `ui.tourDone` `false` (mint minden hiányzó mező); csak a nem logikai
  érték lesz `true` (Tech 7.2).*
- *Ha a buborék sem a célelem fölé, sem alá nem fér, és a célelem nem gördíthető, a nagyobb
  oldalra kerül, és belül görög (UX 8.3). A 3. lépésben, amíg a mező hibasora látszik, a
  kiemelés a mezőt és a hibasort együtt fogja körbe (a felhasználó döntése, 2026-12-11).*

- [x] **S14.1 — A túra állapota és tárolása** · *Kész, ha:* a túra a megfelelő pillanatban
  indul, kihagyva vagy végigjárva nem jön vissza magától, és a felhasználó tányérja érintetlen
  marad; tesztekkel.
  - [x] T14.1.1 Séma v2 (Tech 7.2): `ui.tourDone`, `ui.tipsSeen`; migráció v1 → v2, amely
    **mindenkinél** `tourDone: false`-t állít (így a meglévő felhasználóknál is egyszer
    elindul), és akinek van mentett tányérja vagy „legutóbb használt" értéke, annál az 1–3.
    tippet látottnak jelöli. Migrációs tesztek valódi v1-es mintákkal (üres és használt).
    Sérült adat (`sanitize.ts`): a nem logikai `tourDone` `true` lesz; a `tipsSeen`-ből kiesnek
    az ismeretlen azonosítók és az ismétlődések.
  - [x] T14.1.2 Indulás: új felhasználónál a Keret első mentése után (a gyanús-érték kérdésnél
        az `Igen, így van` után); meglévőnél, ha van Keret és `tourDone: false`, a következő
        megnyitáskor a Tányéron. Ha az app másik útvonalon nyílik (`#/tanyerjaim`, `#/keret`),
        a túra akkor indul, amikor a felhasználó először a Tányérra ér. A Keret nélküli állapot
        (első indítás) nem indít túrát. Az induláskor egy írásban `tourDone: true` kerül a
        tárolóba (Tech 7.6). Nyitott visszavonás-sáv alatt és nyitott lap fölött
        (`openLayerCount() > 0`) nem indul; a sáv lezárulása, illetve a lap bezárása után
        indul, ha a felhasználó a Tányéron van. A lap bezárását a `history.ts` új
        `subscribeLayers` feliratkozása jelzi (a `subscribeRoute` mintájára). Tesztek: első
        mentés után; v1-es adattal a Tányéron; v1-es adattal `#/tanyerjaim`-on nyitva (nincs
        túra, amíg a Tányérra nem lép); v1-es adattal a Tányérjaimban tányér törlése, majd 5
        mp-en belül a Tányérra lépés → a túra csak a sáv lezárulása után indul el, egyszer; a
        `Visszavonás`-sal lezárt sáv után is (a visszavonás visszahozza a `tourDone: false`-t,
        ezért ilyenkor is egyszer el kell indulnia); egyszer elindult túra után a visszavonás
        már nem indítja újra; v1-es adat, törlés a Tányérjaimban, a Tányéron 5 mp-en belül
        nyitott választó → a sáv lezárulásakor nincs túra, a lap bezárása után egyszer elindul.
  - [x] T14.1.3 A mintatányér csak memóriában (Tech 7.6): új, nem tárolt `tour` mező az
        app-állapotban és egy `tourReducer` burkoló kimerítő, három csoportos listával: a
        tányér-műveleteket (`addRows`, `removeRow`, `pin`, `unpin`, `unpinAll`, `swap`) a
        `tour.plate`-en futtatja, a `refs`-et visszateszi, az `addRows` után a sorokat a jelölt
        sorrendjébe rendezi (teszt: fordított pipálási sorrend → ugyanaz a sorrend és ugyanazok
        a grammok), a belső `notice`-t eldobja; a túra kezdete és vége a worker `continues`
        szabálya szerint tányérváltás (teszt); az `external`, `commitNotice`, `dismissIosHint`,
        `saveKeret` és a túra saját műveletei átmennek (az `external` Keret-változással és a
        `saveKeret` a túrát zárja); a többit (Kész, mentés, Tányérjaim-műveletek, saját
        alapanyag, `undo`) nem hajtja végre. A `tour` mezőt minden nem záró ágon megőrzi. A
        nézet a `computePlateView`-ból jön a `tour.plate`-tel. A felhasználó aktuális tányérja
        a tárolóban és az állapotban érintetlen, utána ugyanúgy ott van (rögzítésekkel). A
        mintatányér nem frissíti a „legutóbb használt" mennyiségeket, és nem kerül a Tányérjaim
        közé. Reducer-tesztek minden műveletre a három csoport szerint: a tányér-műveleteknél
        (a pipa levétele is) a `data`, a `notice` és a `noticeSeq` változatlan, a `tour.plate`
        változik, a `refs` megmarad; az `external` átjut (értékben más Keret esetén a túra
        zárul, ugyanaz a Keret új objektumként érkezve nem zárja); a tiltottak az állapotot nem
        változtatják.
  - [x] T14.1.4 Megszakítás: újratöltés a 3. lépés közepén → a felhasználó saját tányérja nyílik,
    túra nem indul (teszt).
  - [x] T14.1.5 Két fül (Tech 7.3): az A fül túrája közben megnyitott B fül nem indít túrát, és a
    felhasználó tányérját mutatja (teszt). Ha a Keret a túra közben a másik fülön megváltozik, a
    túra véget ér, mint a `Kihagyom`.
- [x] **S14.2 — A mintatányér** · *Kész, ha:* bármely érvényes Kerethez és „legutóbb
  használt" értékekhez determinisztikusan kiválasztható a mintatányér és a rögzítendő gramm,
  vagy tudható, hogy a rövid túra jön; egység- és tulajdonság-alapú tesztekkel.
  - [x] T14.2.1 `config.json`: `tour.candidates` — mintatányér-jelöltek sorrendben (az első:
    `tojas`, `brokkoli`, `olaj`), mindegyikben egy rögzítendő fehérjeforrással. A
    `pnpm validate-data` ellenőrzi: minden id létezik és nincs kivezetve; egy jelölt három id-ja
    különböző; a rögzítendő id a három egyike, és az alapanyagnak van fehérjéje. Mivel a
    `validateConfig` nem látja az alapanyaglistát, ehhez a szkriptben egy új, a két fájlt
    együtt néző ellenőrzés kell (`src/data/validate.ts`), tesztekkel minden hibaesetre.
  - [x] T14.2.2 `src/domain/tour.ts` (Tech 7.6; tiszta, szinkron, a `computePlateView`-val és
    a rögzített referenciákkal): az első jelölt, amelyre (a) rögzítés nélkül ✓, és (b) a
    fehérjeforrás a kiszámolt grammal rögzítve olyan ⚠-t ad, amelynek ⚠-sorai között nincs
    arány-, 0 g- és kerekítés-sor (a kcal-sor megengedett), az első sor a fehérje „fölött"
    sora, és a `pinCause` a rögzített alapanyagot egymagában nevezi meg. A rögzítendő gramm:
    a legkisebb 10-zel osztható érték, amellyel az alapanyag egyedül legalább 3 g-mal a
    fehérjesáv teteje fölé visz; ha ez nagyobb a beírható maximumnál (`MAX_TYPED_GRAMS`), a
    jelölt kiesik. A workerben külön üzenettípus és külön várakozó hely futtatja.
  - [x] T14.2.3 Ha egyik jelölt sem felel meg: **rövid túra** (1., 2. és 6. lépés, 1–3-ig
    számozva) mindig az **első** jelölt három alapanyagával, rögzítés nélkül; a 2. lépés
    buboréka azt magyarázza, ami a képernyőn van (✓ vagy ⚠).
  - [x] T14.2.4 Tesztek, kézi esetek: a PRD 6.4 példakerete (étkezésenként Zs 45–70 g,
    SzH 5–10 g, F 20–25 g; a jelölt a tojás, a rögzítés grammja a fenti szabályból); szűk
    zsírsáv (pl. Zs 45–52 g, F 20–25 g), amelynél a zsír vezetne → következő jelölt vagy rövid
    túra; 0 g-hoz közeli szénhidrát-alsó határ, amelynél a rögzítés „0 g-ra szorult" sort adna → elutasítva; kcal-sáv,
    amelynél a ⚠-ban kcal-sor is van → elfogadva. Fast-check véletlen érvényes Keretekkel és
    véletlen „legutóbb használt" értékekkel a jelöltek alapanyagaira, a választótól független
    ellenőrzésekkel: a választás determinisztikus (kétszer futtatva ugyanaz); elfogadott
    jelöltnél a rögzítendő gramm 10-zel osztható, legfeljebb `MAX_TYPED_GRAMS`, és a
    fehérjeforrás fehérjéje egyedül legalább 3 g-mal a sáv teteje fölött van, 10 g-mal
    kevesebbel viszont nem; rövid túránál a tányér az első jelölt. A fő szálas tartalék
    (worker nélkül, worker-hibánál) ugyanazt választja, mint a worker.
- [x] **S14.3 — Kiemelés és buborék** · *Kész, ha:* a túra kiemelése és a tippek buboréka
  320 px-en 200%-os betűvel, képernyőolvasóval és rendszer-visszalépéssel is használható.
  - [x] T14.3.1 Kiemelés (UX 8.3, Tech 7.6 UI-réteg): a képernyő elsötétül, csak a következő
    célelem világos és koppintható; a célelem ős-láncán a testvérek `inert`-ek. A túra rétege
    `data-modal-keep`, a nyitott lap fölött. A buborék a célelem fölött vagy alatt; ha nincs
    helye (billentyűzet, 320 px 200%-kal), a látható terület tetejére dokkol, és a célelem
    a látható részbe gördül. A túra a saját `inert`-jeit maga tartja nyilván, és lapnyitás,
    -zárás és lépésváltás után újraszámolja; teszt: a választó bezárása után a 2. lépés
    céleleme koppintható.
  - [x] T14.3.2 Fókusz és felolvasás: lépésváltáskor a fókusz a buborék szövegére kerül; a
    buborék neve „Bevezető, {n}. lépés a {m}-ból" (rövid túrán m = 3; S13.7 óta 7 és 4:
    „a 7-ből", „a 4-ből"). `Kihagyom` minden lépésen elérhető, a záró lépés kivételével.
  - [x] T14.3.3 Rendszer-visszalépés (Tech 7.6): a túra induláskor saját history-réteget tesz
    le (`openLayer`). Nyitott lapnál (csak az 1. lépésben, a választó) a vissza a lapot zárja,
    a már kipipált tételek lekerülnek a mintatányérról, és a túra az 1. lépés elejére áll (a
    `+ Alapanyag`-ra mutat); lap nélkül a túra rétegét veszi le, ami a túrát zárja, mint a
    `Kihagyom`. Ha a túra nyitott lapnál ér véget (`Kihagyom` a választóban, vagy a Keret
    másik fülről változik), előbb a lap zárul a saját záró függvényével, utána a túra rétege.
    Teszt: `Kihagyom` nyitott választónál → a lap zárva, a felhasználó tányérja változatlan,
    és egy vissza nem lép ki az appból.
  - [x] T14.3.4 Mozgás: `prefers-reduced-motion` mellett nincs áttűnés. Az iOS-tipp és a
    mentés-hiba sávja a túra alatt rejtve, utána a helyükön.
  - [x] T14.3.5 Tipp-buborék: nem modális, nem sötétít, `Értem` gombbal; a célelem mellett,
    a gombokat nem takarja; képernyőolvasónak „Tipp" nevű régió (mint az iOS-tippé). A célelem
    rétegében jelenik meg (a 4. tipp a választó lapján belül), hogy nyitott lapnál se legyen
    `inert` (Tech 7.6 UI-réteg); teszt: a 4. tipp `Értem`-je nyitott választónál működik.
- [x] **S14.4 — A hat lépés** (F 3., UX 8.3) · *Kész, ha:* üres böngészőben a Keret → túra →
  üres Tányér út, a kihagyás és a Keretről újraindítás végigmegy (e2e, Pixel 7 és iPhone 14).
  - [x] T14.4.1 1. lépés: `+ Alapanyag` → a választó tetején egy „Bevezető" sor a három
    tétellel; csak ezek koppinthatók, a `Hozzáadás` gomb csak mind a három pipa után
    (`Hozzáadás (3)`) válik élővé. Amíg a mintatányér-választás fut, a sor nem látszik (Tech 7.6).
  - [x] T14.4.2 2. lépés: grammok, ✓, makrósor; buborék `Tovább` gombbal.
  - [x] T14.4.3 3. lépés: a fehérjeforrás grammjába a kiszámolt érték beírása (rögzít). A túra
    céleleme csak a gramm-mező; a rögzítő ikon a túra alatt nem koppintható. A túra
    akkor lép tovább, ha bármely beírt értékkel olyan ⚠ jön, amely a T14.2.2 (b) feltételét
    teljesíti. ✓ esetén a buborék többet kér; más ⚠ esetén (pl. a zsír vezet) a megadott
    számot kéri újra (F 7.).
  - [x] T14.4.4 4. lépés: a ⚠ panel magyarázata (címsor, ok, előzetes); `Tovább`.
  - [x] T14.4.5 5. lépés: `{Alapanyag} feloldása` → ✓.
  - [x] T14.4.6 6. lépés: záró buborék, `Kezdjük` → a mintatányér eltűnik, és a felhasználó
    saját tányérja látszik (első indításkor üres Tányér).
  - [x] T14.4.7 A Keret alján `Bevezető újra` szöveges gomb: a Tányérra lép és elindítja a
    túrát (kérdés nélkül: a felhasználó tányérja nem változik). Csak mentett Kerettel aktív:
    amíg a mezők eltérnek a mentettől, vagy amíg egy visszavonás-sáv látszik, halvány és nem
    koppintható. A tippeket nem állítja vissza. Teszt: nyitott visszavonás-sávnál a gomb nem
    indít, a sáv eltűnése után igen.
  - [x] T14.4.8 Playwright: teljes túra; kihagyás az 1. és a 4. lépésnél; újraindítás meglévő
    tányérral (a tányér utána ott van); meglévő felhasználó v1-es adattal (egyszer indul); rövid
    túra; újratöltés túra közben (T14.1.4).
  - [x] T14.4.9 A meglévő e2e-k átállítása: a seedek (`e2e/home.spec.ts`, `custom.spec.ts`,
    `pwa.spec.ts`) `schemaVersion: 2`-re, `ui.tourDone: true`-val és minden tipp-azonosítóval a
    `tipsSeen`-ben (a v1-es seedben a migráció visszaállítaná a `tourDone`-t). A seed nélküli
    első indítás tesztje (T6.3.3) és a Tech 6.4 e2e-je `Kihagyom`-mal lép át a túrán; egy teszt
    végigmegy rajta. Egy kifejezetten v1-es seed marad a „meglévő felhasználó" tesztnek.
- [x] **S14.5 — Helyi tippek** (UX 8.4) · *Kész, ha:* a hat tipp mindegyike az első alkalomkor,
  egyszer jelenik meg, a túra alatt soha, és egyszerre legfeljebb egy; tesztekkel.
  - [x] T14.5.1 Tipp-motor: `ui.tipsSeen` (tipp-azonosítók); egyszerre egy, ha több esedékes,
    a lista sorrendjében az első; látottnak számít `Értem`-re vagy ha a felhasználó a
    célelemet használja.
  - [x] T14.5.2 Tipp 1 — sor-műveletek: az első saját ✓ tányérnál az első sor nevén.
  - [x] T14.5.3 Tipp 2 — mentés: ✓ új, nem `Kész`-elt tányéron a `Tányér mentése` gombon, az
    1. tipp után, amíg nincs mentett tányér és a „legutóbb használt" üres (ezt csak a `Kész`
    és a mentés tölti, így ez jelzi, hogy még egyik sem volt). Ha a feltétel már nem áll, a
    tipp látottnak számít (akkor is, ha meg sem jelent).
  - [x] T14.5.4 Tipp 3 — mentett tányér: az első Tányérjaimból megnyitott tányérnál a fejléc
    alatti sornál.
  - [x] T14.5.5 Tipp 4 — saját alapanyag: a választóban az első „Nincs ilyen a listában"
    esetnél a `+ Saját alapanyag` gomb mellett.
  - [x] T14.5.6 Tipp 5 — ⚠ rögzítés nélkül: az első olyannál, ahol van elsődleges gomb, azon.
    Ha nincs (pl. 8 alapanyagnál `full` vagy `deadEnd` súgóval), a tipp nem jelenik meg, és
    nem számít látottnak.
  - [x] T14.5.7 Tipp 6 — több rögzítés: az első ⚠-nál legalább két rögzítéssel, az
    elsődleges feloldó gombon (`{Alapanyag} feloldása`), amely mindig a panel alján látszik.
  - [x] T14.5.8 Tesztek: egység a motorra (sorrend, egyszer, túra alatt nem, a 2. tipp
    feltétele, az 5. tipp elsődleges gomb nélkül); e2e mind a hat tippre (a seedek a
    `tipsSeen`-nel olcsóvá teszik).
- [x] **S14.6 — Szövegek** · *Kész, ha:* a túra és a tippek szövegei a `src/texts/hu.ts`-ben
  vannak, a Folyamatok 7. táblázatával egyezően.
  - [x] T14.6.1 A túra, a rövid túra, a `Bevezető újra` és a hat tipp szövegei (F 7.). Az
    S13.2 szabálya szerint (kiírva „g", felolvasva „gramm"): a túra 3. lépésének három
    szövege a beírandó számot felolvasva „{n} gramm, nyersen" alakban mondja, a 4. tipp
    „100 grammra"; a többi túra- és tippszövegben nincs mértékegység. A makrók a túra
    szövegeiben is kalória, zsír, szénhidrát, fehérje sorrendben állnak.
  - [x] T14.6.2 👤 A szövegek átnézése a saját telefonodon, a túra végigjárásával.

---

## E15 — Vonalkód

*Cél: a felhasználó a csomagolt terméket beolvasva vagy a számát beírva is megtalálja. Forrás: PRD
4/16, 6.2, 6.5; F 6.1, 6.1b, 6.2, 7.; UX 5., 5.1, 6.; Tech 5.1, 5.5, 7.2, 8.4. A kódolás a
dokumentumok jóváhagyása után indul.*

*A felhasználó döntése (2026-12-26): beolvasás és beírás is kell; ismeretlen kód →
felvitel sajátként; minden vonalkódos termék saját sort kap a listában;
a név lehet azonos, a márka külön mező.*

- [ ] **S15.1 — Próba valódi telefonon** (Tech 8.4) · *Kész, ha:* a dekóder a buildelt appban, a
  CSP mellett, repülőgép-módban is olvas egy EAN-13 kódot iPhone-on (böngészőből és a
  kezdőképernyőről) és Androidon.
  - [ ] T15.1.1 `zxing-wasm` a buildben: `locateFile`, `wasm` a gyorsítótárban, CSP.
  - [ ] T15.1.2 👤 Kipróbálás a saját telefonodon. Ha a kezdőképernyőről nem megy, a beírás marad,
    és újra egyeztetünk.
- [ ] **S15.2 — Vonalkód és címkés forrás a listában** (Tech 5.1, 5.5) · *Kész, ha:* a
  `validate-data` az új mezőket ellenőrzi, a `data/README.md` leírja; tesztekkel.
  - [ ] T15.2.1 `src/domain/barcode.ts`: normalizálás, ellenőrző szám, kimért áru; egységtesztek.
    (Az ellenőrző szám és a kimért áru szabálya már kész a `src/data/validate.ts`-ben, PR #26;
    az S15.3 emeli át közös helyre, a normalizálással.)
  - [x] T15.2.2 `brand` (a név + márka egyedi), `barcodes` és `source.db: "label"` a típusban és az ellenőrzésben.
- [ ] **S15.3 — Keresés beírt vonalkóddal** (F 6.1) · *Kész, ha:* a teljes kód megtalálja a gondozott
  és a saját alapanyagot; a hiányos, a hibás, a kimért és az ismeretlen kód a saját szövegét kapja.
- [ ] **S15.6 — Márka a név mellett** (PRD 6.2; F 6.1, 6.2, 7.; UX 5., 6.) · *Kész, ha:* a választó,
  a csere és a tányér sora mutatja a márkát, a kereső megtalálja, a saját alapanyagon megadható,
  és két azonos nevű alapanyag a mondatokban is megkülönböztethető. Az S15.4 előtt.
  - [x] T15.6.1 A gondozott listán: választó, csere, tányér, kereső, mondatok (ketara-app PR #26).
  - [ ] T15.6.2 Márka a saját alapanyagon.
- [ ] **S15.4 — Vonalkód a saját alapanyagon** (F 6.2; Tech 7.2) · *Kész, ha:* a mező menthető,
  szerkeszthető, foglalt kódnál szól; a v2 → v3 migráció tesztelve.
- [ ] **S15.5 — Beolvasás kamerával** (F 6.1b; UX 5.1) · *Kész, ha:* az ismert, az ismeretlen, a
  már tányéron lévő és a tele tányéros eset is működik; engedély nélkül a beírás felé visz; a
  kamera minden bezáráskor leáll; e2e álkamerával. Függ: S15.1–S15.4.

---

## Nyitott pontok a dokumentumok között

Ezeket a backlog írásakor vettem észre; egyik sem blokkolja az indulást, de a ticketeknél
dönteni kell róluk.

1. ~~**Betűtípus:**~~ eldöntve 2026-11-15: rendszerbetű (UX 9.); a Tech terv 2. ennek
   megfelelően frissült (v0.6). → T11.5.1 kész.
2. **A prototípus forrása** (`solver.js`, `app.html`) nincs a `ketara-artifacts` repóban, csak a
   projekt mappában (`ux/prototipus/src/`). Az orákulum-teszt (S2.4) és a tipp-logika portja
   (S8.3) ebből dolgozik.
3. **A Tech terv 1.** még „PRD v1.2 teljes v1-es scope"-ot ír; az aktuális a v1.5. A v1.3–v1.4
   csak az iOS-tippel és a szénhidrát pontosításával bővült; a v1.5 új scope-elemet hoz, az
   interaktív bevezetőt (PRD 4/15, 6.8; E14).

## Döntésnapló

| Dátum | Döntés | Indok |
|---|---|---|
| 2026-11-13 | Backlog epic → story → ticket bontásban, egy `.md` fájlban, pipálható listákkal | a felhasználó kérése |
| 2026-11-13 | Egyelőre nincs saját domain; az alfa a GitHub Pages címén fut | a felhasználó döntése; költözéskor a tesztelők adatai a régi címen maradnak |
| 2026-11-13 | Szénhidrát rosttal együtt (a korábbi „rost nélkül” aznap felülírva) | az orvos a rosttal együtti CH-t nézi |
| 2026-11-13 | Az epicek a Tech terv 14. munkasorrendjét követik, E0 a felhasználó előfeltételeivel | egy sorrend a tervben és a backlogban |
| 2026-11-13 | A T2.2.8 ellenőrzése: rögzített hibalista (`pnpm mutate:solver`), csak a `tests/solver/unit/` számít, az eredmény a PR-ba kerül | a második átnézés szerint a korábbi megfogalmazás nem volt ellenőrizhető; a felhasználó jóváhagyta |
| 2026-11-13 | Minden megoldó-modulnak saját egységteszt-fájl kell (S2.2, T2.2.1–T2.2.8) | a felhasználó kérése a ketara-app PR #3 átnézése után: a modulok addig csak a `solvePlate`-en keresztül voltak tesztelve, és két szándékos hiba átment |
| 2026-11-15 | Betűtípus: rendszerbetű (T11.5.1) | a felhasználó döntése; nincs letöltés, a meglévő elrendezés-tesztek erre hangoltak |
| 2026-11-15 | Ideiglenes app-ikon (fehér K a zöld akcentuson); a végleges ikon később a felhasználótól | a felhasználó döntése |
| 2026-11-15 | Az iOS-tipp minden iOS-böngészőben (kivéve az alkalmazásba építetteket), és az első Kereten is (S11.3) | a felhasználó döntése; ketara-app PR #15 |
| 2026-11-21 | Új E14 — Interaktív bevezető: vezetett első tányér mintatányéron a saját Kerettel, hat lépés, `Kihagyom` + `Bevezető újra` a Kereten, meglévő felhasználóknál egyszer magától indul, hat helyi tipp | a felhasználó döntései az interjúban; az app ma semmit nem magyaráz el az első Keret mondatán túl |
| 2026-11-21 | Az E14 a külső tesztelők (S12.3) előtt készül el; az E13 szám az alfa-javításoké marad | a bevezető a tesztelőknek szól, és a visszajelzésük róla is szól |
| 2026-11-28 | Új S13.1: a makrók sorrendje mindenhol kalória, zsír, szénhidrát, fehérje; a kalóriasor „Kalória (nem kötelező)"; az E14 előtt | alfa-visszajelzés; a felhasználó döntései; a túra szövegei így már az új sorrendet tanítják |
| 2026-11-29 | Új S13.2: kiírva mindenhol „kcal" és „g" (a makró-értékek után is), kimondva „kilokalória" és „gramm"; rövidítések Zs, SzH, F (CH, Fe helyett) | a felhasználó döntései; a makrósorban a „g" hiányzott, a felolvasás vegyes volt |
| 2026-11-29 | S13.2 felolvasás köre: a külön felolvasott szövegek, a ⚠ sorok és a kalóriasor; az előnézetek és listák nem | a felhasználó döntése (interjú); a ⚠ sor a legfontosabb üzenet, az előnézetek párosítása sok kettőzött szöveget hozna |
| 2026-12-11 | Új S13.3: a `+ Új tányér` gomb a többi gomb alakját kapja (nem tölti ki a Tányérjaim alját) | alfa-visszajelzés: az üres Tányérjaim képernyőn a gomb a képernyő nagy részét lefedte |
| 2026-12-12 | Új S13.4: a fő képernyő neve „Tányér-kalkulátor" (kis cím a fejléc fölött), a lapok vissza gombja „‹ Tányér-kalkulátor" | alfa-visszajelzés: a „Vissza" nem mondta meg, hova visz; a felhasználó döntései (a név a gombon és a fő képernyőn is; kis cím a fejléc fölött) |
| 2026-12-12 | Új S13.5: a „Kész" helyett „+ Új tányér" a fő képernyőn; a „legutóbb használt" csak mentésre frissül | alfa-visszajelzés: a „Kész" hatása láthatatlan volt; a felhasználó döntései (név, kérdés nem mentett munkánál, csak a mentés jegyez meg) |
| 2026-12-12 | Új S13.6: a cél-sáv felül, teljes szélességben a fő képernyőn és a Tányérjaimban, alatta a navigáció és a cím | a felhasználó visszajelzése: a két képernyő fejléce nem volt egységes; a döntést képernyőképek alapján hozta |
| 2026-12-12 | Új S13.7: a bevezető végén és kihagyás után egy buborék megmutatja, hol indítható újra (az „Étkezési cél” sávon) | a felhasználó visszajelzése: nem derült ki, hol lehet újrajátszani; a döntései: új utolsó lépés kiemeléssel, kihagyáskor is |
| 2026-12-13 | Új S13.8: a kereső fókuszkor csak a külső keretet kapja | a felhasználó jelzése: két kiemelés látszott; a döntése: csak a külső keret marad |
| 2026-12-26 | Új E15 — Vonalkód: beolvasás kamerával és keresés beírt számmal | a felhasználó döntése; az alapanyaglista összeállításakor merült fel |
