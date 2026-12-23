# 4. Zdieľanie a tlač

[← Obsah](README.md)

## Tlačiareň

![Tlačiareň](images/admin-printing.jpg)

1. **Printing → Printer** – vyber tlačiareň (napr. Mitsubishi CP70D). Uloží sa hneď.
2. **Paper** ukáže papier, ktorý má tlačiareň nastavený vo Windows (napr. `10x15` alebo `13x18`).
   Prvé načítanie môže trvať aj pol minúty.
3. Papier sa mení **vo Windows**: *Nastavenia → Tlačiarne a skenery → tlačiareň → Predvoľby tlače*.
   Potom v LUMIA ťukni **Read again**.
4. **Test print** – vytlačí jeden skúšobný hárok. Čierny rámik musí byť celý.

LUMIA tlačí layout presne na celý papier. Layout na šírku sa na papier na výšku automaticky otočí.

Hosť pri tlači ťukne na počet kópií (1–5 sa vytlačí hneď, **6+** otvorí výber väčšieho počtu).
Ak je zapnuté **Suggest copies by people** (Technician → Guests), LUMIA označí počet podľa ľudí na fotke.

![Tlač pre hosťa](images/host-09-tlac.jpg)

## QR kód pre hostí

V **Technician → Sharing → QR code for guests** vyberieš, kam vedie QR kód:

![QR kód](images/admin-sharing-qr.jpg)

| Zdroj | Kam vedie QR | Čo treba |
|---|---|---|
| **LUMIA Cloud** (odporúčané) | jedna stránka so všetkými verziami fotky – štandardná, AI aj s pozadím | internet, spárovaný booth a prepojený event |
| **Booth Wi-Fi (backup)** | rovnaká stránka priamo z boothu | hostia sa najprv pripoja na Wi-Fi boothu (funguje aj bez internetu) |

Pri LUMIA Cloud môže hosť QR naskenovať hneď. Fotka alebo AI fotka, ktorá ešte nie je hotová, sa na stránke ukáže sama.

SmugMug už zdrojom QR kódu nie je. Ostáva ako záloha eventu a galéria pre klienta.

### Booth Wi-Fi

Nastavenia Wi-Fi sú na stránke Sharing úplne dole a ukážu sa, len keď je vybraný zdroj **Booth Wi-Fi (backup)**.

- Vyplň **Network name (SSID)** a **Password** Wi-Fi siete boothu (alebo ťukni **↻ Read from Windows**,
  ak používaš mobilný hotspot Windows).
- **▶ Start hotspot** zapne hotspot Windows.
- **🛡 Allow firewall access** – jednorazovo povolí telefónom pripojiť sa k boothu. Windows sa opýta na povolenie
  správcu – potvrď ho.

## SmugMug

![SmugMug](images/admin-smugmug.jpg)

### Prihlásenie (raz na boothe)

1. Na [smugmug.com](https://www.smugmug.com) → *Account → API keys* si vytvor API kľúč (alebo použi existujúci).
2. V LUMIA **Technician → SmugMug** vyplň **API key** a **API secret**.
3. **Sign in with SmugMug** → otvorí sa prehliadač → schváľ prístup → vráť sa do LUMIA.
   Zobrazí sa **Signed in as …**. Tlačidlo **Test** overí spojenie.

### Nahrávanie

- **Upload every session** – každá hotová fotka ide do albumu eventu (aj AI verzie a nové pozadia).
- **What to upload** – **Layouts** (hotové fotky), **Single shots** (jednotlivé zábery) alebo **Both**.
- **New albums are** – **Unlisted** (odporúčané: fotky vidí len ten, kto má odkaz).
- **Folder for event albums** – priečinok na SmugMugu, kam sa albumy ukladajú (prázdne = hlavná úroveň).

Bez internetu sa fotky nestratia – čakajú vo fronte a nahrajú sa samé, keď je internet späť
(aj po reštarte počítača). Priebeh nahrávania je v kapitole [Počas a po evente](05-pocas-a-po-evente.md).

## E-mail

Všetko je v **Technician → Sharing**.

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

Potom ťukni **Send test e-mail** – príde ti skúšobný mail.

### Text mailu pre hostí

![Text mailu](images/admin-sharing-text-mailu.jpg)

- **Subject** a **Text** – čo hosť dostane. Jeden text platí pre všetky eventy.
- Ťuknutím na **{event}**, **{count}**, **{date}**, **{link}** vložíš na miesto kurzora:
  - `{event}` – názov eventu,
  - `{count}` – počet fotiek v maili,
  - `{date}` – dátum fotky,
  - `{link}` – odkaz podľa zdroja QR (LUMIA Cloud = stránka so všetkými verziami fotky, Booth Wi-Fi = bez odkazu).
- Riadok s `{link}` sa vynechá, keď odkaz nie je. Fotky sú v maili vždy v prílohe.
- Pod textom je **náhľad** mailu.
- Veľa fotiek sa rozdelí do viacerých mailov, predmet dostane „(1/3)“, „(2/3)“…

Hosť napíše adresu na klávesnici na obrazovke:

![E-mail pre hosťa](images/host-08-email.jpg)

## AI efekty a pozadia

Majú vlastnú kapitolu: **[AI a pozadia](07-ai-a-pozadia.md)** – príprava na webe, kontrola na boothe, čo vidí hosť
a čo robiť, keď to nejde.

## LUMIA Cloud (ak ho používate)

**Technician → LUMIA Cloud → Pair this booth** – na webe otvor *Booths → Pair a booth* a kód napíš sem → **Pair**.
Potom na stránke **Event** ťukni pri správnom evente **Use this event**.

[← Fotoaparát](03-fotoaparat.md) · [Ďalej: Počas a po evente →](05-pocas-a-po-evente.md)
