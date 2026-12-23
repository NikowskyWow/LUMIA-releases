# 2. Príprava eventu

[← Obsah](README.md)

## Nový event

Každá akcia (svadba, firemný večierok…) je v LUMIA samostatný **event**. Fotky každého eventu sú v samostatnom priečinku.

1. **Events → New event** → napíš názov, napr. `Svadba Anna & Peter`, vedľa vyber **dátum akcie** (predvolene dnes) → **Create**.
2. Nový event sa hneď stane **aktívnym** – booth fotí do neho. Aktívny event vidíš vpravo hore na každej stránke nastavení.
3. Ak je LUMIA prihlásená do SmugMugu, vznikne automaticky aj **galéria na SmugMugu** s názvom `MMDD_Názov`
   (napr. `1202_Svadba Anna & Peter`; pri evente uvidíš „☁ SmugMug“). Ak nevznikla, ťukni pri evente **☁ Link**.

Pri novom evente sa fotoaparát vždy prepne na preset **Indoor** (pozri [Fotoaparát](03-fotoaparat.md)).

### Čo uvidia hostia

![Téma, jazyk a uvítací text](images/admin-events.jpg)

- **Theme** – vzhľad obrazoviek pre hostí (Minimal, Vianočná, Firemná párty, Párty, Svadba…).
- **Language for guests** – všetky texty pre hostí po slovensky alebo anglicky.
- **Welcome title** – veľký nápis na úvodnej obrazovke (napr. `Anna & Peter`).
- **Line under the title** – menší text pod ním (nepovinné).

Zmeny sa ukladajú hneď.

### Zoznam eventov

![Zoznam eventov](images/admin-events-zoznam.jpg)

- **Set Active** – booth bude fotiť do tohto eventu.
- **Edit** – zmení názov a dátum eventu. Premenuje sa aj priečinok s fotkami a galéria na SmugMugu
  (jej adresa ostane rovnaká, QR kódy a odkazy v poslaných mailoch fungujú ďalej).
- **Delete** – zmaže event zo zoznamu. Pred zmazaním si skontroluj, že máš fotky zálohované.

## Layouty – ako vyzerá hotová fotka

**Layout** je šablóna hotovej fotky: koľko fotiek sa urobí, kde sú a aký je okolo nich rámik alebo text.

![Layouty](images/admin-layouts.jpg)

- Vľavo je zoznam layoutov. **Bodka** pri layoute ho zapína a vypína.
  Hosťom sa ponúknu len **zapnuté (ACTIVE)** layouty. Ak je zapnutý len jeden, hostia ho nevyberajú.
- **+ New** – nový layout. Hore zvolíš veľkosť (napr. `4×6"` = 10×15 cm) a orientáciu.
- **+ Photo** pridá miesto pre fotku, **+ Overlay** obrázok s priehľadnosťou (rámik, logo), **+ Text** a **+ Rect** text a obdĺžnik.
- Prvky posúvaš a zväčšuješ prstom. Zmeny sa ukladajú samé (**Auto-save on**).

> Tip: Rámik s menami a dátumom priprav ako PNG s priehľadným stredom v rovnakom pomere ako layout a vlož ho cez **+ Overlay**.
> Hotové fotky sa ukladajú s dlhšou stranou **3000 px** (4×6" = 3000×2000), preto rámik rob aspoň **3000 px** na dlhšej strane –
> menší sa zväčší a bude mäkší.

## Booth – správanie pre hostí

![Nastavenia boothu](images/admin-booth.jpg)

- **Countdown** – odpočet pred každou fotkou (3 až 10 s).
- **Back to the start** – za koľko sekúnd sa booth vráti na úvod, keď sa obrazovky s výsledkom nikto nedotkne.
  Keď je na nej QR kód, čaká o 30 s dlhšie. Posledných 15 s sa hosťovi odpočítava.
- **Where is the camera** – kde je objektív voči obrazovke (**Above** = nad ňou). Pri tom okraji sa ukáže odpočet
  a šípka „Pozeraj sem“. **Nastav to na každom boothe**, inak sa hostia budú pozerať vedľa. **Off** = len číslo.
- **Language button** – tlačidlo na úvodnej obrazovke, ktorým si hosť prepne texty medzi slovenčinou a angličtinou.
  Po ňom sa booth vráti k jazyku eventu.
- **Photo approval (✔ / ✖)** – hosť si fotku pozrie a môže ju zopakovať: po každej fotke, na konci alebo vôbec.
- **Live view goes off after** – keď nikto nestlačí tlačidlo, booth sa vráti na úvod a fotoaparát si oddýchne.
- **Suggest copies by people** – LUMIA spočíta ľudí na fotke a v tlači ponúkne toľko kópií.
- **Buttons on a portrait screen** – pri obrazovke na výšku (zrkadlo) môžu byť tlačidlá nad fotkou.

Tlačidlo galérie a čas, po ktorom sa galéria zatvorí, sú v **Admin → Gallery**.

### Čo môžu hostia robiť

![Čo môžu hostia a PIN](images/admin-booth-hostia-pin.jpg)

Zapni alebo vypni **Print**, **QR code to download**, **Send by e-mail**, **AI effects**, **Change background**.
Čo nie je nastavené (napr. chýba tlačiareň), sa hosťom neukáže, aj keď je to zapnuté – Overview ti povie prečo.

### PIN do nastavení

- **PIN for the settings** → napíš 4–8 číslic → **Set PIN**.
- PIN si **zapíš**. Bez neho sa do nastavení na boothe nedostaneš.
- Fotky môže mazať len obsluha: **Open gallery (with delete)**. Hostia fotky mazať nemôžu.

## Overview – kontrola pred hosťami

**Overview** skontroluje všetko, čo hostia potrebujú:

- 🟢 zelená – v poriadku,
- 🟠 oranžová – funguje, ale niečo stojí za pozretie (napr. neznámy papier v tlačiarni),
- 🔴 červená – treba opraviť, inak sa nedá fotiť.

Ťuknutím na riadok sa otvorí stránka, kde sa to opravuje. Po oprave ťukni **Check again**.

[← Inštalácia](01-instalacia.md) · [Ďalej: Fotoaparát →](03-fotoaparat.md)
