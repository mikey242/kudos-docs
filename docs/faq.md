---
sidebar_position: 5.5
---

# FAQ and troubleshooting

---

## General

### Is Kudos Donations free?

Yes, Kudos Donations is free and open source. [Kudos Donations Plus](/docs/plus) is an optional paid add-on with extra features.

### Does Kudos Donations take a commission from my donations?

No. Donations go straight to your own Mollie or Stripe account, and Kudos Donations adds no fees of its own. You only pay your payment provider's transaction fees; see [Mollie pricing](https://www.mollie.com/pricing) and [Stripe pricing](https://stripe.com/pricing).

### Which payment providers and methods are supported?

Mollie and Stripe. The payment methods available to your donors depend on your provider and on the methods enabled on your account. See [Payment Provider](/docs/installation/payment-provider).

### Can I use Kudos Donations in my country?

You can use Kudos Donations in any country supported by your payment provider. See the countries supported by [Mollie](https://help.mollie.com/hc/en-us/articles/115002116105-Can-I-use-Mollies-services-in-my-country-) and [Stripe](https://stripe.com/global).

### Does Kudos Donations work on multilingual sites?

Yes, with WPML or Polylang. One campaign works in every language, so donations and the goal stay together, and its text can be translated. See [Multilingual sites](/docs/campaigns/translating).

## Troubleshooting

### The donation form doesn't appear on my page

Log in as an administrator and visit the page: instead of the form, Kudos Donations then shows what is missing, for example **No payment vendor configured** or **Mollie not connected**. Visitors see nothing in that case.

- Check that your [payment provider](/docs/installation/payment-provider) is connected and that the block or shortcode has a campaign selected.
- If the form still doesn't work, for example because a page builder or theme adds it in an unusual way, turn on **Always load assets** under [Advanced settings](/docs/settings/advanced).

### The form only appears after scrolling or clicking, or not at all

This usually comes from a performance plugin that delays or combines JavaScript, such as WP Rocket, LiteSpeed Cache or Autoptimize. The donation form is built by JavaScript, so it can only appear once that has run.

Exclude Kudos Donations and the WordPress scripts it uses from these options by adding these two lines to the plugin's exclusion list:

```
kudos
/wp-includes/js/dist/
```

- **WP Rocket:** *File Optimization → Delay JavaScript execution → Excluded JavaScript Files*. If the form still loads late, also add them under *Load JavaScript deferred → Excluded JavaScript Files*.
- **LiteSpeed Cache:** *Page Optimization → JS Settings*. Add them to *JS Deferred / Delayed Excludes*, and to *JS Excludes* if *JS Combine* is on.
- **Autoptimize:** *JS, CSS & HTML → Exclude scripts from Autoptimize*.

Clear the plugin's cache afterwards and check the page in a private window.

### The form looks unstyled or broken

The form's stylesheet couldn't be loaded, so the form shows without its styling. Common causes are a cache or CDN serving an outdated page after an update, or a security or optimisation plugin blocking the file.

- Clear your caching plugin's cache and any CDN cache, then reload the page.
- In your browser's developer console, look for an error starting with **Kudos Donations: failed to load**. It shows which file couldn't be loaded.
- If a plugin combines or moves CSS files, exclude `kudos` from that option.

### Recurring donations are not available

Your payment provider needs to support recurring payments on your account. With Mollie this requires SEPA Direct Debit, credit card or PayPal to be enabled; with Stripe it is available on all accounts. See [Recurring payments](/docs/installation/payment-provider#recurring-payments).

If you changed your Mollie account after connecting it, click **Refresh Payment Methods** under **Donations → Settings → Payment**.

### A donation stays "Open" although it was paid

Your payment provider tells Kudos Donations about completed payments by calling your website (a webhook). If your website can't be reached from the internet, for example a local or password-protected test site, those calls don't arrive. Kudos Donations then checks the payment again itself after about ten minutes.

With Stripe, also check that the webhook is set up; see [Stripe webhook](/docs/installation/payment-provider#webhook).

### Donors don't receive a receipt

- Check that **Send email receipts** is enabled under [Email settings](/docs/settings/email), and that your campaign asks for the donor's email address.
- Use **Test email** on the same page to check that emails arrive.
- If emails from your website end up in spam or don't arrive at all, set up **custom SMTP settings** on the same page.

### How can a donor cancel their recurring donation?

Receipts for recurring donations contain a link the donor can use to cancel. You can also cancel a subscription yourself under [Subscriptions](/docs/donations/subscriptions).
