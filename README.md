# Statsskicket

Statsskicket is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://statsskicket.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/statsskicket

> Utforska hur Sverige och andra länder styrs: slå av friheter, bilda regering i riksdagen och ändra en grundlag.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Utforska hur Sverige och andra länder styrs: slå av friheter, bilda regering i riksdagen och ändra en grundlag.

![Statsskicket](https://www.skolappar.org/images/27da334c2204872444bc6e57096e1724.png)

**Spela:** https://statsskicket.skolappar.org · **På Skolappar:** [skolappar.org/app/statsskicket](https://www.skolappar.org/app/statsskicket) · öppen källkod (MIT)

## Om appen

Sex stationer om hur ett land styrs. Slå av friheter en i taget och se när en demokrati blir en diktatur, jämför monarkier och republiker i tio länder, ta reda på vem som bestämmer vad – kommun, region, riksdag och regering, EU och Sametinget – fördela 349 mandat i en riksdag med fiktiva partier, rösta fram en statsminister, prova misstroende och ändra en grundlag med två beslut och ett val emellan. Nivå 1–3 och en Kluring, ledtrådar i tre steg och repetition av det som gick fel. Avslutas med en blandad utmaning och en fråga utan rätt svar om yttrandefrihet. Lgr22 SH.7-9.3.1, 3.3 och 3.4. För åk 7–9, byggd för åk 8.

## Läroplanen

Statsskicket följer Lgr22 och tränar det här centrala innehållet:

- **Samhällskunskap, åk 7–9 – Beslutsfattande och politiska idéer:** Vad begreppen demokrati och diktatur, monarki och republik samt parlamentarism och presidentstyre innebär. Exempel på hur dessa olika stats- och styrelseskick kan fungera. (SH.7-9.3.1)
- **Samhällskunskap, åk 7–9 – Beslutsfattande och politiska idéer:** Sveriges politiska system med Europeiska unionen, riksdag, regering, Sametinget, regioner och kommuner. Sveriges grundlagar. (SH.7-9.3.3)
- **Samhällskunskap, åk 7–9 – Beslutsfattande och politiska idéer:** Var olika beslut fattas och exempel på hur besluten påverkar individer, grupper och samhället i stort. Individers och gruppers möjligheter att påverka den demokratiska processen. (SH.7-9.3.4)

## Om Skolappar

Statsskicket är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Statsskicket körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
python3 -m http.server 8080
```

## Upplägg

Varje station börjar med en **modell att utforska** och en fråga där eleven gissar först. Sedan kommer sex
uppgifter som klättrar från **Nivå 1 (åk 7)** via Nivå 2 (åk 8) och Nivå 3 (åk 9) till **Kluring** (en försmak av
gymnasiet). Rätt på första försöket ger en nivå upp, två fel en nivå ned. Ledtrådar finns i tre steg (knuff →
metod → ett löst steg), en omgång utan ledtrådar ger en extra stjärna, missade uppgifter kommer tillbaka som
repetition, och fyra rätt i rad gör stationen "klar". Ett fel svar får en förklaring av just det misstaget, och
varje station slutar med "Det här kan du nu". Uppgifterna slumpas och alla tal räknas fram i koden, så svaret
och förklaringen stämmer alltid.

## Stationer

1. **Demokrati eller diktatur** – Exempelland med sju friheter som går att slå av (fria val, flera partier,
   allmän och lika rösträtt, fri press, yttrandefrihet, mötesfrihet, oberoende domstolar) och en mätare från
   demokrati till diktatur. Sortera kännetecken, hitta friheten som saknas, vad även diktaturer har, representativ
   och direkt demokrati, maktdelning.
2. **Monarki eller republik** – tio länder (Sverige, Norge, Danmark, Storbritannien, Spanien, Japan, Tyskland,
   Finland, Frankrike, USA) och ett schema över hur makten går från folket; prova en misstroendeomröstning under
   parlamentarism, presidentstyre och blandform.
3. **Vem bestämmer vad?** – EU, riksdag och regering, 21 regioner, 290 kommuner och Sametinget. Beslut från
   vardagen till rätt nivå, sätt att påverka innan man fyllt 18, skillnaden mellan lagen och den som utför
   (gratis skollunch står i skollagen, matsedeln bestämmer kommunen), EU:s förordningar och direktiv.
4. **Riksdag och regering** – 349 platser med påhittade partier: dra i reglagen och se 4-procentsspärren,
   godkänn en statsminister (negativ parlamentarism: förslaget faller först vid 175 nej) och rösta om
   misstroende. Egen majoritet, valdagen, talmannen, KU, förbud mot ministerstyre och lagens väg från utredning
   till Svensk författningssamling.
5. **Grundlagarna** – de fyra grundlagarna som böcker på en hylla, och en modell där en grundlag ändras: två
   likadana beslut med ett riksdagsval emellan. Offentlighetsprincipen, meddelarfrihet, censurförbud och
   yttrandefrihetens gränser.
6. **Blandad utmaning** – åtta uppgifter från alla stationer och ideologiernas kärna (liberalism, konservatism,
   socialism, ekologism, nationalism – utan partier), och sist en fråga utan rätt svar: "Vad tycker du – och
   varför?" om gränsen mellan yttrandefrihet och kränkningar i sociala medier. Den räknas inte.

## Källor

riksdagen.se, regeringen.se, regeringsformen (SFS 1974:152), val.se, skr.se, sametinget.se, europa.eu och
eu-upplysningen, skollagen (SFS 2010:800), brottsbalken (SFS 1962:700) och Skolverkets kursplan i samhällskunskap.

## Integritet

Inget konto, ingen reklam. Stjärnor, nivåer och ljudval sparas bara i `localStorage` (nycklar som börjar med
`statsskicket:`). Den enda externa filen är Skolappars `kotten.js` (anonyma räkningar av omgångar). Ingen
talsyntes; ljuden görs i webbläsaren.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
