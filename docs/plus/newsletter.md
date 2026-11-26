---
sidebar_position: 5
---

# Newsletter Integration

The **Newsletter Integration** feature allows donors to opt in to your mailing list while donating, with a checkbox on the donation form.

---

## Overview

When the newsletter option is enabled, the donation form shows an opt-in checkbox. If a donor ticks it, Kudos Donations Plus adds their email address and name to your mailing list.

## Supported providers

- [Brevo](https://www.brevo.com/)
- [EmailOctopus](https://emailoctopus.com/)
- [MailPoet](https://www.mailpoet.com/)
- [Mailchimp](https://mailchimp.com/)
- [MailerLite](https://www.mailerlite.com/)

## Setup

1. Go to **Donations → Settings → ★ Newsletter**.
2. Under **Newsletter provider**, click **Choose a provider**, select your provider and click **Save**. (Later on, use **Change provider** to switch.)
3. Enter your provider's **API Key** in the panel that appears and save your settings. Kudos Donations Plus then loads your lists from the provider.
4. Choose the list that new subscribers are added to (called **Audience**, **List** or **Group**, depending on the provider).
5. Turn on **Enable** under **Newsletter provider** to show the opt-in checkbox on your donation forms.
6. Optionally change the **Checkbox text** and save your settings.

If you add or rename lists at your provider later, click the **Refresh** button next to the list to load them again. Once saved, the API key is shown as saved rather than in full. **Reset** asks for confirmation, then clears the stored API key and the provider's lists, for example to connect a different account.

## Checkbox text

The text shown next to the opt-in checkbox defaults to *"I would like to subscribe to the newsletter"*. You can change this to match your own wording in the **Checkbox text** field.

## Provider-specific configuration

Refer to your provider's documentation for details on where to find your API key.

### Brevo

Requires a **Brevo API key**. Choose the **List** that subscribers are added to; their name is saved as first and last name.

### EmailOctopus

Requires an **EmailOctopus API key**. Choose the **List** that subscribers are added to; their name is saved as first and last name. Optionally set a **Tag** that is added to each new contact (default: `kudos-donations`).

### MailPoet

MailPoet is a WordPress plugin, so no API key is needed: Kudos Donations Plus works with MailPoet directly when it is installed and active on the same site. Choose the **List** that subscribers are added to.

### Mailchimp

Requires a **Mailchimp API key**. Choose the **Audience** that subscribers are added to; their name is saved in the audience's first and last name fields. Optionally set a **Tag** that is added to each new contact (default: `kudos-donations`).

### MailerLite

Requires a **MailerLite API key**. Choose the **Group** that subscribers are added to.

## How subscriptions work

A sign-up is sent to your provider one minute after the donor submits the donation form, using WordPress scheduled actions. This avoids slowing down the payment.

:::note

A sign-up needs an email address. If your campaign does not ask for an email address, or the donor leaves it empty, the opt-in is ignored.

:::
