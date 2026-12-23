# 3. Fotoaparát

[← Obsah](README.md)

LUMIA vie fotiť **fotoaparátom Canon** (napr. EOS M50, EOS 2000D) alebo **webkamerou**.
Všetko nájdeš v **Camera**. Po otvorení stránky sa hneď zapne veľký živý náhľad – nastavenia vidíš rovno na obraze.

![Fotoaparát](images/admin-camera.jpg)

## Pripojenie Canonu

1. Fotoaparát napájaj zo siete (adaptér namiesto batérie), ak to ide – na evente vydrží celý večer.
2. Pripoj ho USB káblom k počítaču a zapni ho.
3. Volič režimov daj na **M** (manuál).
4. V **Technician → Camera → Camera source** má byť vybraný **Canon** (stačí nastaviť raz). Hore na náhľade uvidíš model,
   režim a stav.
5. Ak sa fotoaparát nenájde, ťukni **Reconnect** (pozri aj [Keď niečo nejde](06-problemy.md)).

Pod náhľadom vidíš objektív, batériu a počet fotiek, ktoré sa ešte zmestia na kartu.

## Preset: Indoor / Outdoor

Najrýchlejšie nastavenie expozície je jedno ťuknutie:

| Preset | Čas | Clona | ISO | Biela |
|---|---|---|---|---|
| **Indoor** (vnútri, s bleskom) | 1/125 | f/8 | 400 | 5600 K |
| **Outdoor** (vonku) | 1/160 | f/11 | 100 | 5500 K |

- Každý nový event začína na **Indoor**.
- Keď zmeníš ktorúkoľvek hodnotu, preset sa prepne na **Custom**.
- Nastavenia fotoaparátu sú rovnaké pre všetky eventy.

## Expozícia

Hodnoty **Shutter (Tv)**, **Aperture (Av)** a **ISO** meníš šípkami **‹ ›**.
Ťuknutím na hodnotu v strede sa otvorí zoznam všetkých možností.

**Test photo** urobí jednu fotku s týmito hodnotami a bleskom, aby si videl, či je dosť svetlá. Neuloží sa.

**Kompenzácia expozície** sa ukáže len vtedy, keď volič fotoaparátu nie je na **M** (v režime M nemá význam).

## Biela farba (white balance)

![Biela farba](images/admin-camera-wb.jpg)

- **Colour temperature** – nižšie číslo = studenšia (modrejšia) fotka, vyššie = teplejšia.
- **Tint (green ↔ magenta)** – pre miestnosti so zeleným alebo fialovým svetlom (LED pásy, žiarivky).
  Keď sú ľudia na fotkách zelenkastí, posuň smerom k magente, a naopak.

### Biela farba z bieleho papiera (odporúčané)

Najpresnejší spôsob, keď je na mieste zvláštne svetlo:

1. Ťukni **Calibrate with a white paper**.
2. Niekto sa postaví tam, kde budú stáť hostia, a drží **biely papier A4** smerom k fotoaparátu.
   Papier má byť osvetlený ako hostia a nesmie sa lesknúť.
3. Ťukni **Start**. Fotoaparát urobí 2–3 skúšobné fotky s bleskom (neukladajú sa).
4. LUMIA ukáže výsledok – teplotu v K a odtieň – a fotku **pred** a **po**.
   Ak zelený rámik nie je na papieri, **ťukni na papier** na fotke a meranie sa zopakuje.
5. **Done**.

![Biela farba z papiera – výsledok](images/admin-camera-papier.jpg)

## Ostrenie

![Ostrenie](images/admin-camera-ostrenie.jpg)

Spôsob ostrenia (**Focusing**) je v pohľade **Technician**, tlačidlo **Focus the scene** vidíš vždy.

- **Automatic** – LUMIA vyberie sama podľa fotoaparátu (odporúčané).
  - Novšie fotoaparáty (napr. **M50**) ostria pred každou fotkou (**Every shot**).
  - Staršie zrkadlovky (napr. **2000D**, **100D**) majú ostrenie **zamknuté** (**Locked**), lebo ich automatické ostrenie
    v boothe nefunguje spoľahlivo.
- **Pri zamknutom ostrení raz v menu fotoaparátu:** záložka Live View → **Continuous AF: Disable**. Inak fotoaparát
  počas živého obrazu stále doostruje. Fotoaparát si to pamätá; niektoré (napr. 100D) to LUMIA nevie vypnúť sama.
- **Focus the scene** – keď je ostrenie zamknuté, použi ho pri príprave:
  1. Niekto sa postaví tam, kde budú hostia.
  2. Ťukni **Focus the scene**. Po 5-sekundovom odpočte fotoaparát zaostrí a urobí skúšobnú fotku.
  3. Ostrosť ostane nastavená pre všetkých hostí. Zopakuj to, keď posunieš booth alebo fotoaparát.

## Webkamera

V **Technician → Camera → Camera source** vyber **Webcam** a pod tým konkrétnu kameru. Webkamera je náhradné riešenie –
Canon dáva výrazne lepšie fotky.

[← Príprava eventu](02-priprava-eventu.md) · [Ďalej: Zdieľanie a tlač →](04-zdielanie-a-tlac.md)
