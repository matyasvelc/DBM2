# TODOs a otevřené otázky

Stav 28. 11.: data stažena (118 hráčů, 9 058 her), analýza hotová, výsledky v
`docs/dokumentace.md`. Notebooky mají uložené výstupy (`python -m tilt.run_all`).

## Hotovo
- [x] Sběr dat, čištění (301 remaků, 2 chybějící zápasy), anonymizace, featury
- [x] H1–H3 + selection bias, citlivost na práh session (20/30/45/60) a na váhy výkonu
- [x] Kontrola regrese k průměru, varianty k = 1/2/3, přísnější H2 (≤ 10 min vs > 30 min)
- [x] H3 s kontrolou pořadí hry v session; `early_ff` vyřazen (= hlasování o remaku)
- [x] Simulace kalibrace a síly na reálné struktuře
- [x] Profily: reliabilita tiltu ≈ 0 → clustering podle chování místo tiltu
- [x] Dokumentace (sekce 1–8)

## Otevřené (odloženo)
- [ ] **MMR kompenzace** — hlavní vysvětlení vyššího winrate po prohrách. Měření přes rank
      soupeřů (`LEAGUE-V4 by-puuid`, 5 req/hra → podvzorek ~500 her ≈ 50 min), ale API
      vrací *aktuální* rank, ne MMR v době hry. Zatím jen jako diskuze.
- [ ] **Prezentace** — zatím neřešíme.
- [ ] **k = 3 v session** vychází −5,5 p.b. (n = 142, p = 0,16) — jediný záporný odhad;
      víc dat by ukázalo, zda jde o šum.
- [ ] Zobecnění na jiný tier (např. Gold), stejné testy.

## Technické
- [ ] Notebooky 02/03 používají `display()` — fungují jen v Jupyteru (ne jako skript).
- [ ] Po skončení semestrálky zneplatnit API klíč (byl sdílen v chatu).
