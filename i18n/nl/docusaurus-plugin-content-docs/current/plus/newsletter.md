---
sidebar_position: 5
---

# Nieuwsbrief

Met de **Nieuwsbrief**-koppeling kunnen donateurs zich tijdens het doneren aanmelden voor je mailinglijst, met een aanvinkvak op het donatieformulier.

---

## Overzicht

Als de nieuwsbrief aan staat, toont het donatieformulier een aanvinkvak. Vinkt een donateur dat aan, dan voegt Kudos Donations Plus het e-mailadres en de naam toe aan je mailinglijst.

## Ondersteunde providers

- [Brevo](https://www.brevo.com/)
- [EmailOctopus](https://emailoctopus.com/)
- [MailPoet](https://www.mailpoet.com/)
- [Mailchimp](https://mailchimp.com/)
- [MailerLite](https://www.mailerlite.com/)

## Instellen

1. Ga naar **Donaties → Instellingen → ★ Nieuwsbrief**.
2. Klik onder **Nieuwsbriefprovider** op de knop om een provider te kiezen, selecteer je provider en klik op **Opslaan**. (Later wissel je met **Provider wijzigen**.)
3. Vul in het paneel dat verschijnt de **API-sleutel** van je provider in en sla je instellingen op. Kudos Donations Plus haalt dan je lijsten op bij de provider.
4. Kies de lijst waaraan nieuwe aanmeldingen worden toegevoegd (afhankelijk van de provider **Audience**, **Lijst** of **Groep**).
5. Zet **Inschakelen** onder **Nieuwsbriefprovider** aan om het aanvinkvak op je donatieformulieren te tonen.
6. Pas desgewenst de **Aanvinkvak-tekst** aan en sla je instellingen op.

Voeg je later lijsten toe of wijzig je ze bij je provider, klik dan op de knop **vernieuwen** naast de lijst om ze opnieuw op te halen. Een opgeslagen API-sleutel wordt als opgeslagen getoond, niet voluit. Met de knop **resetten** wis je na bevestiging de opgeslagen API-sleutel en de lijsten van de provider, bijvoorbeeld om een ander account te koppelen.

## Aanvinkvak-tekst

De tekst naast het aanvinkvak is standaard *"I would like to subscribe to the newsletter"*. Je kunt deze in het veld **Aanvinkvak-tekst** aanpassen aan je eigen formulering.

## Instellingen per provider

Zie de documentatie van je provider om te zien waar je je API-sleutel vindt.

### Brevo

Vereist een **Brevo API-sleutel**. Kies de **Lijst** waaraan aanmeldingen worden toegevoegd; de naam wordt opgeslagen als voor- en achternaam.

### EmailOctopus

Vereist een **EmailOctopus API-sleutel**. Kies de **Lijst** waaraan aanmeldingen worden toegevoegd; de naam wordt opgeslagen als voor- en achternaam. Stel desgewenst een **Tag** in die aan elk nieuw contact wordt toegevoegd (standaard: `kudos-donations`).

### MailPoet

MailPoet is een WordPress-plugin, dus er is geen API-sleutel nodig: Kudos Donations Plus werkt direct samen met MailPoet als het op dezelfde site is geïnstalleerd en actief is. Kies de **Lijst** waaraan aanmeldingen worden toegevoegd.

### Mailchimp

Vereist een **Mailchimp API-sleutel**. Kies de **Audience** waaraan aanmeldingen worden toegevoegd; de naam wordt opgeslagen in de velden voor voor- en achternaam van de audience. Stel desgewenst een **Tag** in die aan elk nieuw contact wordt toegevoegd (standaard: `kudos-donations`).

### MailerLite

Vereist een **MailerLite API-sleutel**. Kies de **Groep** waaraan aanmeldingen worden toegevoegd.

## Hoe aanmeldingen werken

Een aanmelding wordt één minuut nadat de donateur het donatieformulier heeft verstuurd naar je provider gestuurd, via geplande WordPress-acties. Zo wordt de betaling niet vertraagd.

:::note

Voor een aanmelding is een e-mailadres nodig. Vraagt je campagne niet om een e-mailadres, of laat de donateur het leeg, dan wordt de aanmelding genegeerd.

:::
