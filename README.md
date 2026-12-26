# Hi / Moi

<img src="./assets/gerlitek-mark-tight.png" alt="Gerlitek logo" width="20" height="20">&nbsp;I'm Piret. I take small, real problems and build
tools that people actually use, with AI along the way. Privacy and predictable costs are designed in from the start.

*[Suomeksi alla](#suomeksi).*

## Cloud services

Two browser games, two clouds. The infrastructure is code, and GitHub Actions deploys the apps with OIDC, so no cloud keys are stored.

- **Ylläri-Zombit** on **Azure** · [play](https://zombit.gerlitek.fi) · [code](https://github.com/Gerlitek/zombiet-peli)<br>
  Bicep, Azure Policy, Python on Functions, managed identities. Raw events become Parquet and a
  [stats page](https://zombit.gerlitek.fi/tilastot/) every night. Over its daily cap, the API stops itself.
- **Kimallus** on **AWS** · [play](https://kimallus.gerlitek.fi) · [code](https://github.com/Gerlitek/kimallus-peli)<br>
  Terraform for the account, CDK for the app. CloudFront, WAF, Lambda and DynamoDB, with least-privilege deploys
  and an automatic kill switch. TypeScript, Canvas and React in front.

## Scripts and scheduled jobs

Python with local AI models (Ollama): messages and photos are interpreted on your own machine.

- **Wilmaton Wilma** · [code](https://github.com/Gerlitek/wilmaton-wilma)<br>
  A daily job that turns school messages and exams into calendar events. Safe to re-run, read-only towards the school system.
- **photo-tidy** · [code](https://github.com/Gerlitek/photo-tidy)<br>
  Turns photos upright with a vision model and writes captions into the files. When unsure, it leaves the photo alone.

## Websites for everyday use

Live and free to use, built with PHP and JavaScript. Curious how they work inside?
Ask me for a walkthrough of the code.

- **[AI Radar](https://ai.gerlitek.fi)**<br>
  An hourly pipeline collects, deduplicates and scores AI news. Claude writes short Finnish introductions to new research.
- **[Harrastukset](https://harrastukset.gerlitek.fi)**<br>
  Local hobbies from many organisers in one place. Add your picks to your calendar, or subscribe to a team's games and they stay up to date.
- **[Kaappi](https://kaappi.gerlitek.fi)**<br>
  Clothes and sports gear by size. End-to-end encrypted in the browser, works offline and syncs between phones. Ask for an invite on the site.

## From problem to result

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 340, "nodeSpacing": 16, "rankSpacing": 40}}}%%
flowchart LR
    P1["🧟 Zombies with a surprise inside"] --> Z(["Ylläri-Zombit"]) --> R1["Playable online, on Azure"]
    P2["✨ A game that needs no words"] --> K(["Kimallus"]) --> R2["Told in pictures, on AWS"]
    P5["📰 Too much AI news to follow"] --> A(["AI Radar"]) --> R5["What matters today, on one page"]
    P6["⚽ Hobbies scattered across websites"] --> H(["Harrastukset"]) --> R6["Your week, in your own calendar"]
    P7["🧥 Do we already own this size?"] --> C(["Kaappi"]) --> R7["The answer on your phone"]
    P3["🎒 School messages pile up"] --> W(["Wilmaton Wilma"]) --> R3["Exams and events in the calendar"]
    P4["📷 Photos lie on their side"] --> T(["photo-tidy"]) --> R4["Upright photos with captions"]

    classDef cloud fill:#1f6feb,stroke:#1f6feb,color:#ffffff
    classDef script fill:#1a7f37,stroke:#1a7f37,color:#ffffff
    classDef site fill:#a8328a,stroke:#a8328a,color:#ffffff
    class Z,K cloud
    class W,T script
    class A,H,C site
```

🔵 Cloud services · 🟣 Websites · 🟢 Scripts and scheduled jobs

## Suomeksi

Olen Piret. Teen arjen ongelmista toimivia palveluja ja vien ne itse ideasta julkaisuun ja ylläpitoon.

- **Pilvipalvelut:** rakennan palveluja Microsoftin ja Amazonin pilveen (Azure ja AWS). Julkaisu on automatisoitu, ja kulut pysyvät hallinnassa.
- **Verkkopalvelut:** teen sivustoja, joista löytää nopeasti olennaisen, oli kyse tekoälyuutisista, harrastuksista tai kodin varaston sisällöstä.
- **Automaatio:** siirrän toistuvat työt koneelle. Esimerkiksi tekoäly lukee pitkät viestit, poimii niistä olennaisen ja vie tapahtumat kalenteriin.
- **Tekoäly:** käytän sitä sekä kehitystyössä että osana palveluja. Yksityiset viestit ja kuvat tulkitsee paikallinen tekoäly (Ollama), joka toimii omalla koneella ilman nettiyhteyttä.

Kerron mielelläni lisää, myös ilman teknistä sanastoa.
