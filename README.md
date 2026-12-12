# Kottenboten – programmera en väg till nöten

Kottenboten – programmera en väg till nöten is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://kottenboten.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/kottenboten

> Bygg ett program av pilar som styr Kottenboten genom skogen fram till nöten. Teknik åk 4–6: programmering och styrning, steg för steg.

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

Bygg ett program av pilar som styr Kottenboten genom skogen fram till nöten. Teknik åk 4–6: programmering och styrning, steg för steg.

![Kottenboten – programmera en väg till nöten](public/kort.png)

**Spela:** https://kottenboten.skolappar.org · **På Skolappar:** [skolappar.org/app/kottenboten](https://www.skolappar.org/app/kottenboten) · öppen källkod (MIT)

## Om appen

Kottenboten är ett programmeringspussel i teknik för åk 4–6. Barnet bygger ett program av pilar – sväng vänster, framåt, sväng höger – som styr en liten robot genom skogen fram till nöten. Programmet ligger kvar efter varje körning, så när roboten stöter på en sten eller går ut i skogens kant är det ett steg som ska bytas, inte hela vägen.

15 banor i tre nivåer: rakt fram och en sväng, vägar runt stenar, och längre vägar med flera riktningsbyten. Roboten går steg för steg så att barnet ser vad varje kommando gör, och en bana ger en stjärna när programmet når nöten utan att stanna.

Spelet ritas helt i kod (inga bildfiler) och alla instruktioner sägs högt med förinspelade röstfiler, så det fungerar även för den som läser långsamt. Ingen inloggning, ingen reklam, inga länkar ut.

Lgr22, teknik åk 4–6: ”Styrning av egna konstruktioner eller andra föremål med programmering.” Appen tränar att dela upp en väg i steg, att välja riktning och att felsöka ett program som inte når fram.

## Läroplanen

Kottenboten följer Lgr22 och tränar det här centrala innehållet:

- **Teknik, åk 4–6 – Arbetsmetoder för utveckling av tekniska lösningar:** Styrning av egna konstruktioner eller andra föremål med programmering. (TK.4-6.3.3)

## Om Skolappar

Kottenboten är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Kottenboten körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
