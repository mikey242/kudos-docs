---
sidebar_position: 2
---

# Acties

---

### kudos_donations_upgraded

Wordt geactiveerd wanneer de plugin wordt bijgewerkt.

```php title="functions.php"
function kudos_on_upgrade( string $plugin ) {
    // Je eigen code hier.
}
add_action( 'kudos_donations_upgraded', 'kudos_on_upgrade' );
```

### kudos_submit_payment

Deze actie wordt uitgevoerd direct nadat een betaling is ingediend. Hiermee krijg je toegang tot de ingediende formuliergegevens.

```php title="functions.php"
function kudos_on_payment_submit( array $args ) {
    // Je eigen code hier.
}
add_action( 'kudos_submit_payment', 'kudos_on_payment_submit' );
```

### kudos_mailer_send

Deze actie wordt geactiveerd telkens wanneer de plugin een e-mail verstuurt.

```php title="functions.php"
function kudos_on_email_send( string $to, string $subject, string $body, array $attachment ) {
    // Je eigen code hier.
}
add_action( 'kudos_mailer_send', 'kudos_on_email_send', 10, 4 );
```

### kudos_$\{vendor_name}_webhook_requested

Wordt geactiveerd wanneer de webhook van een betaalprovider wordt aangeroepen. `$vendor_name` is de slug van de provider: `mollie` of `stripe`. Geeft toegang tot het WP_REST_Request-object.

```php title="functions.php"
function kudos_on_webhook_request( \WP_REST_Request $request ) {
    // Je eigen code hier.
}
add_action( 'kudos_mollie_webhook_requested', 'kudos_on_webhook_request' );
```

### kudos_transaction_$\{payment_status}

Wordt geactiveerd wanneer de betaalstatus van een transactie verandert naar de opgegeven status. `$payment_status` is de nieuwe status, zoals `paid`, `failed`, `cancelled` of `expired`; het voorbeeld hieronder reageert op `paid`. De tweede parameter is de slug van de betaalprovider (`mollie` of `stripe`).

```php title="functions.php"
function kudos_on_transaction_paid( int $transaction_id, string $vendor ) {
    // Je eigen code hier.
}
add_action( 'kudos_transaction_paid', 'kudos_on_transaction_paid', 10, 2 );
```

### kudos_transaction_refunded

Wordt geactiveerd wanneer de betaalprovider meldt dat een transactie is terugbetaald. De tweede parameter is de slug van de betaalprovider.

```php title="functions.php"
function kudos_on_transaction_refunded( int $transaction_id, string $vendor ) {
    // Je eigen code hier.
}
add_action( 'kudos_transaction_refunded', 'kudos_on_transaction_refunded', 10, 2 );
```

### kudos_subscription_created

Wordt geactiveerd wanneer de eerste terugkerende betaling van een donateur is geslaagd en het abonnement is aangemaakt.

```php title="functions.php"
function kudos_on_subscription_created( int $subscription_id, ?int $donor_id ) {
    // Je eigen code hier.
}
add_action( 'kudos_subscription_created', 'kudos_on_subscription_created', 10, 2 );
```

### kudos_subscription_cancelled

Wordt geactiveerd wanneer een abonnement wordt opgezegd: door de donateur (via de link in het ontvangstbewijs), door jou in de beheeromgeving, of bij de betaalprovider.

```php title="functions.php"
function kudos_on_subscription_cancelled( int $subscription_id, ?int $donor_id ) {
    // Je eigen code hier.
}
add_action( 'kudos_subscription_cancelled', 'kudos_on_subscription_cancelled', 10, 2 );
```

### kudos_$\{entity}_saved

Wordt geactiveerd nadat een campagne, transactie, donateur of abonnement is aangemaakt of bijgewerkt. `$entity` is `campaign`, `transaction`, `donor` of `subscription`. Geeft toegang tot het ID van het opgeslagen item.

```php title="functions.php"
function kudos_on_campaign_saved( int $campaign_id ) {
    // Je eigen code hier.
}
add_action( 'kudos_campaign_saved', 'kudos_on_campaign_saved' );
```

### kudos_$\{entity}_deleted

Wordt geactiveerd nadat een campagne, transactie, donateur of abonnement is verwijderd. `$entity` is `campaign`, `transaction`, `donor` of `subscription`. Geeft toegang tot het ID van het verwijderde item.

```php title="functions.php"
function kudos_on_campaign_deleted( int $campaign_id ) {
    // Je eigen code hier.
}
add_action( 'kudos_campaign_deleted', 'kudos_on_campaign_deleted' );
```

## Alleen voor gevorderd gebruik

:::warning

Deze acties zijn niet bedoeld voor extern gebruik en worden momenteel niet ondersteund.

:::

### kudos_container_ready

Deze actie wordt geactiveerd wanneer de container klaar is.

### kudos_donations_loaded

Deze actie wordt geactiveerd wanneer alle services klaar zijn.

### kudos_donations_activated

Deze actie wordt geactiveerd wanneer de plugin wordt geactiveerd.

### kudos_donations_deactivated

Deze actie wordt geactiveerd wanneer de plugin wordt gedeactiveerd.

### kudos_licence_activated

Deze actie wordt geactiveerd wanneer een licentiesleutel voor Kudos Donations Plus is geactiveerd.

### kudos_clear_all_cache

Deze actie wordt geactiveerd wanneer de caches van de plugin worden gewist met de knop **Clear all cache** op de debugpagina van Kudos.
