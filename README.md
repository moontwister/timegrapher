# Klocktestare

Ett gratis verktyg i webbläsaren för att kontrollera och justera mekaniska klockor, både med balanshjul och pendel (på engelska: *timegrapher*).
Den lyssnar genom telefonens mikrofon (eller analyserar en inspelning), mäter slagtalet, visar hur många
sekunder eller minuter per dygn klockan fortar eller saktar sig, kontrollerar hur jämnt den tickar (taktfel)
och talar om åt vilket håll du ska justera.

Det här är en svensk version av [AndriJU/timegrapher](https://github.com/AndriJU/timegrapher).
Appen är gjord av AndriJU. Här är den översatt till svenska och anpassad för iPhone, se [skillnader mot originalet](#skillnader-mot-originalet).
[English README](README.en.md)

**Öppna den:** https://moontwister.github.io/timegrapher/

Språk: svenska (förvalt), English, Русский och Română. Byt längst upp på sidan.

## Så gör du

1. Öppna länken i telefonen och välj **Balanshjul** eller **Pendel**.
2. Tryck på **Lyssna**, tillåt mikrofonen och tryck telefonens mikrofon (oftast i nederkanten) mot klockan.
   Använd oscilloskopet för att hitta stället där varje slag sticker upp tydligt över den röda tröskeln.
3. Ange **rätt slagtal** (slag per timme): välj ett färdigt värde, räkna ut det från antalet kuggar eller räkna baklänges från hur mycket klockan drog sig på ett dygn.
4. Efter 20–30 sekunder visas avvikelsen per dygn och ett råd.
5. Tryck på **⏸ Pausa** innan du justerar klockan, och sedan på **▶ Fortsätt**. Då startar en ny mätning som jämförs med värdet före pausen. Använd **↺ Nollställ** om du har flyttat telefonen eller om det kom ett högt ljud.
6. Spara mätningarna i klockjournalen för att se vad varje justering gav.
7. Vill du följa klockan längre: välj ett tidsfönster för slagremsan (60 s till 3 h) och byt till **Gång över tid**.

Tryck på ett värde (eller på ⓘ) för att se vad det betyder, hur det mäts och vad som är normalt.

## På iPhone

- Öppna länken i **Safari**. Länkar som öppnas inne i andra appar (till exempel Facebook) får ofta inte använda mikrofonen.
- Tryck på **Dela → Lägg till på hemskärmen** så öppnas sidan som en app. Gör det innan du börjar spara mätningar: Safari kan radera sparad data för sidor du inte har öppnat på ungefär en vecka, och appen på hemskärmen får en egen, tom journal.
- Har du AirPods eller annat headset anslutet används ändå telefonens egen mikrofon, eftersom headset ger för dåligt ljud. Vill du använda en annan mikrofon, till exempel en kontaktmikrofon, väljer du den under **Inställningar → Mikrofon** medan du lyssnar.
- Ringer det, eller låses skärmen, börjar mätningen om av sig själv när ljudet är tillbaka.
- Egen inspelning: spela in i **Röstmemon**, välj **Spara i Filer** i delningsmenyn och öppna sedan filen med **Öppna inspelning**.

## Skillnader mot originalet

Alla funktioner från [AndriJU/timegrapher](https://github.com/AndriJU/timegrapher) finns kvar, och grunden för hur slagen hittas är densamma. Det här är tillagt eller ändrat:

**Noggrannare mätning**

- Glapp i ljudet från webbläsaren räknas bort. I simuleringar kunde ett enda glapp ge upp till cirka 250 s/dygn fel; nu blir felet oftast under 1 s/dygn.
- Mätningen börjar om av sig själv efter avbrott, till exempel samtal, låst skärm eller appbyte.
- På iPhone används telefonens egen mikrofon även när ett headset är anslutet.
- Mikrofonen går att välja i inställningarna, och på iPhone visas vilken som används.
- Appen varnar om mikrofonen har för dålig ljudkvalitet.

- Mättiden väljs automatiskt: 30 s för balanshjul och 120 s för pendel, som tickar för sällan för en kort mätning.
- Mätningen börjar om när tröskeln, känsligheten eller filtret ändras, så att gamla och nya slag inte blandas.
- **Testa telefonen med en kvartsklocka** i inställningarna visar telefonens eget fel och kan räkna bort det i alla mätningar.
- Antalet rättade ljudglapp visas under mätvärdena.
- Slagtal för moraklockor och golvur, och hjälp att läsa av siffrorna på tyska urverk, till exempel från Berger & Würker.

**Lugnare och enklare på telefonen**

- Sidan står still när tröskeln eller känsligheten justeras.
- Mätvärden och råd fryser under justeringen, och rådet skrivs om högst var tredje sekund.
- Stopp, Pausa och Nollställ ligger kvar längst ner på skärmen under mätningen.
- Sidhuvudet är mindre under mätningen.
- Oscilloskopet ritas bara när det syns, vilket sparar batteri.

**Anpassat för iPhone**

- Egen ikon, och sidan öppnas som en app från hemskärmen.
- Färgerna fungerar även före iOS 17.5.
- Minustecken går att skriva i korrigeringen av telefonens klocka.
- Sidan zoomar inte in när rutan för säkerhetskopian används.
- Innehållet är anpassat för skärmens kanter och kamerautskärning.
- Hjälptexter om mikrofonen, Röstmemon och hur klockjournalen skyddas från att raderas.
- Ett tydligt meddelande om telefonen stänger av mikrofonen.

**Svenska**

- Hela appen är översatt till svenska, som är förvalt språk.
- De flesta klocktermerna är kontrollerade i Svenska Akademiens ordbok (SAOB).

Ändringarna är testade i Chrome med iPhone-mått och simulerade ljudfel, men ännu inte på en riktig iPhone.

## Källor till slagtalen

- Moraklockor och golvur, sekundpendel på cirka 99 cm: [Mora Clocks](https://www.moraclock.com/blogs/news/mora-clock-parts-what-they-are-and-when-to-replace-them)
- Siffrorna på tyska urverk, Mauthe 34 / 116 och 42 / 105: [Antique & Vintage Clock](https://antiquevintageclock.com/2019/03/17/how-to-interpret-the-numbers-on-an-antique-german-clock-movement/) och [renovering av en Mauthe](https://antiquevintageclock.com/2018/11/27/turn-of-the-century-mauthe-fms-wall-clock-restoration-the-movement/)
- Kienzle 42 / 104 och Hermle (FHS) 34 cm / 114,075: trådar på NAWCC, för [Kienzle](https://mb.nawcc.org/threads/refine-identification-of-kienzle-wall-clock.165145/) och [Hermle](https://mb.nawcc.org/threads/fhs-germany-151-030-34cm-114-075.159234/)
- Westerstrands urverk och pendellängder: [Töreboda Ur](https://torebodaur.se/)

## Bra att veta

- Att lyssna direkt fungerar bara från en `https://`-adress. Öppnas sidan som en nedladdad fil blockerar webbläsaren mikrofonen.
- Går det inte att lyssna direkt: spela in 1–2 minuters tickande med telefonens röstinspelare och välj **Öppna inspelning**.
- Klockjournalen sparas bara i den egna webbläsaren. Använd **Säkerhetskopia av journalen** för att spara den på annat håll.
- Telefonens egen klocka har oftast ett fel på 2–4 s/dygn. Kör **Testa telefonen med en kvartsklocka** i Inställningar för bättre noggrannhet.
- Balanshjulets amplitud mäts inte.

Allt körs i webbläsaren; inget ljud lämnar telefonen.
