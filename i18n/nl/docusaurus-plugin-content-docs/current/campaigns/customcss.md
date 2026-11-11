---
sidebar_position: 5
---

# Aangepaste CSS

Vooral bedoeld voor gevorderde gebruikers: hier pas je de Cascading Style Sheets (CSS) van de huidige campagne aan.

---

![Aangepaste CSS](../../../../../static/img/nl/campaign-customcss.png)

:::info

Let op: deze aanpassingen gelden alleen voor Kudos Donations en de huidige campagne.

:::

Een paar voorbeelden van aanpassingen:

```css title=""
/* Wijzig het lettertype van de titels in alle onderdelen. */
h2.title {
    font-family: "Times New Roman",serif;
}

/* Wijzig het lettertype van de titel alleen in het overzicht. */
.section-summary h2.title {
    font-family: "Droid Sans", serif;
}

/* Wijzig de kleur van de tekst */
.body {
    color: #205d3b;
}

/* Maak de knoppen in het formulier vierkant */
form .button {
    border-radius: 0;
}

/* Maak alle invoervelden vierkant (niet afgerond) */
.field .control,
.field .control span {
    border-radius: 0;
}
```
