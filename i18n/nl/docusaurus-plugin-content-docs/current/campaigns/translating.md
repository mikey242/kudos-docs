---
sidebar_position: 6
---

# Meertalige websites

Kudos Donations werkt samen met [WPML](https://wpml.org/) en [Polylang](https://polylang.pro/). Eén campagne werkt in alle talen van je website, dus alle donaties tellen mee voor hetzelfde totaal en doel, in welke taal de donateur ook doneert.

---

:::info

Voor het vertalen van campagnes heb je Kudos Donations 4.4.0 of nieuwer nodig. Met WPML heb je ook de add-on **String Translation** nodig.

:::

## Hoe het werkt

Wanneer je een campagne opslaat, meldt Kudos Donations de teksten ervan aan bij WPML of Polylang om te vertalen. Campagnes die al bestonden voordat je WPML of Polylang installeerde, worden automatisch aangemeld; je hoeft ze dus niet allemaal opnieuw op te slaan.

De volgende teksten van een campagne kun je vertalen:

- De titel en tekst van elk onderdeel van het donatieformulier (zie [Tekst](./text.md))
- De titel en tekst van het retourbericht
- De link naar de algemene voorwaarden en de link naar het privacybeleid
- De aangepaste retour-URL

Op een vertaalde pagina toont het donatieformulier de teksten van de campagne in de taal van die pagina. Teksten die nog niet vertaald zijn, verschijnen in de oorspronkelijke taal. Het bewerkscherm van de campagne toont altijd de oorspronkelijke teksten, zodat je je campagne gewoon kunt blijven bewerken.

## Campagneteksten vertalen

### WPML

Ga naar **WPML → String Translation** en kies het domein **kudos-donations-campaign-ID**, waarbij *ID* het ID van de campagne is, dat naast de naam staat onder **Donaties → Campagnes**. Vertaal elke tekst in je andere talen.

### Polylang

Ga naar **Talen → Vertalingen** en kies de groep **kudos-donations-campaign-ID**, waarbij *ID* het ID van de campagne is, dat naast de naam staat onder **Donaties → Campagnes**. Vul voor elke tekst een vertaling in en sla op.

:::note

Polylang vertaalt op basis van de tekst zelf, dus dezelfde tekst in verschillende campagnes deelt één vertaling. Vertaal je bijvoorbeeld *Support us!* één keer, dan is die vertaald in elke campagne die deze tekst gebruikt.

:::

## Het formulier op vertaalde pagina's plaatsen

Gebruik **dezelfde campagne** op elke vertaling van een pagina: kies dezelfde campagne in het blok, of houd dezelfde `campaign_id` in de shortcode. Maak geen aparte campagne per taal, want dan worden de donaties en het doel over die campagnes verdeeld.

### Knoptekst

Laat je de knoptekst leeg, dan toont de knop *Doneer nu* in de taal van de pagina. Hiervoor worden de vertalingen van Kudos Donations zelf gebruikt, van [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/kudos-donations/). Dit werkt dus in elke taal waarin Kudos Donations vertaald is.

Vul je een eigen knoptekst in, vertaal die dan net als de rest van de pagina:

- **WPML:** de knoptekst verschijnt als te vertalen tekst in de vertaaleditor van WPML, samen met de rest van de pagina.
- **Polylang:** elke taal heeft een eigen kopie van de pagina. Bewerk de vertaalde pagina en wijzig de knoptekst in het blok of de shortcode.

## E-mails en ontvangstbewijzen

E-mails met ontvangstbewijzen en pdf-ontvangstbewijzen worden verstuurd in de taal van de pagina waarop de donateur heeft gedoneerd. Dit geldt voor elke website, niet alleen voor meertalige, zolang Kudos Donations in die taal vertaald is.
