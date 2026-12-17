# Návrhy zmien v aplikáciách

Launcher kód aplikácií nemení. Čo treba doplniť, sa urobí v repozitári danej aplikácie.

## Stavový súbor pre launcher (adaptér `subor_json`) – nové aplikácie

Ak má aplikácia ukazovať stav na dlaždici (napr. Nástrojový list), po behu zapíše
`L:\_Nastroje\_stav\<app_id>\<POCITAC>.json` (atomicky: zápis do `.tmp` + `os.replace`):

```json
{ "stav": "ok", "riadky": ["Posledná záloha: dnes 11:32", "Stroje: 5 / 6"],
  "cipy": [{"text": "MB65 A", "stav": "ok"}],
  "cas": "2026-11-24T11:32:00", "pocitac": "PC-PROG1" }
```

- `stav`: `ok` | `upozornenie` | `chyba` | `nova_verzia` | `necinny`.
- Súbor starší ako `max_vek_min` (default 1440) launcher ignoruje (stav `nezname`).
- Viac počítačov = viac súborov; launcher ukáže najhorší stav a detaily z najnovšieho.

TNC Sync a Lupa už stavový súbor zapisujú (`_tnc_sync_stav.json`, `lupa_scan.json`) – tam netreba nič meniť.

## Pozastavenie Triediča NC – príznakový súbor

Tlačidlo Pozastaviť na dlaždici a položka „Pozastaviť triedič“ v tray zapíšu LOKÁLNY príznak
`%LOCALAPPDATA%\NC_Nastroje\ovladanie\triedic_nc.pozastaveny` (obsah nie je dôležitý) a pri Pokračovať ho zmažú.
Na L: ani R: sa nezapisuje nič. Launcher kód Triediča nemení, preto **zatiaľ nemá žiadny účinok**, kým Triedič
príznak nezačne čítať.

Návrh pre Triedič NC: pred spracovaním každého programu (alebo raz za pár sekúnd) skontrolovať, či príznak existuje.
Ak áno, nič netriediť a počkať (programy ostávajú v `NC\`); po zmiznutí príznaku pokračovať. V tray ikone Triediča
stačí ukázať „Pozastavené“. Launcher zobrazuje stav „Pozastavený (požiadavka)“ a nič viac nepredpokladá.

## Parametre pre „Odoslať do“ a zástupcov – všetky aplikácie s `prijima`

Zástupcovia (Odoslať do, plocha) spúšťajú `nc_nastroje.exe --aplikacia <id> <cesta1> <cesta2> …`; launcher aplikáciu
spustí so zoznamom ciest ako s argumentmi (alebo `@subor.txt`, viď nižšie). Aplikácie netreba meniť, kým už čítajú
cesty z `sys.argv`.

## Zoznam ciest v súbore `@subor.txt` – všetky aplikácie s `prijima`

Keď launcher dostane veľa súborov (príkazový riadok by presiahol ~30 000 znakov), zapíše cesty do
dočasného súboru (`%LOCALAPPDATA%\NC_Nastroje\tmp\cesty_<id>.txt`, UTF-8, jedna cesta na riadok)
a aplikácii odovzdá jediný argument `@<cesta k súboru>`.

Aplikácia, ktorá prijíma súbory (`sys.argv`), má argument začínajúci `@` rozbaliť:

```python
def rozbal_argumenty(argv):
    cesty = []
    for a in argv:
        if a.startswith("@"):
            cesty += [r for r in open(a[1:], encoding="utf-8").read().splitlines() if r]
        else:
            cesty.append(a)
    return cesty
```

Pri bežnom počte súborov sa cesty odovzdávajú priamo ako argumenty (bez `@`).

## Lupa: hľadaný text z príkazového riadku (`--hladat`)

**HOTOVÉ (Lupa 1.5.1, 24.11.2026):** Lupa prijíma `--hladat <text>` a v `apps.json` je `"argumenty_hladat": "--hladat {text}"`.

Tlačidlo „Hľadať v Lupe“ a pole zákazky dnes Lupu len otvoria (text sa skopíruje do schránky). Aby sa hľadanie vykonalo
samo, Lupa (`NC Lupa/app.py`) má pri štarte prečítať argument:

```
Lupa.exe --hladat "21930-1A"
```

Spúšťač `Lupa.exe` (`launcher.py`) už odovzdáva `sys.argv[1:]` ďalej, takže stačí `app.py`: ak je v `sys.argv` hodnota
za `--hladat`, po načítaní okna ju vložiť do vyhľadávacieho poľa a hľadanie spustiť. Ak Lupa už beží, stačí, aby sa
nová inštancia správne zachovala podľa toho, ako to Lupa rieši dnes.

Keď to Lupa vie, v `L:\_Nastroje\apps.json` sa pri `lupa` doplní len:
`"argumenty_hladat": "--hladat {text}"` – launcher potom text odovzdá priamo (schránka sa už nepoužije).
Rovnako sa dá neskôr dopísať `--cesta <priečinok>` a `prijima: ["priecinok"]` pre ťahanie priečinka na dlaždicu.

## TNC Sync: prevzatie priečinka zákazky (`Heidenhain-Auto-Backup`)

Dlaždica TNC Sync má zatiaľ `prijima: []` (nič sa na ňu nepustí), lebo `tnc_sync.py` neprijíma argumenty s cestami (argparse
by skončil chybou). Keď sa to doplní – nepovinný `cesty` (nargs="*") a otvorenie Prehľadu lokálnych programov danej zákazky –
stačí v `apps.json` vrátiť `"prijima": ["priecinok"]` a `"argumenty": "{cesty}"`.

## Postprocesor Edgecamu: skutočný polotovar v hlavičke programu (návrh, 2026-12-17)

**Problém.** Generátor CNC výkresov (Edgecam) dával do bunky Polotovar X Y Z (H5:J5) rozmery z `BLK FORM 0.1 / 0.2`.
V programoch z Edgecamu je to len predvolená hodnota (typicky 200×200×50), nie skutočný polotovar, a kolegovia ho vo
výkrese nechcú. Od verzie 1.63 generátor polotovar z programu **nevypĺňa** (bunky ostanú prázdne, dajú sa dopísať v náhľade).

**Prečo sa nedá vypočítať z dráhy.** Z pohybov nástroja vyjde len obrobený rozsah, nie rozmer upnutého materiálu (z tyče 100 mm
sa obrobí napr. 60 mm). Takýto údaj by bol nesprávny iným spôsobom, preto sa nepoužíva.

**Návrh (zmena v postprocesore Edgecamu, nie v našom kóde).** Edgecam skutočný polotovar pozná. Postprocesor by ho zapísal
do hlavičky programu ako ďalšiu poznámku, v rovnakom tvare ako ostatné údaje (`;  (KLÚČ: hodnota)`):

```
 5 ;  (PROGRAN ZHOTOVENY: 11/09/26 08:28:23)
 6 ;  (CAS OBRABANIA: 51.090     min.)
 7 ;  (POLOTOVAR: 120 x 80 x 45)
 8 ;  (STROJ: DMC 80-160 - H530)
```

- Rozmery X Y Z v mm, oddelené „x“, desatinná bodka (`137.5`), bez jednotky. Ak sa polotovar nedá určiť, riadok sa nezapíše.
- Poradie riadku v hlavičke nie je dôležité (parser hľadá podľa kľúča), názov kľúča `POLOTOVAR` bez diakritiky ako ostatné.
- `BLK FORM` ostáva v programe, ako je (stroj ho potrebuje pre grafiku); mení sa len nový komentár.

**Čo treba potom urobiť u nás (malá zmena).** Do `cnc_h_parser.py` (`_HEADER_KEYS`) pridať kľúč `POLOTOVAR` a výsledok zapísať do
`stock_x/y/z`; v `cnc_vykres_generator.py` ich ukázať len vtedy, keď sú z tohto riadku (nie z `BLK FORM`). Pridať test.
Kým postprocesor riadok nezapisuje, nič sa nemení – bunky ostávajú prázdne.
