---
sidebar_position: 5.5
---

# Veelgestelde vragen en problemen oplossen

---

## Algemeen

### Is Kudos Donations gratis?

Ja, Kudos Donations is gratis en open source. [Kudos Donations Plus](/docs/plus) is een optionele betaalde add-on met extra functies.

### Neemt Kudos Donations een deel van mijn donaties?

Nee. Donaties komen rechtstreeks op je eigen Mollie- of Stripe-account terecht, en Kudos Donations rekent zelf geen kosten. Je betaalt alleen de transactiekosten van je betaalprovider; zie de [tarieven van Mollie](https://www.mollie.com/nl/pricing) en de [tarieven van Stripe](https://stripe.com/nl/pricing).

### Welke betaalproviders en betaalmethoden worden ondersteund?

Mollie en Stripe. Welke betaalmethoden je donateurs kunnen gebruiken, hangt af van je provider en van de methoden die op je account actief zijn. Zie [Betaalprovider](/docs/installation/payment-provider).

### Kan ik Kudos Donations in mijn land gebruiken?

Je kunt Kudos Donations gebruiken in elk land dat je betaalprovider ondersteunt. Zie de landen die worden ondersteund door [Mollie](https://help.mollie.com/hc/nl/articles/115002116105) en [Stripe](https://stripe.com/global).

### Werkt Kudos Donations op meertalige websites?

Ja, met WPML of Polylang. Eén campagne werkt in alle talen, zodat de donaties en het doel bij elkaar blijven, en de teksten ervan kun je vertalen. Zie [Meertalige websites](/docs/campaigns/translating).

## Problemen oplossen

### Het donatieformulier verschijnt niet op mijn pagina

Log in als beheerder en bekijk de pagina: in plaats van het formulier toont Kudos Donations dan wat er ontbreekt, bijvoorbeeld dat er geen betaalprovider is ingesteld of dat Mollie niet gekoppeld is. Bezoekers zien in dat geval niets.

- Controleer of je [betaalprovider](/docs/installation/payment-provider) gekoppeld is en of er in het blok of de shortcode een campagne is gekozen.
- Werkt het formulier nog steeds niet, bijvoorbeeld omdat een pagebuilder of thema het op een ongebruikelijke manier toevoegt, zet dan **Laad altijd assets** aan onder [Geavanceerd](/docs/settings/advanced).

### Het formulier verschijnt pas na scrollen of klikken, of helemaal niet

Dit komt meestal door een plugin voor snelheidsoptimalisatie die JavaScript uitstelt of samenvoegt, zoals WP Rocket, LiteSpeed Cache of Autoptimize. Het donatieformulier wordt door JavaScript opgebouwd, dus het verschijnt pas als dat is uitgevoerd.

Sluit Kudos Donations en de WordPress-scripts die het gebruikt uit van deze opties, door deze twee regels aan de uitzonderingenlijst van de plugin toe te voegen:

```
kudos
/wp-includes/js/dist/
```

- **WP Rocket:** *File Optimization → Delay JavaScript execution → Excluded JavaScript Files*. Laadt het formulier nog steeds laat, voeg ze dan ook toe onder *Load JavaScript deferred → Excluded JavaScript Files*.
- **LiteSpeed Cache:** *Page Optimization → JS Settings*. Voeg ze toe aan *JS Deferred / Delayed Excludes*, en aan *JS Excludes* als *JS Combine* aan staat.
- **Autoptimize:** *JS, CSS & HTML → Exclude scripts from Autoptimize*.

Leeg daarna de cache van de plugin en bekijk de pagina in een privévenster.

### Het formulier ziet er ongestijld of kapot uit

Het stylesheet van het formulier kon niet worden geladen, dus het formulier wordt zonder opmaak getoond. Veelvoorkomende oorzaken zijn een cache of CDN die na een update een verouderde pagina toont, of een beveiligings- of optimalisatieplugin die het bestand blokkeert.

- Leeg de cache van je cacheplugin en eventuele CDN-cache, en laad de pagina opnieuw.
- Zoek in de ontwikkelaarsconsole van je browser naar een foutmelding die begint met **Kudos Donations: failed to load**. Die laat zien welk bestand niet geladen kon worden.
- Voegt een plugin CSS-bestanden samen of verplaatst die ze, sluit `kudos` dan uit van die optie.

### Terugkerende donaties zijn niet beschikbaar

Je betaalprovider moet terugkerende betalingen op je account ondersteunen. Bij Mollie moet SEPA-incasso, creditcard of PayPal actief zijn; bij Stripe is het op alle accounts beschikbaar. Zie [Terugkerende betalingen](/docs/installation/payment-provider#recurring-payments).

Heb je je Mollie-account aangepast nadat je het hebt gekoppeld, klik dan op **Betaalmethoden vernieuwen** onder **Donaties → Instellingen → Betaling**.

### Een donatie blijft op "Open" staan terwijl hij betaald is

Je betaalprovider laat Kudos Donations weten dat een betaling is voltooid door je website aan te roepen (een webhook). Is je website niet bereikbaar vanaf het internet, bijvoorbeeld een lokale of met een wachtwoord beveiligde testsite, dan komen die meldingen niet aan. Kudos Donations controleert de betaling dan na ongeveer tien minuten zelf opnieuw.

Controleer bij Stripe ook of de webhook is ingesteld; zie [Stripe-webhook](/docs/installation/payment-provider#webhook).

### Donateurs krijgen geen ontvangstbewijs

- Controleer of **E-mailontvangstbewijzen verzenden** aan staat in de [e-mailinstellingen](/docs/settings/email), en of je campagne om het e-mailadres van de donateur vraagt.
- Gebruik **Test e-mail** op dezelfde pagina om te controleren of e-mails aankomen.
- Komen e-mails van je website in de spam terecht of komen ze helemaal niet aan, stel dan op dezelfde pagina **aangepaste SMTP instellingen** in.

### Hoe zegt een donateur een terugkerende donatie op?

Ontvangstbewijzen van terugkerende donaties bevatten een link waarmee de donateur kan opzeggen. Je kunt een abonnement ook zelf opzeggen onder [Abonnementen](/docs/donations/subscriptions).
