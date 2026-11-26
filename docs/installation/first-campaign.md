---
sidebar_position: 4
---

# Your first campaign

Before you can start receiving donations you will need to create a campaign. Campaigns provide a way of organising your donations into specific projects or goals. Each campaign can be heavily customised to suit your requirements, however in this quick guide we will leave most things as their default setting. For many people, one campaign may be enough, however if you would like a way to split your donations into groups then multiple campaigns can make this much easier.

New installations already come with a ready-to-use campaign. You can use that one and skip straight to [placing the form on your website](#placing-the-form-on-your-website), or create your own as described below.

---

## Creating a campaign

To create your first campaign you will need to visit the **Campaigns** page located at **Donations > Campaigns**. It lists your campaigns, starting with the one created when you installed Kudos Donations:

![Campaigns Page](../../static/img/en/campaigns-list.png)

From this page click on the **New campaign** button in the header at the top right. This will create a new campaign with all the **default** settings. For now, all we are going to do is give it a unique name under the **Campaign name** option. As soon as you change something, a bar saying **Unsaved changes** appears at the bottom of the screen; click its **Save** button to save the campaign (or **Discard** to undo your changes).

![New Campaign Page](../../static/img/en/new-campaign.png)

## Placing the form on your website

In order to place the Kudos Donations form on your website you have two main options:

- **Shortcode** - older method and therefore better support on older websites/themes
- **Block** (recommended) - newer but requires theme support

Chose one of the two methods for now (if unsure follow the shortcode instructions). Regardless of which method you use, the same features are available on both.

### Shortcode

Shortcodes are the older method but have more support on older websites and themes. Shortcodes look like this:

``[kudos campaign_id=3]``

These can be placed anywhere on your posts and pages and will be converted to a Kudos Donations form for your visitors.

The following attributes are available:

| Attribute | Default | Description |
|-----------|---------|-------------|
| `campaign_id` | _(none)_ | The ID of the campaign to use |
| `button_label` | `Donate now` | The text shown on the donate button. When left out, *Donate now* is shown in the page's language |
| `type` | `button` | Display as a `button` or inline `form` |
| `alignment` | `left` | Horizontal alignment: `left`, `center`, or `right` |

Rather than typing out the shortcode manually, you can click on the **Shortcode** button at the top of your campaign. This will open a pop-up where you can configure the shortcode. Let's leave everything as default for now and just click the **Copy shortcode** button at the bottom of the pop-up.

![Shortcode Modal](../../static/img/en/copy-shortcode-modal.png)

Now go to the Pages/Posts menu and edit the desired page. Then place the cursor in the editor where you would like to place the Kudos Donations form and paste the shortcode. Now save the page and your donate button should be visible when you visit it.

### Blocks

Blocks are the newer way of adding custom content to your posts/pages/widget area etc. If you have access to the [WordPress Block Editor](https://wordpress.org/documentation/article/wordpress-block-editor/) on your website then you can use Blocks.

To get started, go to the Pages/Posts menu and edit the desired page. Then place the cursor in the editor where you would like to place the Kudos Donations form. Click on the **➕** icon that appears, search for **Kudos** and select the **Donation Form** block.

![Block Picker Dialogue](../../static/img/en/block-editor-choose-kudos.png)

Now choose the campaign you just created on the sidebar on the right hand side. You can also set the button label, display type (button or inline form), and alignment from the block settings panel. Leave the button label empty to show *Donate now* in the page's language. That's it — click save and your donate button will appear on the page.

## Next step

That was a quick overview of getting up and running with your first campaigns, however you will probably want to customize certain aspects of your campaign from the defaults.