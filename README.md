# Timegrapher på svenska

En gratis timegrapher i webbläsaren för att justera mekaniska klockor, både med balanshjul och pendel.
Den lyssnar genom telefonens mikrofon (eller analyserar en inspelning), mäter slagtalet, visar hur många
sekunder eller minuter per dygn klockan fortar eller saktar sig, kontrollerar hur jämnt den tickar (taktfel)
och talar om åt vilket håll du ska justera.

Det här är en svensk version av [AndriJU/timegrapher](https://github.com/AndriJU/timegrapher).
Appen är gjord av AndriJU; det som är tillagt här är den svenska översättningen.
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

## Bra att veta

- Att lyssna direkt fungerar bara från en `https://`-adress. Öppnas sidan som en nedladdad fil blockerar webbläsaren mikrofonen.
- Går det inte att lyssna direkt: spela in 1–2 minuters tickande med telefonens röstinspelare och välj **Öppna inspelning**.
- Klockjournalen sparas bara i den egna webbläsaren. Använd **Säkerhetskopia av journalen** för att spara den på annat håll.
- Telefonens egen klocka har oftast ett fel på 2–4 s/dygn. Kalibrera mot en kvartsklocka i Inställningar för bättre noggrannhet.
- Balanshjulets amplitud mäts inte.

Allt körs i webbläsaren; inget ljud lämnar telefonen.
