# 1. Inštalácia a aktualizácie

[← Obsah](README.md)

## Prvá inštalácia

1. Otvor stránku [Releases](https://github.com/NikowskyWow/LUMIA-releases/releases) a stiahni najnovší súbor
   `LUMIA-Setup-x.y.z.exe`.
2. Spusti ho. LUMIA sa nainštaluje do `C:\LUMIA`, netreba heslo správcu.
   Ak Windows zobrazí modré upozornenie, ťukni **Ďalšie informácie → Spustiť aj tak**.
3. Po inštalácii sa LUMIA spustí na celú obrazovku.

Pre fotoaparát Canon nič ďalšie inštalovať netreba – stačí ho pripojiť USB káblom a zapnúť
(viac v kapitole [Fotoaparát](03-fotoaparat.md)).

## Aktualizácie

LUMIA sama **nič nesťahuje ani neinštaluje**. Keď vyjde nová verzia, ponúkne ju a ty rozhodneš, kedy ju nainštaluješ.

- **Technician → Updates → Check for updates** – skontroluje, či je nová verzia.
- Aktualizácia sa stiahne (zvyčajne pár MB) a nainštaluje sa asi za 10 sekúnd.
- **Update channel**:
  - **Stable** – len overené verzie. Odporúčané pre boothy na akciách.
  - **Beta** – každá nová verzia hneď, ako vyjde.
- **Other versions** – návrat na staršiu verziu, ak by nová robila problém.
- **Settings backups** – zálohy nastavení, ktoré LUMIA robí pred každou aktualizáciou.

> ⚠️ **Neaktualizuj počas eventu.** Aktualizuj deň pred akciou, aby si mal čas všetko vyskúšať.

![Aktualizácie](images/admin-updates.jpg)

## Výkonný režim

**Technician → System → Performance mode** (od verzie 1.8, predvolene zapnuté).

Kým LUMIA beží, prepne Windows na **Najvyšší výkon**, aby procesor nespomaľoval kvôli šetreniu energie.
Pri pomalom procesore sa fotky a AI dlhšie pripravujú a LUMIA občas na chvíľu zamrzne.
Keď LUMIA zatvoríš, Windows sa vráti na to, čo mal nastavené predtým.

- Pod prepínačom vidíš, aký režim má Windows práve teraz („Windows power mode now: Best performance“).
- Niektoré stolné počítače režimy napájania nemajú. Vtedy LUMIA nič nemení a prepínač sa nedá zapnúť.
- Notebook nech je počas eventu **na nabíjačke** – na batérii šetrí energiu aj tak.
- Program výrobcu notebooku (Lenovo Vantage, Dell Power Manager, HP Command Center, MyASUS…) vie výkon
  obmedziť po svojom. Ak ho počítač má, prepni ho na **Výkon / Performance**.

![Výkonný režim](images/admin-system-vykon.jpg)

## Presun nastavení na iný booth

Keď pripravuješ ďalší booth, nemusíš všetko nastavovať znova.

**Na boothe, ktorý je už nastavený:**

1. **Technician → System → Export settings → Export…**
2. Zvoľ si heslo (aspoň 6 znakov) a napíš ho 2×. **Heslo si zapamätaj – LUMIA si ho nepamätá.**
3. Ulož súbor `.lumia` napríklad na USB kľúč.

![Export nastavení](images/admin-system-export.jpg)

**Na novom boothe:**

1. **Technician → System → Import settings → Import…** a vyber súbor `.lumia`.
2. Napíš heslo.
3. Zaškrtni, čo chceš prevziať (AI, fotoaparát, booth, tlač, zdieľanie a e-mail, SmugMug, posielanie záznamov pre podporu) → **Import**.
   Čo nezaškrtneš, ostane tak, ako bolo.

Čo sa **neprenáša**: eventy, fotky, e-maily hostí, názov boothu (Diagnostics) a prepojenie s LUMIA Cloud.
Tlačiareň sa prevezme len vtedy, ak má nový počítač tlačiareň s rovnakým názvom.

> Súbor `.lumia` obsahuje heslá a kľúče (zašifrované). Nedávaj ho nikomu cudziemu a heslo k nemu neposielaj v tej istej správe.

[Ďalej: Príprava eventu →](02-priprava-eventu.md)
