# 5. Počas a po evente

[← Obsah](README.md)

## Čo zažije hosť

| | |
|---|---|
| ![Úvod](images/host-01-start.jpg) | **1. Úvod** – hosť ťukne na obrazovku. Vpravo dole je galéria, vľavo dole môže byť tlačidlo jazyka. |
| ![Výber layoutu](images/host-02-layout.jpg) | **2. Výber layoutu** – len ak je zapnutých viac layoutov. Kreslení ľudia ukazujú, kde budú fotky. |
| ![Záber](images/host-03-zaber.jpg) | **3. Živý obraz** – hostia sa postavia do záberu a ťuknú na veľké tlačidlo. |
| ![Odpočet](images/host-04-odpocet.jpg) | **4. Odpočet** a fotka. Šípka ukazuje, kam sa pozerať (nastavenie *Where is the camera*). Pri layoute s viacerými fotkami sa opakuje. |
| ![Schválenie](images/host-05-schvalenie.jpg) | **5. Páči sa ti fotka?** – **Áno** alebo **Znova** (podľa nastavenia *Photo approval*). |
| ![Výsledok](images/host-06-vysledok.jpg) | **6. Hotová fotka** – QR kód je na obrazovke hneď, pod ním **Tlačiť**, e-mail a „Skús viac“ (AI štýly, pozadie). **Hotovo** vráti booth na úvod. |

Na hotovej fotke:

- **QR kód** – hosť ho naskenuje a stiahne si fotku do mobilu. Ťuknutím sa kód zväčší.
- **Tlačiť** – hosť ťukne na počet kópií, tlačí sa hneď.
- **E-mail** – hosť napíše adresu, fotky prídu mailom.
- **AI štýly** – hosť vyberie jeden alebo viac štýlov, z každého vznikne AI fotka ako nová verzia (asi 40 sekúnd).
  Nemusí čakať: tlač si môže objednať vopred a cez QR sa k nej dostane aj neskôr.
- **Pozadie** – hosť vyberie pozadia, ľudia sa vystrihnú a dajú na nové pozadie. Ak je zapnuté **Background automatically**,
  pozadie sa pridá samo a hosť dostane len fotku s ním.

Viac v kapitole [AI a pozadia](07-ai-a-pozadia.md#čo-vidí-hosť).

| | |
|---|---|
| ![Zväčšený QR kód](images/host-07-qr.jpg) | ![AI štýly](images/host-10-ai.jpg) |
| ![Pozadie](images/host-11-pozadie.jpg) | ![Tlač](images/host-09-tlac.jpg) |

Keď sa obrazovky nikto nedotkne, booth sa sám vráti na úvod (nastavenie *Back to the start*). Posledných 15 sekúnd sa
odpočítava a hosť môže ťuknúť na **Ešte chvíľu**.

![Návrat na začiatok](images/host-19-navrat.jpg)

Keď sa niečo nepodarí (tlač, e-mail, AI), hosť vidí len jednoduchú vetu, napríklad „Tlač sa nepodarila. Zavolaj obsluhu.“
Presný dôvod nájdeš v **Technician → Diagnostics**.

## Galéria

Tlačidlo galérie je na úvodnej obrazovke vpravo dole. Hostia v nej vidia všetky fotky eventu.

![Galéria](images/host-12-galeria.jpg)

- Ťuknutím na fotku sa otvorí rovnaká obrazovka ako po fotení (tlač, e-mail, QR…) so šípkami na ďalšie fotky.
- **Vybrať** → označ fotky (alebo **Označiť všetko**) → **QR kód**, **Tlač** alebo **E-mail** pre všetky naraz.
- **✨ s číslom** pri fotke – práve sa pre ňu robí toľko AI fotiek.

![Výber fotiek v galérii](images/host-13-galeria-vyber.jpg)

**Mazanie fotiek** môže len obsluha: **Guests → Delete photos → Open gallery**.

## Kontrola počas eventu

Na **Today** je karta aktívneho eventu, ktorá sa mení živo:

![Today – maily a SmugMug](images/admin-overview.jpg)

- **E-mails** – koľko mailov je odoslaných, koľko čaká (napr. bez internetu) a koľko zlyhalo.
- **SmugMug** – koľko fotiek eventu je už na SmugMugu z celkového počtu.

Ťuknutím na **E-mails** sa pod kartou otvorí zoznam mailov, ťuknutím na **SmugMug** podrobný prehľad nahrávania.

### Maily hostí

**Today** → ťukni na kartu **E-mails**:

![Maily hostí](images/admin-sharing-maily.jpg)

- Hore vyber event a filter **All / Sent / Waiting / Failed**.
- Pri každom maile vidíš adresu, stav, čas a náhľady fotiek.
- **Send again** – pošle mail znova (napr. hosť hovorí, že mu neprišiel – skontroluj aj spam).
- **Fix address** – hosť sa pomýlil v adrese → oprav ju → **Save and send**.
- **Delete** – odstráni mail zo zoznamu.

Maily, ktoré **čakajú**, sa pošlú samé, keď je internet späť – nemusíš nič robiť.
Adresy hostí sa samé zmažú **7 dní** po poslednej fotke eventu.

### SmugMug

**Technician → SmugMug → Active event** (alebo ťukni na kartu SmugMug na Today):

![Priebeh nahrávania](images/admin-smugmug-priebeh.jpg)

- Veľký pás: koľko fotiek eventu je na SmugMugu (napr. `142 / 150`).
- Menší pás: fotka, ktorá sa práve nahráva, v percentách.
- **Upload queue** – čo sa nahráva, čo čaká a čo zlyhalo. Pri zlyhanej fotke ťukni **Retry**.

## Po evente

1. Na **Today** skontroluj, že **nič nečaká** – maily aj SmugMug. Ak áno, nechaj booth zapnutý s internetom, kým sa to dokončí.
2. Fotky sú v počítači v priečinku **Obrázky → LUMIA → `RRRR-MM-DD Názov eventu`**
   (cesta je aj v **Technician → System → Photos (backup) → Open folder**):
   - `1 Final` – hotové fotky (layouty), `0001.jpg`, `0002.jpg`… AI verzie ako `0001 AI.jpg`,
   - `2 Raw` – jednotlivé zábery z fotoaparátu,
   - `3 AI` – AI obrázky,
   - `4 Background` – fotky s vymeneným pozadím,
   - `Statistics.html` – prehľad eventu (počet sedení, tlačí, mailov…).

   Eventy vytvorené pred verziou 1.19 majú názvy po slovensky: `1 Finálne`, `4 Pozadie` a `Štatistiky.html`.
3. Priečinok skopíruj na zálohu (externý disk) – LUMIA nič neprepisuje ani nemaže.

[← Zdieľanie a tlač](04-zdielanie-a-tlac.md) · [Ďalej: Keď niečo nejde →](06-problemy.md)
