---
sidebar_position: 2
---

# Filters

---

:::info

De filters `kudos_payment_description` en `kudos_frequency_options` bestaan niet meer. Betalingen worden nu omschreven met de naam van de campagne (Mollie-abonnementen voegen hun referentie toe, bijv. "Save the Whales (ksu_202612)"), en de frequentie-opties voor terugkerende donaties zijn een instelling per campagne, die [Kudos Donations Plus](/docs/plus/recurring-options) toevoegt.

:::

### kudos_receipt_attachment

Wordt gebruikt om bijlagen toe te voegen of te wijzigen in ontvangstbewijs-e-mails.

```php title="functions.php"
function kudos_filter_attachments( array $attachments, int $transaction_id ) {
    $attachments[] = '/pad/naar/bijlage.pdf';
    return $attachments;
}
add_filter( 'kudos_receipt_attachment', 'kudos_filter_attachments', 10, 2 );
```

### kudos_invoice_company_name

Wijzigt de bedrijfs-/websitenaam die wordt weergegeven in de voettekst van de factuur en het e-mailontvangstbewijs. Standaard is dit `get_bloginfo( 'name' )`.

```php title="functions.php"
function kudos_filter_company_name( string $name ) {
    return 'Mijn Goede Doel';
}
add_filter( 'kudos_invoice_company_name', 'kudos_filter_company_name' );
```

### kudos_company_logo

Wijzigt het logo op ontvangstbewijs-e-mails en pdf-ontvangstbewijzen. Krijgt de URL van het huidige logo en moet de URL van de afbeelding teruggeven die gebruikt moet worden. ([Kudos Donations Plus](/docs/plus/branding) gebruikt deze filter voor de instelling voor een eigen logo.)

```php title="functions.php"
function kudos_filter_logo( string $logo ) {
    return 'https://example.org/wp-content/uploads/logo.png';
}
add_filter( 'kudos_company_logo', 'kudos_filter_logo' );
```

### kudos_cancel_subscription_url

Wijzigt de pagina waar de link **abonnement opzeggen** in het ontvangstbewijs van een terugkerende donatie naartoe verwijst. Standaard is dit je homepage; de parameters van de link worden toegevoegd aan de URL die je teruggeeft.

```php title="functions.php"
function kudos_filter_cancel_url( string $url ) {
    return home_url( '/mijn-donatie/' );
}
add_filter( 'kudos_cancel_subscription_url', 'kudos_filter_cancel_url' );
```

### kudos_rest_fields_$\{entity}

Wijzigt of voegt velden toe aan de REST API-antwoorden voor campagnes, transacties, donateurs en abonnementen. `$entity` is `campaign`, `transaction`, `donor` of `subscription`. Krijgt de voorbereide velden als array en het entiteit-object.

```php title="functions.php"
function kudos_filter_transaction_fields( array $fields, $transaction ) {
    $fields['my_field'] = 'Mijn waarde';
    return $fields;
}
add_filter( 'kudos_rest_fields_transaction', 'kudos_filter_transaction_fields', 10, 2 );
```
