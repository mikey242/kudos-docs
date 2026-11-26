---
sidebar_position: 3
---

# Payment Provider

Once you have [installed](./install.md) and activated Kudos Donations, the next step is to connect a payment provider. Kudos Donations works with **Mollie** and **Stripe**. Donations go straight to your own account with the provider; Kudos Donations adds no fees of its own.

---

## Getting started

Visit the **Donations** menu in the WordPress admin. A banner at the top guides you through the setup steps:

1. **Choose a payment provider** - pick Mollie or Stripe.
2. **Connect Mollie** (or **Connect Stripe**) - add a test API key to try everything out before going live.
3. **Add to your site** - place the donation form on a page, see [Your first campaign](./first-campaign.md). This step completes once the form appears on your site.
4. **Go live** - make a test donation to check that everything works, then add your live API key once your account is verified and switch to live mode.

New installations come with a ready-to-use campaign, so you can add the form to your site and try a test donation straight away.

Clicking a step takes you to the right place in the settings. You can also find all payment settings under **Donations > Settings > Payment**.

:::tip

You can switch to a different provider at any time with **Change provider**. Donations and subscriptions made with the previous provider keep being processed, as long as its API key stays configured.

:::

## Test and live mode

New installations start in **Test** mode, under **API Mode** in the payment settings. Test payments use your provider's test environment, so no real money changes hands. Try a donation from your website to check that everything works, then switch the mode to **Live** to start receiving real donations.

## Mollie

:::tip

You can get your Mollie API keys by visiting [this page](https://my.mollie.com/dashboard/developers/api-keys).

:::

Under **API Keys**, enter your Mollie **test** key (starting with `test_`) and **live** key (starting with `live_`). Once a key is saved, the **Available payment methods** panel shows the payment methods enabled on your Mollie account. If you change the payment methods in your Mollie dashboard, click **Refresh Payment Methods** to update the list.

![Mollie Settings Tab](../../static/img/en/mollie-tab-completed.png)

Mollie is available to registered businesses and organisations.

### Recurring payments {/* #recurring-payments */}

If you want to enable subscription payments you will need to activate one of the following payment methods in your Mollie account:

- SEPA Direct Debit
- Credit card
- PayPal

:::info

For more information about recurring payments with Mollie please visit [this page](https://help.mollie.com/hc/en-us/articles/214558045-What-are-the-conditions-for-the-use-of-Recurring-).

:::

## Stripe

:::tip

You can find your Stripe API keys in the [Stripe Dashboard](https://dashboard.stripe.com/apikeys).

:::

Under **API Keys**, enter your Stripe **test** and **live** secret keys (starting with `sk_test_` and `sk_live_`). A restricted key (`rk_test_` or `rk_live_`) also works. The **Payment methods** panel shows the methods available to your donors; you can manage them in your Stripe Dashboard.

Stripe is also available to individuals and sole traders in [supported countries](https://stripe.com/global).

### Webhook

Stripe tells Kudos Donations about completed payments and subscription changes through a webhook. When you save your API key, Kudos Donations registers this webhook with Stripe automatically, so normally there is nothing to do.

If your key is not allowed to create webhooks (for example a restricted key), Kudos Donations shows a notice and a **Webhook** panel in the payment settings. In that case:

1. Copy the webhook URL shown in the panel.
2. In your [Stripe Dashboard](https://dashboard.stripe.com/webhooks), add it as a webhook endpoint, in the same mode (live, or the sandbox or test mode) as the key you entered.
3. Copy the endpoint's **signing secret** from the Stripe Dashboard and paste it into the **Signing secret** field.

The endpoint needs these events: `checkout.session.completed`, `checkout.session.expired`, `checkout.session.async_payment_succeeded`, `checkout.session.async_payment_failed`, `invoice.payment_succeeded` and `customer.subscription.deleted`.

:::note

Test and live mode each need their own webhook endpoint and signing secret: a test secret will not verify live payments, and the other way round.

:::

### Recurring payments {/* #recurring-payments-stripe */}

With Stripe, recurring payments are available on all accounts.

## Next step

Once your provider is connected, [add the donation form to your site](./first-campaign.md).
