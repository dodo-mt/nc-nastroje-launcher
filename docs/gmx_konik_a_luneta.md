# GMX 400 – koník (Reitstock / Pinole) a lunéta (Lünette) v NC programoch

Zistené čítaním programov z Klingelnbergu (nič sa nemenilo), 2026-12-09.
Koreň: `L:\GMX400\PROGRAMY Z MASINY Z KLINGERU\WKS.DIR\` (478 priečinkov `*.WPD`, jeden na diel; Sinumerik `.MPF` / `.SPF`).

## Koník (Reitstock, v kóde „Pinole“)

Premenná `RG701` hovorí, či sa koník používa:

| Zápis | Význam |
|---|---|
| `RG701=0` | `;PINOLE NICHT IM EINSATZ` – koník sa nepoužíva |
| `RG701=2` (príp. 1) | `;PINOLE IM EINSATZ SP4` |
| `RG701=-1` (príp. -1.5) | `;PINOLE IM EINSATZ SP3` |

Ďalšie parametre (v `L1000.SPF`): `RG771` voľný dráha koníka, `RG772` kontrolné okno polohy pinoly (1–12 mm),
`RG773` prítlačná sila (napr. 800), `RG775` vzdialenosť prepnutia na posuv pri dojazde koníka. Dojazd = `FIXEDSTOP(Z2,RG774,25,RG772,0,500,1,RG772)`
(pevný doraz). Operácie: „Reitstock zurueck“ (`L1102`, `L2102`), „Abstuetzen mit Reitstock“ (`L2101`).

### Podopretie hrotom z revolvera („Abstuetzen mit Rev.“)

Hrot je v revolveri ako nástroj `;WZNAME:Spitze SP3` / `Spitze SP4` (`T1` + `TC(1)`, `SETMS(4)`), dojazd na os (`X0`) a pritlačenie cez `FIXEDSTOP`.
Operácia „Abstuetzen mit Rev. an SP3 / SP4“ (aj „Rev.2“) je asi v 208 súboroch, hrot `Spitze` v 84. Podprogramy: `L2105.SPF` (SP4),
`L2109.SPF`, `L2112.SPF`, `L2123.SPF` (SP3); volá ich `2000.MPF`.

```
;OPERATION   :Abstuetzen mit Rev. an SP4
;WZNAME:Spitze SP4
N140 T1
N150 TC(1)
N160 SETMS(4)
N170 G90 G0 G95 S4=50 F0.4 M4=5 M208
N190 G0 X0
N210 RG701=2      ;PINOLE IM EINSATZ SP4
FIXEDSTOP(Z2,RG774,25,RG772,0,500,1,RG772)
```

Potvrdené v `D14951.WPD\TOOL_FILE_CHAN_2.MPF` (údaje nástrojov saní 2 / revolvera 2, GMX 300/400, z 01.06.06): miesto 1 = `Spitze_SP4` (`T1`),
miesto 4 = `Spitze_SP3`, miesto 10 = `Luenette`; typ 500, dĺžky L1/L2 (120/151, 100/-150.6, 254.495/-175). Nahráva sa príkazom `TO_LOAD(kanál, miesto, …)`.

### 3 cesty – koník

1. `...\WKS.DIR\D13439.WPD\L2105.SPF` (hrot z revolvera, SP4; aj `L2123.SPF` pre SP3)
2. `...\WKS.DIR\D100144.WPD\` (`2000.MPF`, `L2105.SPF`, `L2123.SPF` – Abstuetzen mit Rev., RG701)
3. `...\WKS.DIR\D09883.WPD\L1000.SPF` (parametre koníka, „Abstuetzen mit Reitstock“; podobne `D09884.WPD`)

Šablóna: `VORLAGE_.WPD\` (`1000.MPF`, `2000.MPF`, `L2101.SPF`) – hlavička „ABLAUFSTRUKTUR MIT REITSTOCK UND REVOLVER“, „REITSTOCK WAHLWEISE IM EINSATZ“.

## Lunéta (Lünette, v kóde „Luenette“)

Používa sa **veľmi zriedka** – nástroj/parametre sú len v jednom diele a v šablóne.

- `RG776=-50` – podporná poloha lunéty na obrobku; `RG777=110/2` – nastavovací rozmer v smere Z.
- `RL_INIT(1,,,1)` – „startup pre koník a lunétu polohovať“.
- Nástroj: `TO_LOAD(2,10,1,"Luenette",500,254.495,-175,0,0,1,0,0,...)` (kanál 2, nástroj č. 10).

### 3 cesty – lunéta

1. `...\WKS.DIR\D14951.WPD\TOOL_FILE_CHAN_2.MPF` (`TO_LOAD … "Luenette"`)
2. `...\WKS.DIR\D14951.WPD\TOOLIST_CH2_060601.MPF` (riadok `10 Luenette`)
3. `...\WKS.DIR\VORLAGE_.WPD\L1000.SPF` (parametre `RG776`, `RG777`; rovnaké aj v `V0RLAGE_.WPD\L1000.SPF`)
