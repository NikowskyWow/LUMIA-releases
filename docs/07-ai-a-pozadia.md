# 7. AI a pozadia

[← Obsah](README.md)

- **AI fotka** – AI premení štandardnú fotku na iný štýl alebo scénu (komiks, olejomaľba, zimný les…).
- **Pozadie** – LUMIA vystrihne ľudí z fotky a dá ich na iné pozadie. Ľudia sa nemenia.

Obe veci sa pripravujú na webe v **LUMIA Cloud** a booth si ich stiahne. Na boothe ich už len skontroluješ.

**Každá AI fotka a každé vystrihnutie stojí peniaze**, aj pri teste:

| Čo | Približná cena | Ako dlho trvá |
|---|---|---|
| AI fotka | 0,05 – 0,20 $ podľa modelu a kvality | asi 40 sekúnd, niekedy 2 – 3 minúty |
| Vystrihnutie ľudí | 0,10 $ za fotku (ďalšie pozadia na tej istej fotke sú už zadarmo) | asi 10 sekúnd |

Pri layoute s viacerými fotkami vznikne AI fotka z každej z nich: layout so 4 fotkami = 4 AI fotky = 4× cena.

## Čo treba mať pripravené

- Booth je **spárovaný** s LUMIA Cloud a beží na ňom event z webu
  (**Event → Use this event**, pozri [Zdieľanie a tlač](04-zdielanie-a-tlac.md#lumia-cloud-ak-ho-používate)).
- Na mieste je **internet**.

API kľúče na booth písať nemusíš. Sú na serveri a booth si ich po spárovaní prevezme ako zálohu.

## AI efekty na webe

Otvor event → **Setup → AI effects**.

![AI efekty eventu na webe](images/web-ai-efekty.jpg)

### 1. Pridaj efekt

1. **+ New AI effect** → ťukni na názov efektu, aby sa otvoril.
2. **Name** – názov, ktorý uvidí hosť.
3. **Prompt** – čo má AI s fotkou urobiť. Najlepšie fungujú prompty v angličtine. Oplatí sa pridať aj vetu, aby tváre
   ostali rovnaké (*Keep the faces recognisable.*).
4. **+ Reference pictures** – obrázky, ktoré má AI použiť, napr. logo alebo maskot. V prompte na ne ukážeš cez `@názov`,
   napr. *Put @logo on the T-shirts.*
5. Prepínač pri efekte ho zapína a vypína. Šípkami **↑ ↓** meníš poradie.

Hosťom sa ponúknu len **zapnuté** efekty.

### 2. Vyber model a kvalitu

Hore v **AI generation for this event** je nastavenie pre všetky efekty eventu. Nový event ho dostane vyplnené
zo **Settings → AI generation** a väčšinou ho netreba meniť.

- **Model** – **GPT Image 2.6 Sunburst** najlepšie drží podobu tvárí, **GPT Image 2.6 Flare** je rýchlejší,
  **Nano Banana 3** je od Googlu.
- **Quality** a **Size** – vyššia kvalita a väčší rozmer = drahšie a pomalšie.

Jeden efekt môže mať vlastné nastavenie: otvor ho → **Override**. V zozname potom má značku **own settings**.
Späť ho vrátiš cez **Use the event settings**.

### 3. Vyskúšaj efekt a nastav ukážku

Hosť pri výbere vidí pri každom efekte obrázok – **ukážku**. Dole v otvorenom efekte je **Test this effect**:

![Test efektu](images/web-ai-test.jpg)

1. Vyber testovaciu fotku alebo pridaj novú cez **+ Add test photo**. Použi fotku z tímu, **nie hostí** – ostane na serveri.
2. **Generate** – vznikne jedna skutočná (platená) AI fotka.
3. Ak sa ti páči, ťukni **Use as preview for guests**.

Ukážky pre všetky efekty naraz spravíš cez **Generate previews for all effects…** Cenu a čas vidíš vopred:

![Ukážky pre všetky efekty](images/web-ai-ukazky.jpg)

> **Nenechávaj efekt bez ukážky.** Booth by namiesto nej ukázal prvú AI fotku, ktorá s efektom vznikne,
> teda fotku skutočného hosťa.

### 4. Pošli to na booth

Ťukni **Send to booths**. Samotné **Save** zmeny len uloží na webe, na booth sa nedostanú.

Booth si zmeny stiahne väčšinou do minúty a použije ich medzi hosťami, nikdy nie uprostred fotenia. Hore potom uvidíš
*Every booth running this event has it.*

### Iný layout pre AI fotku

AI fotka sa vloží do rovnakého layoutu ako štandardná. Ak má mať iný rámik (napr. s logom AI zóny):

1. V **Setup → Layouts** priprav druhý layout a **vypni** ho bodkou, aby si ho hostia nevybrali na fotenie.
2. Vyber pôvodný layout a v **AI version** zvoľ ten druhý.
3. **Send to booths**.

## Pozadia na webe

Otvor event → **Setup → Backgrounds**.

![Pozadia eventu na webe](images/web-pozadia.jpg)

1. **+ Add backgrounds** – nahraj obrázky, najlepšie v rovnakej orientácii ako fotky a aspoň **3000 px** na dlhšej strane.
2. Zapni tie, ktoré chceš ponúknuť.
3. **Send to booths**.

Nižšie je **Background removal** – ako presne sa ľudia vystrihujú. Bežne netreba nič meniť. Ak event potrebuje niečo iné
(napr. tieň pod ľuďmi), zapni **Own settings for this event**, uprav to a ťukni **Save**. Platí to od ďalšej fotky.
**Test the saved settings** vystrihne jednu testovaciu fotku (platené).

### Jedno pozadie automaticky na každú fotku

Ak má mať každá fotka to isté pozadie a hosť si nemá vyberať:

1. Na webe nechaj zapnuté **presne jedno** pozadie.
2. Na boothe zapni **Guests → What guests can do → Background automatically**. Nastavuje sa na **každom boothe** zvlášť.

![Pozadie automaticky](images/admin-booth-pozadie-auto.jpg)

- Hosť po fotení chvíľu vidí „Pripravujem pozadie…“ a potom fotku s pozadím.
- Cez QR, tlač, e-mail aj SmugMug ide **len fotka s pozadím**. Fotka bez neho ostane v zálohe na boothe a v jeho galérii.
- Keď sa vystrihnutie nepodarí (napr. na fotke nikto nie je), hosť dostane štandardnú fotku bez chybovej hlášky.
- Pri dvoch a viacerých zapnutých pozadiach si hosť vyberá sám ako zvyčajne.

## Kontrola na boothe

**Technician → AI** – hore má byť modrá poznámka, že efekty sú z LUMIA Cloud, a veta *AI pictures are made through LUMIA Cloud*:

![AI efekty na boothe](images/admin-ai-effects.jpg)

**Technician → Backgrounds → Test Background Removal** – v riadku **1** (Leonardo.Ai via LUMIA Cloud) má svietiť zelená bodka.
Riadok **2** je záloha bez internetu. **Pick test photo** vyskúša vystrihnutie na jednej fotke (platené).

![Pozadia na boothe](images/admin-backgrounds.jpg)

**Today** – riadky **AI effects** a **Background change** majú byť zelené.

Potom sprav jedno skúšobné sedenie: fotka → AI štýl → pozadie → QR v mobile.

> Efekty a pozadia sa dajú zmeniť aj priamo na boothe, ale ďalšie **Send to booths** ich prepíše. Meň ich preto na webe.

### Vytlačené menu efektov

**Technician → AI → Print previews of all active effects** vytlačí každú ukážku na celý papier s číslom v rohu.
Polož ich k boothu. Rovnaké čísla vidí hosť aj pri výbere na obrazovke, takže stačí povedať „chceme dvojku“.

![Vytlačené ukážky](images/admin-ai-ukazky-tlac.jpg)

## Čo vidí hosť

| | |
|---|---|
| ![Výber štýlu](images/host-10-ai.jpg) | **AI štýly** – hosť vyberie jeden alebo viac štýlov a ťukne **Vytvoriť**. |
| ![AI sa robí](images/host-14-ai-robi.jpg) | **AI fotka sa robí** – pod fotkou pribudne dlaždica pre každý štýl. Hosť nemusí čakať, môže odísť alebo robiť niečo iné. |
| ![Tlač vopred](images/host-15-ai-tlac.jpg) | **Tlač vopred** – hosť ťukne na dlaždicu, potom na **Tlačiť** a počet kusov. Booth AI fotku vytlačí sám, keď bude hotová. |
| ![AI hotová](images/host-16-ai-hotovo.jpg) | **Hotovo** – AI fotka je medzi verziami. Štandardná fotka ostáva. |
| ![Výber pozadia](images/host-11-pozadie.jpg) | **Pozadie** – hosť vyberie jedno alebo viac pozadí a ťukne **Použiť**. |
| ![Nové pozadie](images/host-17-pozadie-hotovo.jpg) | **Nové pozadie** – pribudne ako ďalšia verzia fotky. |

AI štýl aj pozadie sa dajú pridať aj neskôr: fotku stačí otvoriť z **galérie**. Značka ✨ s číslom pri fotke v galérii
znamená, že sa pre ňu práve robí AI.

### QR kód a AI

QR vedie na jednu stránku so všetkými verziami fotky. Hosť ho môže naskenovať hneď: AI fotka, ktorá sa ešte robí, je tam ako
„AI scéna sa pripravuje…“ a keď je hotová, stránka ju ukáže sama.

![Stránka hosťa: AI sa robí a hotová](images/host-18-qr-stranka.jpg)

## Keď niečo nejde

**Hosť nevidí AI štýly alebo Pozadie**
- **Guests → What guests can do**: sú zapnuté **AI effects** a **Change background**? Pri evente z webu to nastav na webe
  v **Setup → Guest flow** a pošli na booth.
- Je zapnutý aspoň jeden efekt alebo pozadie a bolo kliknuté **Send to booths**?
- **Today**, riadok **LUMIA Cloud**: je booth **Online** a event prepojený (*event linked*)?

**AI trvá dlho**
- Bežne je to asi 40 sekúnd. Po minúte hosť vidí „AI dnes trvá dlhšie ako zvyčajne…“. Netreba nič robiť ani spúšťať to
  znova, druhý pokus by sa platil tiež.

**„Čakám na internet…“**
- Booth čaká na internet najviac minútu a fotku pošle znova sám. Skontroluj pripojenie: **Today → Test internet**.

**AI sa nepodarila (dlaždica s ⚠)**
- Vypadol internet na dlhšie alebo AI fotku odmietla. Najčastejšie odmietne príliš odhalené alebo násilné zábery
  a niekedy známe osobnosti či značky v prompte.
- Skús štýl ešte raz alebo vyber iný. Ak padá stále ten istý efekt, uprav jeho prompt na webe.
- Ak bola objednaná tlač vopred, nevytlačí sa nič.

**Pozadie sa nepodarilo**
- Musí byť na fotke aspoň jeden dobre viditeľný človek.
- Pri slabom internete to booth skúsi spolu 3-krát. Potom použije offline doplnok, ak je nainštalovaný.

**Na webe pribudli zmeny, ale booth má staré**
- Na webe musí byť *Sent as revision…*, nie *Unsaved changes* ani *not sent yet*.
- Kým hosť fotí alebo má otvorenú svoju fotku, booth so zmenou čaká. Ťukni **Hotovo** a do minúty ju prevezme.

**Koľko AI fotiek vzniklo a koľko stáli** – na webe v evente, záložka **AI**.

## Bez LUMIA Cloud

### AI s vlastným kľúčom

Pri evente vytvorenom len na boothe sa AI nastavuje priamo tam:

1. **Technician → AI → How AI pictures are made** – vyber **OpenAI GPT Image** alebo **Google Nano Banana 3** a vlož **API key**.
2. Na tej istej stránke hore **Add effect** – názov, prompt, prípadne referenčné obrázky a ukážka pre hostí.

Pri evente z webu je model a kvalita len na pozretie. Kľúč booth použije ako zálohu,
keď AI nevie spraviť server:

![Ako sa robia AI fotky pri evente z webu](images/admin-ai-provider.jpg)

### Pozadia bez internetu

**Technician → Backgrounds → Offline background removal** – offline doplnok, ktorý vystrihuje priamo v počítači. Je pomalší a pri vlasoch
menej presný, ale funguje bez internetu a zadarmo.

- **Download & install** ho stiahne raz. Je veľký, sprav to doma na dobrom internete, nie na evente.
- Ak sa tam píše *Cannot check the download*, ozvi sa tomu, kto booth spravuje.

[← Keď niečo nejde](06-problemy.md) · [Obsah](README.md)
