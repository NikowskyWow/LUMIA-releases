# 6. Keď niečo nejde

[← Obsah](README.md)

Najprv otvor **Today** – červený alebo oranžový riadok väčšinou povie, čo chýba. Ťuknutím naň sa dostaneš tam, kde sa to opravuje.

## Fotoaparát

**Canon sa nenájde („no camera found“)**
- Je fotoaparát zapnutý a USB kábel zasunutý na oboch stranách? Skús iný USB port.
- Zatvor iné programy, ktoré môžu fotoaparát používať (napr. *Canon EOS Utility*, *Fotky*, okno *Importovať* od Windows) –
  fotoaparát vie naraz používať len jeden program. LUMIA to vtedy napíše na stránke Camera aj na Today.
- **Camera → Reconnect**.
- Pomôže aj vypnúť a zapnúť fotoaparát.

**Živý obraz je tmavý (s bleskom) a fotoaparát nezaostrí**
- S nastavením pre blesk (napr. Indoor 1/125 · f/8 · ISO 400) fotoaparát ukazuje obraz bez blesku – v miestnosti tmavý,
  a pri tmavom obraze nevie zaostriť.
- Volič fotoaparátu daj na **M** a v **Technician → Camera → Advanced** nechaj zapnuté **Live view always bright**. LUMIA potom pre živý
  obraz zdvihne na fotoaparáte ISO, potom otvorí clonu a nakoniec predĺži čas (najviac 1/30). Na stránke Camera to vidíš
  ako „Live view: ISO … · f/… · 1/…“.
- Pred každou fotkou sa vrátia hodnoty pre fotku (ovládače na stránke Camera), takže fotky s bleskom sú ako predtým.

**Fotky sú rozmazané**
- Pri zamknutom ostrení (napr. 2000D, 100D) zopakuj **Focus the scene** s človekom na mieste hostí.

**Fotoaparát počas živého obrazu stále doostruje (bzučí), hoci je ostrenie zamknuté**
- V menu fotoaparátu, záložka Live View, nastav **Continuous AF: Disable** a znova ťukni **Focus the scene**.
- Pri M50 skontroluj v **Technician → Camera → Focusing**, či je ostrenie **Automatic** alebo **Every shot**.

**Zlé farby (žltí, zelení ľudia)**
- **Camera → Calibrate with a white paper** (pozri [Fotoaparát](03-fotoaparat.md)).
- Ručne: **Colour temperature** a **Tint**.

**Fotky sú tmavé alebo svetlé**
- Indoor/Outdoor podľa miesta; pri blesku skús clonu (Av) o krok vyššie alebo nižšie.

## Layout

**Today hlási, že nie je layout, hoci je zapnutý**
- Layout musí mať aspoň jedno **miesto na fotku**. Layout len s rámikom (overlay) hostia použiť nemôžu – v zozname
  layoutov má značku **No photo**.
- Otvor **Technician → Layouts**, vyber layout a ťukni **+ Photo**. Vo vrstvách (Layers) daj **Overlay** nad **Photo 1**, aby bol
  rámik nad fotkou.

## Tlač

- Je tlačiareň zapnutá, má papier a farbiacu pásku?
- Skontroluj **Printing**: správna tlačiareň a papier. Po zmene papiera vo Windows ťukni **Read again**. **Test print** ukáže, či tlačiareň tlačí.
- Ak sa nič nedeje, pozri frontu tlače vo Windows (*Tlačiarne a skenery → tlačiareň → Otvoriť frontu*) a zruš zaseknutú úlohu.

## Bez internetu

Nič sa nestratí:

- **Maily** čakajú a pošlú sa samé, keď je internet späť.
- **SmugMug** nahrá fotky neskôr (aj po reštarte).
- **QR kód cez LUMIA Cloud** – hosť si ho môže naskenovať, ale fotku na stránke uvidí, až keď sa booth pripojí a nahrá ju.
  Ak internet na mieste nebude vôbec, prepni zdroj na **Booth Wi-Fi** (pozri [Zdieľanie a tlač](04-zdielanie-a-tlac.md#qr-kód-pre-hostí)).
- **AI efekty** bez internetu nefungujú. Pri krátkom výpadku booth počká najviac minútu a pošle fotku znova.
- **Výmena pozadia** funguje bez internetu, len ak je na boothe nainštalovaný offline doplnok
  (pozri [AI a pozadia](07-ai-a-pozadia.md#pozadia-bez-internetu)).

## QR kód sa neotvorí

- Zdroj **LUMIA Cloud**: má hosť v mobile internet? Je na **Today** v riadku **LUMIA Cloud** booth **Online** a event prepojený?
- Zdroj **Booth Wi-Fi**: hosť musí byť pripojený na Wi-Fi boothu; skontroluj, či je hotspot zapnutý
  a či si raz povolil **Allow firewall access**.

## E-mail neprišiel

- Nech sa hosť pozrie do **spamu**.
- **Today → E-mails**: je mail **sent**, **waiting** alebo **failed**? Pri zlej adrese použi **Fix address**.
- **Technician → Sharing → Send test e-mail** – ak príde chyba, skontroluj heslo aplikácie (Gmail) a nastavenia SMTP.

## AI efekty a pozadia

Najčastejšie problémy sú v kapitole [AI a pozadia → Keď niečo nejde](07-ai-a-pozadia.md#keď-niečo-nejde). Najprv skontroluj:

- **Today → Test internet** – má booth dobré pripojenie?
- **Today**: riadky **AI effects** a **Background change** – sú zelené?

## PIN do nastavení

PIN sa nedá obnoviť priamo na boothe. Ak ho nepoznáš, kontaktuj toho, kto booth nastavoval.

## LUMIA zamrzla alebo spadla

Zatvor a znova spusti LUMIA. Fotky, maily aj fronty sú uložené a pokračujú tam, kde skončili.

Ak LUMIA často na chvíľu zamrzne alebo AI trvá dlho, skontroluj, či je notebook na nabíjačke a či je zapnutý
**Technician → System → Performance mode** (viac v kapitole [Inštalácia](01-instalacia.md#výkonný-režim)).

## Nahlásenie problému

**Technician → Diagnostics** – tu je názov tohto boothu a záznam o tom, čo sa dialo.

- **Export diagnostics (ZIP)** – uloží súbor so záznamami. Pošli ho spolu s popisom problému
  (kedy sa to stalo, čo si robil) tomu, kto booth spravuje.
- **This device → Save name** – daj každému boothu iný názov (napr. „Booth 1“), aby sa záznamy nepomiešali.

[← Počas a po evente](05-pocas-a-po-evente.md) · [Ďalej: AI a pozadia →](07-ai-a-pozadia.md)
