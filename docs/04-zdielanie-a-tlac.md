# 4. Zdieľanie a tlač

[← Obsah](README.md)

## Tlačiareň

![Tlačiareň](images/admin-printing.jpg)

1. **Printing → Printer** – vyber tlačiareň (napr. Mitsubishi CP70D) → **Save**.
2. **Paper** ukáže papier, ktorý má tlačiareň nastavený vo Windows (napr. `10x15` alebo `13x18`).
   Prvé načítanie môže trvať aj pol minúty.
3. Papier sa mení **vo Windows**: *Nastavenia → Tlačiarne a skenery → tlačiareň → Predvoľby tlače*.
   Potom v LUMIA ťukni **↺**.

LUMIA tlačí layout presne na celý papier. Layout na šírku sa na papier na výšku automaticky otočí.

Hosť pri tlači ťukne na počet kópií (1–5 sa vytlačí hneď, **6+** otvorí výber väčšieho počtu).
Ak je zapnuté **Suggest copies by people** (Booth), LUMIA označí počet podľa ľudí na fotke.

![Tlač pre hosťa](images/host-09-tlac.jpg)

## QR kód pre hostí

V **Sharing → QR code for guests** vyberieš, kam vedie QR kód. Zapnutý môže byť **len jeden** zdroj:

![QR kód](images/admin-sharing-qr.jpg)

| Zdroj | Kam vedie QR | Čo treba |
|---|---|---|
| **SmugMug** | priamo na súbor fotky v plnej kvalite | internet, prihlásený SmugMug, album eventu |
| **LUMIA Cloud** | stránka fotky v LUMIA Cloud | internet, spárovaný booth a prepojený event |
| **Booth Wi-Fi** | stránka priamo z boothu | hostia sa najprv pripoja na Wi-Fi boothu (funguje aj bez internetu) |

### SmugMug a pomalý internet

Kým sa fotka nahráva, hosť vidí **„Pečieme pre vás QR kód“** a QR sa ukáže sám, keď je fotka hore.
V **Slow internet** nastavíš, čo sa stane, keď to trvá dlhšie ako 30 sekúnd:

- **Keep waiting** – čakať ďalej,
- **Offer e-mail** – ponúknuť hosťovi e-mail,
- **Booth Wi-Fi QR** – ukázať QR na Wi-Fi boothu.

### Booth Wi-Fi

- Vyplň **Network name (SSID)** a **Password** Wi-Fi siete boothu (alebo ťukni **↻ Read from Windows**,
  ak používaš mobilný hotspot Windows) → **Save**.
- **▶ Start hotspot** zapne hotspot Windows.
- **🛡 Allow firewall access** – jednorazovo povolí telefónom pripojiť sa k boothu. Windows sa opýta na povolenie
  správcu – potvrď ho.

## SmugMug

![SmugMug](images/admin-smugmug.jpg)

### Prihlásenie (raz na boothe)

1. Na [smugmug.com](https://www.smugmug.com) → *Account → API keys* si vytvor API kľúč (alebo použi existujúci).
2. V LUMIA **SmugMug** vyplň **API key** a **API secret**.
3. **Sign in with SmugMug** → otvorí sa prehliadač → schváľ prístup → vráť sa do LUMIA.
   Zobrazí sa **Signed in as …**. Tlačidlo **Test** overí spojenie.

### Nahrávanie

- **Upload every session** – každá hotová fotka ide do albumu eventu (aj AI verzie a nové pozadia).
- **What to upload** – **Layouts** (hotové fotky), **Single shots** (jednotlivé zábery) alebo **Both**.
- **New albums are** – **Unlisted** (odporúčané: fotky vidí len ten, kto má odkaz). Pri **Private** sa QR kód hosťom neotvorí.
- **Folder for event albums** – priečinok na SmugMugu, kam sa albumy ukladajú (prázdne = hlavná úroveň).

Bez internetu sa fotky nestratia – čakajú vo fronte a nahrajú sa samé, keď je internet späť
(aj po reštarte počítača). Priebeh nahrávania je v kapitole [Počas a po evente](05-pocas-a-po-evente.md).

## E-mail

### Pripojenie e-mailu (SMTP)

![Nastavenie e-mailu](images/admin-sharing-smtp.jpg)

Príklad pre **Gmail**:

| Pole | Hodnota |
|---|---|
| SMTP host | `smtp.gmail.com` |
| Port | `587` (políčko **Use SSL/TLS** nechaj prázdne) |
| Username | celá Gmail adresa |
| Password / app password | **heslo aplikácie** (nie bežné heslo k Gmailu) |
| From address | napr. `LUMIA Photobooth <tvoja@gmail.com>` |

Heslo aplikácie: Google účet → *Zabezpečenie* → zapni *Dvojstupňové overenie* → *Heslá aplikácií* → vytvor nové a skopíruj ho sem.

Ťukni **Save** (dole na stránke) a potom **Send test email** – príde ti skúšobný mail.

### Text mailu pre hostí

![Text mailu](images/admin-sharing-text-mailu.jpg)

- **Subject** a **Text** – čo hosť dostane. Jeden text platí pre všetky eventy.
- Ťuknutím na **{event}**, **{count}**, **{date}**, **{link}** vložíš na miesto kurzora:
  - `{event}` – názov eventu,
  - `{count}` – počet fotiek v maili,
  - `{date}` – dátum fotky,
  - `{link}` – odkaz podľa zdroja QR (SmugMug = album eventu, LUMIA Cloud = stránka fotky, Booth Wi-Fi = bez odkazu).
- Riadok s `{link}` sa vynechá, keď odkaz nie je. Fotky sú v maili vždy v prílohe.
- Pod textom je **náhľad** mailu. Nezabudni **Save**.
- Veľa fotiek sa rozdelí do viacerých mailov, predmet dostane „(1/3)“, „(2/3)“…

Hosť napíše adresu na klávesnici na obrazovke:

![E-mail pre hosťa](images/host-08-email.jpg)

## AI efekty

AI efekty premenia fotku na iný štýl (komiks, olejomaľba, vlastná scéna…). **Každé použitie stojí peniaze**
(platí sa poskytovateľovi AI) a trvá od pár sekúnd až do ~2 minút.

1. **AI provider** – vyber **OpenAI GPT Image** alebo **Google Gemini**, vlož **API key** → **Save**.
   Vyššia kvalita a väčšia veľkosť = drahšie a pomalšie.

   ![AI poskytovateľ](images/admin-ai-provider.jpg)

2. **AI effects → Add effect** – názov (ten uvidí hosť) a popis, čo má AI s fotkou urobiť.
   Môžeš pridať aj referenčné obrázky (napr. logo).
3. Hosťom sa ponúknu len **aktívne** efekty.

![AI efekty](images/admin-ai-effects.jpg)

## Pozadia (výmena pozadia)

LUMIA vie vystrihnúť ľudí z fotky a dať ich na iné pozadie – bez internetu.

1. **Backgrounds → + Add Images** – pridaj obrázky pozadí (najlepšie na šírku, aspoň 1920 px).
2. Hosťom sa ponúknu **aktívne** pozadia.
3. **Background removal engine** – nástroj na vystrihovanie. Ak nie je nainštalovaný, ťukni
   **Download & install** (stiahne sa raz, potom funguje bez internetu).
4. **Test background removal** – skús to na jednej fotke ešte pred eventom.

![Pozadia](images/admin-backgrounds.jpg)

## LUMIA Cloud (ak ho používate)

**LUMIA Cloud → Pair this booth** – v LUMIA Cloud otvor *Booths → Pair a booth* a kód napíš sem → **Pair**.
Potom v zozname eventov zo servera ťukni pri správnom evente **Use on this booth**.

[← Fotoaparát](03-fotoaparat.md) · [Ďalej: Počas a po evente →](05-pocas-a-po-evente.md)
