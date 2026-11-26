---
sidebar_position: 3
---

# Betaalprovider

Zodra je Kudos Donations hebt [geïnstalleerd](./install.md) en geactiveerd, is de volgende stap het koppelen van een betaalprovider. Kudos Donations werkt met **Mollie** en **Stripe**. Donaties komen rechtstreeks op je eigen account bij de provider terecht; Kudos Donations rekent zelf geen kosten.

---

## Aan de slag

Ga naar het menu **Donaties** in de WordPress-beheeromgeving. Bovenaan helpt een banner je stap voor stap op weg:

1. **Kies een betaalprovider** - kies Mollie of Stripe.
2. **Koppel Mollie** (of **Koppel Stripe**) - voeg een test-API-sleutel toe om alles uit te proberen voordat je live gaat.
3. **Voeg toe aan je website** - plaats het donatieformulier op een pagina, zie [Je eerste campagne](./first-campaign.md). Deze stap is voltooid zodra het formulier op je website verschijnt.
4. **Ga live** - doe een testdonatie om te controleren of alles werkt, voeg daarna je live API-sleutel toe zodra je account is geverifieerd en schakel over naar livemodus.

Nieuwe installaties bevatten al een campagne die klaar is voor gebruik, zodat je het formulier meteen op je website kunt plaatsen en een testdonatie kunt doen.

Als je op een stap klikt, ga je direct naar de juiste plek in de instellingen. Alle betaalinstellingen vind je ook onder **Donaties > Instellingen > Betaling**.

:::tip

Je kunt op elk moment overstappen naar een andere provider. Donaties en abonnementen via de vorige provider worden gewoon verder verwerkt, zolang de API-sleutel daarvan ingesteld blijft.

:::

## Test- en livemodus

Nieuwe installaties starten in de modus **Test**, onder **API modus** in de betaalinstellingen. Testbetalingen gebruiken de testomgeving van je provider, dus er wordt geen echt geld overgemaakt. Doe een testdonatie op je website om te controleren of alles werkt en zet de modus daarna op **Live** om echte donaties te ontvangen.

## Mollie

:::tip

Je kunt je Mollie API-sleutels ophalen via [deze pagina](https://my.mollie.com/dashboard/developers/api-keys).

:::

Vul onder **API-sleutels** je Mollie **test**-sleutel (begint met `test_`) en **live**-sleutel (begint met `live_`) in. Zodra een sleutel is opgeslagen, toont het paneel **Beschikbare betaalmethoden** de betaalmethoden die in je Mollie-account actief zijn. Pas je de betaalmethoden aan in je Mollie-dashboard, klik dan op **Betaalmethoden vernieuwen** om de lijst bij te werken.

![Mollie Instellingen Tab](../../../../../static/img/nl/mollie-tab-completed.png)

Mollie is beschikbaar voor geregistreerde bedrijven en organisaties.

### Terugkerende betalingen {/* #recurring-payments */}

Als je abonnementsbetalingen wilt inschakelen, moet je een van de volgende betaalmethoden activeren in je Mollie-account:

- SEPA-incasso
- Creditcard
- PayPal

:::info

Voor meer informatie over terugkerende betalingen met Mollie, bekijk [deze pagina](https://help.mollie.com/hc/nl/articles/214558045).

:::

## Stripe

:::tip

Je vindt je Stripe API-sleutels in het [Stripe-dashboard](https://dashboard.stripe.com/apikeys).

:::

Vul onder **API-sleutels** je Stripe **test**- en **live**-sleutel in (geheime sleutels, beginnend met `sk_test_` en `sk_live_`). Een beperkte sleutel (`rk_test_` of `rk_live_`) werkt ook. Het paneel met betaalmethoden toont de methoden die beschikbaar zijn voor je donateurs; die beheer je in je Stripe-dashboard.

Stripe is ook beschikbaar voor particulieren en zzp'ers in [ondersteunde landen](https://stripe.com/global).

### Webhook

Stripe laat Kudos Donations via een webhook weten wanneer een betaling is voltooid of een abonnement verandert. Wanneer je je API-sleutel opslaat, registreert Kudos Donations deze webhook automatisch bij Stripe, dus normaal gesproken hoef je niets te doen.

Mag je sleutel geen webhooks aanmaken (bijvoorbeeld een beperkte sleutel), dan toont Kudos Donations een melding en een **Webhook**-paneel in de betaalinstellingen. Doe in dat geval het volgende:

1. Kopieer de webhook-URL uit het paneel.
2. Voeg deze in je [Stripe-dashboard](https://dashboard.stripe.com/webhooks) toe als webhook-endpoint, in dezelfde modus (live, of de sandbox- of testmodus) als de sleutel die je hebt ingevoerd.
3. Kopieer het **signing secret** van het endpoint uit het Stripe-dashboard en plak het in het veld daarvoor.

Het endpoint heeft deze gebeurtenissen nodig: `checkout.session.completed`, `checkout.session.expired`, `checkout.session.async_payment_succeeded`, `checkout.session.async_payment_failed`, `invoice.payment_succeeded` en `customer.subscription.deleted`.

:::note

Test- en livemodus hebben elk een eigen webhook-endpoint en signing secret nodig: een test-secret werkt niet voor livebetalingen, en andersom.

:::

### Terugkerende betalingen {/* #recurring-payments-stripe */}

Met Stripe zijn terugkerende betalingen op alle accounts beschikbaar.

## Volgende stap

Zodra je provider gekoppeld is, kun je [het donatieformulier op je website plaatsen](./first-campaign.md).
