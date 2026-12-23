# 2. Príprava eventu

[← Obsah](README.md)

## Nový event

Každá akcia (svadba, firemný večierok…) je v LUMIA samostatný **event**. Fotky každého eventu sú v samostatnom priečinku.

**Event z webu (LUMIA Cloud):** na stránke **Event** ho nájdeš v zozname **Events from LUMIA Cloud** → **Use this event**.
Booth si z webu stiahne aj layouty, AI efekty, pozadia, tému a texty. Hotovo, ďalej nič vytvárať netreba.

![Výber eventu](images/admin-events-zoznam.jpg)

**Event vytvorený na boothe:**

1. **Event → New event on this booth** → napíš názov, napr. `Svadba Anna & Peter`, vedľa vyber **dátum akcie** (predvolene dnes) → **Create**.
2. Nový event sa hneď stane **aktívnym** – booth fotí do neho. Aktívny event vidíš vpravo hore na každej stránke nastavení.
3. Ak je LUMIA prihlásená do SmugMugu, vznikne automaticky aj **galéria na SmugMugu** s názvom `MMDD_Názov`
   (napr. `1202_Svadba Anna & Peter`; pri evente uvidíš „☁ SmugMug“). Ak nevznikla, v pohľade **Technician** ťukni pri evente
   **SmugMug gallery**.

Pri novom evente sa fotoaparát vždy prepne na preset **Indoor** (pozri [Fotoaparát](03-fotoaparat.md)).

### Čo uvidia hostia

![Téma, jazyk a uvítací text](images/admin-events.jpg)

- **Theme** – vzhľad obrazoviek pre hostí (Minimal, Christmas, Corporate party, Party, Wedding…).
- **Language for guests** – všetky texty pre hostí po slovensky alebo anglicky.
- **Welcome title** – veľký nápis na úvodnej obrazovke (napr. `Anna & Peter`).
- **Line under the title** – menší text pod ním (nepovinné).

Pri evente z webu je tu modrá poznámka: zmeniť sa to dá aj na boothe, ale ďalšie **Send to booths** z webu to prepíše.

### Zoznam eventov

- **Use this event** – booth bude fotiť do tohto eventu.
- **Edit** – zmení názov a dátum eventu. Premenuje sa aj priečinok s fotkami a galéria na SmugMugu
  (jej adresa ostane rovnaká, QR kódy a odkazy v poslaných mailoch fungujú ďalej).
- **Delete** (len **Technician**) – zmaže event **aj všetky jeho fotky** v počítači. Nedá sa to vrátiť, najprv si ich zálohuj.

## Layouty – ako vyzerá hotová fotka

Nájdeš ich v **Technician → Layouts**.

**Layout** je šablóna hotovej fotky: koľko fotiek sa urobí, kde sú a aký je okolo nich rámik alebo text.

![Layouty](images/admin-layouts.jpg)

- Vľavo je zoznam layoutov. **Bodka** pri layoute ho zapína a vypína (zelená = zapnutý).
  Hosťom sa ponúknu len **zapnuté** layouty. Ak je zapnutý len jeden, hostia ho nevyberajú.
- **+ New** – nový layout. Hore zvolíš veľkosť (napr. `4×6"` = 10×15 cm) a orientáciu.
- **+ Photo** pridá miesto pre fotku, **+ Overlay** obrázok s priehľadnosťou (rámik, logo), **+ Text** a **+ Rect** text a obdĺžnik.
- Prvky posúvaš a zväčšuješ prstom. Zmeny sa ukladajú samé (**Auto-save on**).

> Tip: Rámik s menami a dátumom priprav ako PNG s priehľadným stredom v rovnakom pomere ako layout a vlož ho cez **+ Overlay**.
> Hotové fotky sa ukladajú s dlhšou stranou **3000 px** (4×6" = 3000×2000), preto rámik rob aspoň **3000 px** na dlhšej strane –
> menší sa zväčší a bude mäkší.

## Guests – čo zažijú hostia

### Čo môžu hostia robiť

Zapni alebo vypni **Print**, **QR code to download**, **Send by e-mail**, **AI effects**, **Change background**.
Čo nie je nastavené (napr. chýba tlačiareň), sa hosťom neukáže, aj keď je to zapnuté – pod názvom vidíš, čo chýba.
**Background automatically** vysvetľuje kapitola [AI a pozadia](07-ai-a-pozadia.md#jedno-pozadie-automaticky-na-každú-fotku).

### Fotenie a galéria

![Fotenie a galéria](images/admin-booth.jpg)

- **Countdown** – odpočet pred každou fotkou (3 až 10 s).
- **Photo approval (✔ / ✖)** – hosť si fotku pozrie a môže ju zopakovať: po každej fotke, na konci alebo vôbec.
- **Back to the start** – za koľko sekúnd sa booth vráti na úvod, keď sa hotovej fotky nikto nedotkne.
  Keď je pri nej QR kód, čaká o 30 s dlhšie. Posledných 15 s sa hosťovi odpočítava.
- **Language button** – tlačidlo na úvodnej obrazovke, ktorým si hosť prepne texty medzi slovenčinou a angličtinou.
  Po ňom sa booth vráti k jazyku eventu.
- **Gallery button** – tlačidlo galérie na úvodnej obrazovke.
- **Gallery goes back after** – kedy sa zatvorí galéria, ktorú hosť nechal otvorenú.
- **Delete photos → Open gallery** – galéria s mazaním. Hostia fotky mazať nemôžu.

### Nastavenie boothu (Technician)

V pohľade **Technician** je na stránke **Guests** dole časť **This booth**:

![Nastavenie boothu a PIN](images/admin-booth-hostia-pin.jpg)

- **Where is the camera** – kde je objektív voči obrazovke (**Above** = nad ňou). Pri tom okraji sa ukáže odpočet
  a šípka „Pozeraj sem“. **Nastav to na každom boothe**, inak sa hostia budú pozerať vedľa. **Off** = len číslo.
- **Buttons on a portrait screen** – pri obrazovke na výšku (zrkadlo) môžu byť tlačidlá nad fotkou.
- **Live view goes off after** – keď nikto nestlačí tlačidlo, booth sa vráti na úvod a fotoaparát si oddýchne.
- **PIN for the settings** – napíš 4–8 číslic → **Set PIN**. PIN si **zapíš**, bez neho sa do nastavení na boothe
  nedostaneš. Bez PINu môže nastavenia otvoriť každý, kto ťukne 3× do rohu.

Medzi ostatnými riadkami v tomto pohľade pribudne aj **Suggest copies by people** (LUMIA spočíta ľudí na fotke a ponúkne
toľko kópií) a vzhľad galérie: poradie, veľkosť fotiek a značky na nich.

## Today – kontrola pred hosťami

**Today** skontroluje všetko, čo hostia potrebujú:

- 🟢 zelená – v poriadku,
- 🟠 oranžová – funguje, ale niečo stojí za pozretie (napr. neznámy papier v tlačiarni),
- 🔴 červená – treba opraviť, inak sa nedá fotiť,
- ⚪ sivá – vypnuté alebo nenastavené.

Ťuknutím na riadok sa otvorí stránka, kde sa to opravuje. Po oprave ťukni **Check again**.

Než prídu hostia, vyskúšaj:

- **Test photo** – jedna fotka s bleskom, presne ako pre hostí. Neuloží sa.
- **Test print** – jeden hárok s farbami a rámikmi. Čierny rámik musí byť celý, červený a oranžový môže tlačiareň odrezať.

[← Inštalácia](01-instalacia.md) · [Ďalej: Fotoaparát →](03-fotoaparat.md)
