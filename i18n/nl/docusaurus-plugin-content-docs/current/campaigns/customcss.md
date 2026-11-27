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
/* Wijzig het lettertype van de titels in alle stappen. */
h2.title {
    font-family: "Times New Roman", serif;
}

/* Wijzig de achtergrond van het overzicht in de laatste stap. */
.kudos_summary {
    background: #fff7e0;
}

/* Wijzig de kleur van de tekst onder de titels. */
.body {
    color: #205d3b;
}

/* Maak de knoppen onderaan het formulier vierkant. */
#form-buttons button {
    border-radius: 0;
}

/* Maak de invoervelden, bedragknoppen en selectievakjes vierkant (niet afgerond). */
.field .control {
    border-radius: 0;
}
```
