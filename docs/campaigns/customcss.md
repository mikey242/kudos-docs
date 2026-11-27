---
sidebar_position: 5
---

# Custom CSS

Mainly for advanced users, this section allows you to customise the Cascading Style Sheets (CSS) used for the current campaign.

---

![Custom CSS](../../static/img/en/campaign-customcss.png)

:::info

Remember: These customisations will only apply to Kudos Donations and the current campaign.

:::

Here are a few examples of some customizations you can make:

```css title=""
/* Change the title font in all steps. */
h2.title {
    font-family: "Times New Roman", serif;
}

/* Change the background of the summary in the last step. */
.kudos_summary {
    background: #fff7e0;
}

/* Change the colour of the text under the titles. */
.body {
    color: #205d3b;
}

/* Make the Back, Next and Submit buttons square. */
#form-buttons button {
    border-radius: 0;
}

/* Make the input fields, amount buttons and checkboxes square (not rounded). */
.field .control {
    border-radius: 0;
}
```