# TODOs a otevřené otázky

Poznámky k věcem, které nejde rozhodnout bez kompletních dat. Pořadí ≈ priorita.

## Po doběhnutí stahování (`python -m tilt.collect`)

- [ ] Přepočítat pipeline: `preprocess` → `anonymize` → `features`, zkontrolovat
      `data/interim/cleaning_report.json` (kolik chybějících zápasů, remaků).
- [ ] Spustit notebooky 01 → 04 a uložit je **s výstupy** (jsou součástí dokumentace).
- [ ] Commitnout `data/processed/*.parquet` (anonymizovaná data patří do odevzdání).

## Rozhodnutí závislá na datech

- [ ] **Práh session (`SESSION_GAP_MIN = 30`)** — v 01_eda je histogram pauz.
      Na prvních 16 hráčích je jasně bimodální (vrchol ~5 min a ~1 den), 30 min sedí
      na začátku údolí. Ověřit na celých datech; případně zkusit 20/45/60 min jako
      **citlivostní analýzu** (výsledky H1/H2 by se neměly kvalitativně měnit).
- [ ] **Definice „rage-queue“ pro H2** — teď `gap <= SESSION_GAP_MIN`. Zvážit
      přísnější (`<= 10 min`), pokud bude dost dat. Pozor: minimum je dáno délkou
      fronty + champ selectu (~3–5 min), takže „okamžitě“ ≈ pod 10 min.
- [ ] **`k` pro streak** — default 2 prohry. Ukázat i k=1 a k=3 (k=3 může mít málo dat).
- [ ] **`MIN_GROUP_FOR_Z = 5`** — kolik her má hráč na vedlejších pozicích; kolik řádků
      ztratí `perf_index` (na vzorku 3.5 %).
- [ ] **Složení `perf_index`** — rovné váhy 7 metrik. Zkontrolovat korelace z-metrik
      (01_eda); pokud jsou některé silně korelované (gold/cs/damage), zvážit PCA
      (1. komponenta) jako alternativní index → citlivostní analýza.
- [x] **Simulace (04)** — přepnuto na `simulate_on_real_structure` (reálné časy/sessions,
      generují se jen výsledky). Síla testu tak odpovídá přesně našim datům.
      Předběžná čísla níže jsou ze syntetické struktury → po datech přepsat z 04.
- [ ] Notebook 04 se 100 simulacemi × 10 scénářů trvá řádově minuty až desítky minut —
      pro rychlý test `N_SIM=5` (env proměnná).

## Metodologické body do dokumentace / prezentace

- [ ] **Streak bias (Miller & Sanjurjo 2018)** — na simulaci s ~80 hrami/hráče je
      zkreslení malé (~−0.5 p.b.), na 16 reálných hráčích −1.8 p.b. Ukázat oboje.
- [ ] **Síla testu** — předběžně (simulace, 120 × 80 her): efekt −5 p.b. v rámci session
      odhalíme v ~90 %, −3 p.b. v ~50 %, −2 p.b. v ~10 %. Negativní výsledek = „efekt je
      menší než ~5 p.b.“, ne „tilt neexistuje“.
- [ ] **MMR kompenzace** — nemáme MMR soupeřů. Možné proxy (rozhodnout, zda stojí za to):
  - průměrný rank soupeřů přes `LEAGUE-V4 by-puuid` = 5 dalších requestů na hru
    (~50 000 requestů → nereálné s dev klíčem; šlo by na podvzorku ~500 her)
  - `gold_diff_vs_opp` / `laning_gold_xp_adv` jako „jak silný byl soupeř na lajně“
    (ale to je zároveň výsledek výkonu → endogenní, opatrně)
- [ ] **Selection bias** — `continues_session` po prohře vs. výhře (02, poslední sekce).
      Diskutovat oba směry zkreslení.
- [ ] **Regrese k průměru u `perf_index`** — po prohře byl výkon často podprůměrný,
      další hra se „vrací“ k průměru → může maskovat tilt nebo vytvářet zdánlivé
      zlepšení. Kontrola: přidat `perf_index` minulé hry do regrese.
      (Na 16 hráčích vyšel výkon po ≥2 prohrách v session *vyšší*, +0.19 — možná
      právě tohle, nebo selekce, nebo šum.)
- [ ] **Left-censoring streaků** — historie je jen posledních 80 her, streak na začátku
      historie je podhodnocený. Dopad malý (týká se jen prvních pár her hráče).
- [ ] **Duo partneři / premade** — nerozlišujeme solo vs. duo (API to přímo neříká).

## Volitelné rozšíření

- [ ] Clustering hráčů (03) dělat jen pokud `split_half_reliability` d_win/d_perf > ~0.3.
      Jinak popsat jako slepou uličku (a to je validní výsledek).
- [ ] Citlivostní analýza přes tier — stáhnout menší vzorek z jiného ranku (např. Gold)
      a zjistit, jestli se výsledek liší (zadání: „je výsledek obecný?“).

## Technické

- [ ] `RATE_LIMITS` má teď rezervu (19/1 s, 95/2 min) — běžící stahování ještě používá
      původní 20/100 (občas 429, zdrží ~76 s, neškodné).
- [ ] Notebook 02 používá `display()` — funguje jen v Jupyteru (ne jako skript).
- [ ] Po skončení semestrálky zneplatnit API klíč (byl sdílen v chatu).
