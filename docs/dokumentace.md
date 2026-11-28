# Efekt tiltu v League of Legends — dokumentace

> Stav: sekce 1–4 jsou rozepsané, výsledky (5–8) čekají na kompletní data.
> Místa k doplnění jsou označena `TODO`.

## 1. Formulace problému

*Tilt* je v hráčské komunitě označení pro stav frustrace po neúspěchu, kdy hráč hraje
hůř a dělá horší rozhodnutí. Běžná rada zní „po dvou prohrách přestaň hrát“.
Zajímá nás, zda je tento efekt **měřitelný v datech** a jak velký je.

**Hlavní otázka:** Zhoršuje série proher individuální výkon a šanci na výhru v další hře?

**Hypotézy**

| | Hypotéza | Co měříme |
|---|---|---|
| H1 | Po ≥ 2 prohrách v řadě je nižší winrate a horší individuální výkon než po výhře. | `win`, `perf_index`, z-score metrik |
| H2 | Pokles je výraznější, když hráč po prohře hned hraje další hru (bez pauzy). | interakce prohra × krátká pauza |
| H3 | Tilt se projeví i chováním: střídání šampionů, hra mimo hlavní roli, pingy, surrendery. | `switched_champion`, `is_main_position`, pingy, surrender |

Doplňková otázka: **Kdo po prohře hraje dál?** (selection bias — viz 6.)

## 2. Data

**Zdroj:** oficiální Riot Games API, Development API key.

1. `LEAGUE-V4` — seznam hráčů v Ranked Solo/Duo, tier **Emerald I–IV**, server **EUNE**
   (2 stránky × 4 divize = 1 640 kandidátů).
2. Filtr: aktivní hráči s ≥ 100 hrami v aktuálním splitu (1 008 hráčů), z nich náhodný
   výběr **120 hráčů** (pevný seed → reprodukovatelné).
3. `MATCH-V5` — posledních **80 her** Ranked Solo/Duo (`queue=420`) každého hráče,
   plný detail zápasu.

**Proč jeden tier:** omezuje rozdíly ve skillu a tím i rozdílné chování matchmakingu.
Emerald je populační, dost hráčů má dlouhou historii.

**Proč 120 × 80:** rate limit dev klíče (100 req / 2 min) → ~9 700 requestů ≈ 3,2 h;
klíč platí 24 h. Simulace (notebook 04) ukazuje, jak velký efekt lze s tímto
vzorkem odhalit.

**Etika a anonymizace:** PUUID a matchId jsou nahrazeny solenými SHA-256 hashi
(sůl je tajná a není v repozitáři), herní jména se vůbec neukládají. Surová data
s identifikátory nejsou součástí odevzdání.

**Velikost po čištění:** `TODO` her, `TODO` hráčů, období `TODO`, patche `TODO`.

## 3. Předzpracování a feature engineering

### Čištění (`preprocess.py`)
* odstraněny remaky (`gameDuration < 300 s`) a nedokončené hry — `TODO` %
* zápasy, které se nepodařilo stáhnout — `TODO`
* jeden řádek = jeden sledovaný hráč v jednom zápase; ostatních 9 hráčů slouží jen
  jako kontext (zabití týmu, soupeř na stejné pozici, AFK spoluhráč)

### Normalizace výkonu
Výsledek hry je zašuměný (ovlivňuje ho dalších 9 hráčů), proto sledujeme i
**individuální metriky za minutu**: smrti, KDA, CS, zlato, damage, vision score,
kill participation.

Tyto metriky silně závisí na roli (support téměř nefarmí). Proto je převádíme na
**z-score v rámci hráče a pozice** — „o kolik směrodatných odchylek byl hráč lepší/
horší než jeho vlastní průměr na této pozici“. Skupiny s < 5 hrami se nenormalizují.

`perf_index` = průměr těchto z-score (u smrtí s opačným znaménkem).
Validace: `perf_index` odliší výhru od prohry s AUC `TODO` — měří výkon, ale není
s výsledkem totožný.

### Lag atributy a sessions (`features.py`)
| atribut | význam |
|---|---|
| `prev_win`, `loss_streak`, `win_streak` | výsledek minulé hry, délka série před hrou |
| `gap_min` | pauza mezi koncem minulé a začátkem této hry |
| `session_id`, `game_in_session` | session = hry s pauzou ≤ 30 min |
| `session_loss_streak` | série proher jen v rámci aktuální session |
| `switched_champion`, `switched_position`, `is_main_position` | změna chování |
| `games_last_24h`, `hour`, `weekday` | únava / denní doba |
| `continues_session` (*lead*) | zda hráč po hře do 30 min hraje další — jen pro analýzu selekce |

**Volba prahu session:** rozdělení pauz mezi hrami (log škála) je bimodální —
vrchol kolem 5 minut (fronta + champ select) a kolem 1 dne. Práh 30 min leží v údolí.
`TODO: graf eda_gap_distribution, citlivostní analýza 20/45/60 min.`

## 4. Metodologie

### Proč ne jen jednoduchý test
Naivní postup — porovnat winrate her „po 2 prohrách“ a „po výhře“ χ² testem — má
tři problémy:

1. **Hry nejsou nezávislé.** Každý hráč přispívá ~80 hrami; p-hodnoty jsou příliš optimistické.
2. **Zkreslení z podmiňování na sérii** (Miller & Sanjurjo, 2018). V konečné posloupnosti
   nezávislých her je očekávaný winrate „po sérii proher“ i bez jakéhokoli tiltu
   systematicky jiný než „po výhře“. Stejný problém vedl k mylnému vyvrácení „hot hand“
   efektu v basketbalu.
3. **Rozdíly mezi hráči.** Slabší hráči mají více sérií proher i nižší winrate →
   bez kontroly by se rozdíl ve skillu tvářil jako tilt.

### Použité postupy (od nejjednoduššího)
| úroveň | metoda | řeší |
|---|---|---|
| 1 | χ² (winrate), Mann-Whitney U (metriky), Holmova korekce | popis, velikost efektu |
| 2 | párový test přes hráče (Wilcoxon) | nezávislost (jednotka = hráč), rozdíly mezi hráči |
| 3 | **permutační test uvnitř hráče** | vše výše + zkreslení z podmiňování na sérii |
| 4 | logit / OLS s cluster-robust SE (cluster = hráč) | kontrola více proměnných naráz |

**Permutační test:** v rámci každého hráče zachováme časy a sessions, ale náhodně
přeházíme, která hra skončila jak. Přepočítáme série a statistiku. Opakujeme 5 000×.
Získáme rozdělení statistiky „kdyby pořadí výsledků nehrálo roli“ — včetně
zkreslení z bodu 2 (jeho velikost = průměr nulového rozdělení).

### Validace metodiky na simulaci (notebook 04)
Na skutečné časové struktuře dat generujeme výsledky se **známým** efektem:
* bez tiltu → test by měl zamítat v ~5 % (kalibrace) — `TODO výsledek`
* tilt −2 až −10 p.b. → jak často ho test najde (síla) — `TODO výsledek`

Předběžně (syntetická struktura, 120 × 80 her): −5 p.b. odhalíme v ~90 %, −3 p.b. v ~50 %.
**Pokud na reálných datech nic nenajdeme, znamená to „efekt je menší než ~X p.b.“,
nikoli „tilt neexistuje“.**

### Prediktivní modely (notebook 03)
Logistická regrese, Random Forest a XGBoost predikují `win` (resp. `below_usual`)
**jen z informací známých před hrou**. Očekáváme accuracy ~50–55 % — matchmaking
cílí na 50 % šanci. Zajímá nás, zda modely překonají baseline (log-loss, AUC) a které
proměnné nesou signál (koeficienty, permutační důležitost).
Validace `GroupKFold` podle hráče — hráč nikdy není v trénovacích i testovacích datech.

### Volitelně: profily hráčů
Pro každého hráče rozdíl winrate/výkonu po prohře vs. po výhře a chování po prohře.
Před clusteringem ověřujeme **split-half reliabilitu** (liché vs. sudé sessions) — z 80
her může být „citlivost na tilt“ jednotlivce neměřitelná.

## 5. Výsledky
`TODO`

### H1
### H2
### H3
### Selection bias
### Modely

## 6. Interpretace a omezení
* **MMR kompenzace** — po sérii proher klesá skryté MMR a matchmaking přiřadí slabší
  soupeře. Pokles winrate kvůli tiltu tak může být částečně vyrovnán → odhad efektu na
  `win` je spíš dolní mez. `perf_index` je vůči tomu robustnější jen částečně (proti
  slabším soupeřům se hraje „lépe“).
* **Selection bias** — po prohrách část hráčů přestane hrát. Do skupiny „po 2+ prohrách“
  se dostanou jen ti, kdo pokračovali. `TODO: kolik a jakým směrem.`
* **Regrese k průměru** — `TODO`
* **Šum ve výsledku hry** — o výsledku rozhoduje 10 hráčů.
* **Kauzalita** — observační data; nevíme, *proč* hráč pokračoval nebo změnil šampiona.
* **Zobecnění** — jeden tier, jeden server, jedno období.
* **Left-censoring** — známe jen posledních 80 her hráče.

## 7. Slepé uličky a problémy
* První spuštění sběru dat skončilo chybou 401, i když byl klíč platný — nově
  vygenerovanému klíči chvíli trvá, než začne fungovat.
* Klient pro API s přesným klouzavým oknem občas dostal 429 — Riot počítá limity
  v pevných oknech a přičítá se síťová latence → přidána rezerva (95 místo 100 / 2 min).
* Pole `positionAssignedByMatchmaking`, `selectedRolePreferences`, `wasAfk` existují
  jen v novějších patchích → nelze je použít jako hlavní proměnné (autofill).
* Chyba v jednotkách času (`datetime64[ms]` vs. ns) dávala nesmyslné `games_last_24h` —
  odhaleno ruční kontrolou jednoho hráče.
* `TODO: další během analýzy`

## 8. Závěr
`TODO`

## Literatura
* Miller, J. B., & Sanjurjo, A. (2018). Surprised by the Hot Hand Fallacy? A Truth in the
  Law of Small Numbers. *Econometrica*, 86(6), 2019–2047.
* Riot Games Developer Portal — https://developer.riotgames.com/apis
