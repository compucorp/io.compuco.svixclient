# CiviCRM Svix Client

A CiviCRM extension that provides a Svix webhook client for payment extensions (Stripe, GoCardless) and other integrations (Impact Stack) to register webhook destinations without credentials in environment variables.

Two delivery models are supported:

| Model | Source | Routing | Used by |
|-------|--------|---------|---------|
| **Shared source** | One Svix source shared by multiple sites | A JavaScript transformation filters on a routing key, so a site only processes its own events | Payment processors (Stripe Connect, GoCardless) |
| **Dedicated source** | One Svix source per site | None - the source delivers to exactly one destination | Other integrations (Impact Stack) |

Every destination row records which integration it belongs to in its `type` column (`Stripe Connect`, `GoCardless`, `Impact Stack`, ...). `payment_processor_id` is only populated for the payment processor model.

This is an [extension for CiviCRM](https://docs.civicrm.org/sysadmin/en/latest/customize/extensions/), licensed under [AGPL-3.0](LICENSE.txt).

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SVIX INGEST ARCHITECTURE                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│  YOUR PLATFORM ACCOUNTS                                                     │
│  ══════════════════════                                                     │
│                                                                             │
│  ┌─────────────────────────────┐    ┌─────────────────────────────┐        │
│  │ GoCardless Platform Account │    │ Stripe Connect Platform     │        │
│  │                             │    │                             │        │
│  │ Webhook URL:                │    │ Webhook URL:                │        │
│  │ ingest.svix.com/src_gc_xxx  │    │ ingest.svix.com/src_stripe  │        │
│  │                             │    │                             │        │
│  │ 100+ connected orgs         │    │ 100+ connected accounts     │        │
│  └──────────────┬──────────────┘    └──────────────┬──────────────┘        │
│                 │                                   │                       │
│                 └─────────────────┬─────────────────┘                       │
│                                   │                                         │
│                                   ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                     SVIX INGEST (Cloud)                              │   │
│  │                                                                      │   │
│  │  Sources (Webhook Entry Points):                                     │   │
│  │  ┌───────────────────────┐    ┌───────────────────────┐             │   │
│  │  │ GoCardless Source     │    │ Stripe Source         │             │   │
│  │  │ ID: src_gc_xxx        │    │ ID: src_stripe_xxx    │             │   │
│  │  │ Verify: HMAC-SHA256   │    │ Verify: Stripe-Sig    │             │   │
│  │  └───────────────────────┘    └───────────────────────┘             │   │
│  │                                                                      │   │
│  │  Destinations (created by CiviCRM during OAuth):                     │   │
│  │  ┌────────────────────────────────────────────────────────────────┐ │   │
│  │  │ dest_001: site1.org + filter(org==OR001)                       │ │   │
│  │  │ dest_002: site1.org + filter(acct==acct_001)                   │ │   │
│  │  │ dest_003: site2.org + filter(org==OR002)                       │ │   │
│  │  │ dest_004: site2.org + filter(acct==acct_002)                   │ │   │
│  │  │ ...100+ destinations                                           │ │   │
│  │  └────────────────────────────────────────────────────────────────┘ │   │
│  │                                                                      │   │
│  │  Features:                                                           │   │
│  │  • Signature verification (Stripe native, HMAC for GoCardless)      │   │
│  │  • JavaScript filtering/transformation                               │   │
│  │  • Automatic retry (exponential backoff)                            │   │
│  │  • Dead letter queue                                                 │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                   │                                         │
│                                   ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                      CIVICRM SITES (100+)                            │   │
│  │  Each site registers itself in Svix during OAuth callback            │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Requirements

- CiviCRM 6.4+
- PHP 8.1+
- Svix PHP SDK (for webhook signature verification)

## Installation

1. Install the extension in your CiviCRM extensions directory
2. Run `composer install` in the extension directory
3. Enable the extension via CiviCRM UI or CLI:
   ```bash
   cv ext:enable io.compuco.svixclient
   ```

## Configuration

### Settings

All Svix configuration is stored in `civicrm.settings.php` (not in the database). Add the following to your settings file:

```php
// Svix webhook routing settings
// Server URL - use EU server for EU accounts (API keys ending in .eu)
$civicrm_setting['Svix']['svix_server_url'] = 'https://api.eu.svix.com';  // or https://api.svix.com for US

// Svix API key (test or live)
$civicrm_setting['Svix']['svix_api_key'] = 'sk_your_svix_api_key';

// Source IDs (one per payment provider, shared across all sites)
$civicrm_setting['Svix']['svix_source_stripe_connect'] = 'src_stripe_xxx';
$civicrm_setting['Svix']['svix_source_gocardless'] = 'src_gocardless_xxx';

// Source IDs for integrations with a dedicated source (unique per site)
$civicrm_setting['Svix']['svix_source_impact_stack'] = 'src_impact_stack_xxx';
```

| Setting | Description |
|---------|-------------|
| `svix_server_url` | Svix API server URL. Use `https://api.eu.svix.com` for EU accounts, `https://api.svix.com` for US (default) |
| `svix_api_key` | Your Svix API key. Can also be set via `SVIX_API_KEY` environment variable |
| `svix_source_stripe_connect` | Svix source ID for Stripe Connect webhooks |
| `svix_source_gocardless` | Svix source ID for GoCardless webhooks |
| `svix_source_impact_stack` | Svix source ID for Impact Stack webhooks. Unlike the payment processor sources this is **unique per site** |

**Important:** The signing secret for webhook verification is stored per-destination in the database (fetched automatically from Svix API when creating destinations).

### One-Time Setup (Platform Admin)

1. Create Sources in Svix Dashboard:
   - Create a Stripe source → get `src_stripe_xxx`
   - Create a GoCardless source → get `src_gocardless_xxx`

2. Configure webhook URLs in provider dashboards:
   - Stripe: Point Connect webhook to the Stripe Source URL
   - GoCardless: Point webhook to the GoCardless Source URL

3. Store source IDs in CiviCRM settings

## Usage

### Using the Middleware (Recommended)

The `SvixWebhookMiddleware` service provides a high-level API for payment processors.

#### Registering a Destination

```php
// In your payment extension (e.g., Stripe OAuth callback)
$middleware = \Civi::service('svix.webhook_middleware');

// Check if Svix is configured
if (!$middleware->isConfigured()) {
    throw new \Exception('Svix is not configured');
}

// Register destination - handles everything automatically
$destinationId = $middleware->registerDestination(
    'Stripe Connect',           // Processor type (must match SvixProcessorConfig enum)
    $paymentProcessorId,        // CiviCRM payment processor ID
    'acct_xxx',                 // Routing value (Stripe account ID)
    $contactId                  // Optional: contact who created this (defaults to logged-in user)
);
```

#### Deleting a Destination

```php
$middleware = \Civi::service('svix.webhook_middleware');

// Deletes from both Svix and database
$middleware->deleteDestination($paymentProcessorId);
```

#### Verifying Webhooks

```php
$middleware = \Civi::service('svix.webhook_middleware');

// Check if this is a Svix-forwarded webhook
if ($middleware->isSvixRequest()) {
    $result = $middleware->verify($payload, 'Stripe Connect');

    if (!$result['valid']) {
        throw new \Exception($result['error']);
    }

    // Process the webhook...
}
```

#### Registering a Destination for a Dedicated-Source Integration

Integrations that have their own Svix source per site do not need a routing
key, so they use `registerIntegrationDestination()` instead:

```php
$middleware = \Civi::service('svix.webhook_middleware');

// Confirm the API key and the integration's source ID are both configured
$status = $middleware->getIntegrationConfigurationStatus('Impact Stack');
if (!$status['enabled']) {
    throw new \Exception($status['message']);
}

// No routing value, no transformation - the source delivers here only
$destinationId = $middleware->registerIntegrationDestination(
    'Impact Stack',   // Integration name (must match SvixIntegrationConfig enum)
    $contactId        // Optional: contact who created this
);

// Look-ups and teardown are by type
$middleware->isEnabledForType('Impact Stack');
$middleware->getSecretForType('Impact Stack');
$middleware->getIngestUrlForType('Impact Stack');
$middleware->deleteDestinationForType('Impact Stack');

// Verification uses the type instead of a processor type
$result = $middleware->verifyForType($payload, 'Impact Stack');
```

#### Checking Configuration Status

```php
$middleware = \Civi::service('svix.webhook_middleware');

// Simple check
if ($middleware->isConfigured()) {
    // Svix API key is configured
}

// Detailed status (useful for admin UI)
$status = $middleware->getConfigurationStatus();
// Returns: ['configured' => bool, 'message' => string]

// Check if enabled for specific processor
if ($middleware->isEnabledForProcessorType('Stripe Connect')) {
    // A Svix destination exists for this processor type
}
```

### Using the Low-Level Client

For advanced use cases, you can use the `CRM_Svixclient_Client` directly:

```php
// Create destination manually
$client = new CRM_Svixclient_Client();
$filter = CRM_Svixclient_Client::buildRoutingFilter('account', 'acct_xxx');

$destination = $client->createDestination(
    sourceId: $sourceId,
    url: 'https://mysite.org/civicrm/stripe/webhook',
    description: 'MySite Stripe Webhooks'
);

$client->setTransformation($sourceId, $destination['id'], $filter);
$signingSecret = $client->getDestinationSecret($sourceId, $destination['id']);

// Verify webhook directly
CRM_Svixclient_Client::verifyWebhook($payload, $headers, $secret);
```

## Building Routing Filters

This extension uses the **Strategy Pattern** for building JavaScript filter functions that route webhooks to the correct destination.

### Architecture

```
FilterStrategyInterface (contract)
         ↑
    implements
         │
SimpleFieldFilter (concrete strategy)
         │
    used by
         ↓
Client::buildFilter() / Client::buildRoutingFilter()
```

### Basic Usage (Convenience Method)

For simple field matching, use the static convenience method:

```php
// Stripe: match by 'account' field
$filter = CRM_Svixclient_Client::buildRoutingFilter('account', 'acct_xxx');

// GoCardless: match by 'organisation_id' field
$filter = CRM_Svixclient_Client::buildRoutingFilter('organisation_id', 'OR000123');

// Nested field paths are supported
$filter = CRM_Svixclient_Client::buildRoutingFilter('links.organisation', 'OR000123');
```

### Strategy Pattern Usage (Extensible)

For more control or custom filters, use the Strategy Pattern directly:

```php
use Civi\Svixclient\Filter\SimpleFieldFilter;

// Create a filter strategy
$filter = new SimpleFieldFilter('account', 'acct_xxx');

// Build the JavaScript using the Client
$js = CRM_Svixclient_Client::buildFilter($filter);
```

### Generated JavaScript

Both methods generate a JavaScript filter function like:

```javascript
function handler(input) {
    if (input.account !== 'acct_xxx') return null;
    return { payload: input };
}
```

### Custom Filter Strategies

For complex filtering logic, implement `FilterStrategyInterface`:

```php
use Civi\Svixclient\Filter\FilterStrategyInterface;

class GoCardlessEventsFilter implements FilterStrategyInterface {

    private string $organisationId;

    public function __construct(string $organisationId) {
        $this->organisationId = $organisationId;
    }

    public function build(): string {
        $escaped = json_encode($this->organisationId);
        $escaped = substr($escaped, 1, -1); // Remove quotes

        return <<<JS
function handler(input) {
    const isForThisOrg = input.events?.some(
        event => event.links?.organisation === '{$escaped}'
    );
    if (!isForThisOrg) return null;
    return { payload: input };
}
JS;
    }
}

// Usage
$filter = new GoCardlessEventsFilter('OR000123');
$js = CRM_Svixclient_Client::buildFilter($filter);
$client->setTransformation($sourceId, $destinationId, $js);
```

### Why Strategy Pattern?

This design follows SOLID principles and prevents autoloading issues:

| Benefit | Description |
|---------|-------------|
| **Open/Closed** | Add new filter types without modifying Client |
| **No Inheritance Issues** | Payment extensions use composition, not inheritance |
| **Testable** | Each filter strategy can be unit tested independently |
| **Extensible** | Custom filters for complex webhook structures |

### Filter Script Requirements

The JavaScript filter function must:

1. Be named `handler` and accept an `input` parameter
2. Return `null` to reject the webhook (not for this destination)
3. Return `{ payload: input }` to accept and forward the webhook
4. Handle the specific webhook payload structure of your payment provider

### Security: String Escaping

The `buildRoutingFilter()` method automatically escapes values using `json_encode()` to prevent
JavaScript injection. This handles:

- Single quotes (`'` → `\'`)
- Backslashes (`\` → `\\`)
- Newlines, tabs, and other control characters
- Unicode characters

## API Reference

### Entities

#### SvixDestination

| Field | Type | Description |
|-------|------|-------------|
| id | int | Primary key |
| source_id | string | Svix source ID |
| svix_destination_id | string | Svix destination ID |
| payment_processor_id | int | FK to payment processor (CASCADE delete) |
| created_by | int | FK to Contact who created this destination |
| created_date | timestamp | Creation timestamp |
| signing_secret | string | Webhook signing secret for verification |

### API Actions

```bash
# List destinations
cv api4 SvixDestination.get

# Create destination record
cv api4 SvixDestination.create source_id=src_xxx svix_destination_id=dest_xxx payment_processor_id=1

# Delete destination record
cv api4 SvixDestination.delete +w id=1

# Verify webhook
cv api4 Svix.verifyWebhook payload='{"data":"test"}' headers='{"svix-id":"msg_xxx"}' secret=whsec_xxx
```

## Admin Interface

View configured Svix destinations via the CiviCRM admin menu:

**Administer → Svix Client → Destinations**

This SearchKit-based view displays:
- Destination ID
- Type (the integration the destination belongs to)
- Payment Processor name (blank for integrations that are not payment processors)
- Svix Source ID and Destination ID
- Created by and creation date

Requires "administer CiviCRM" permission.

## Adding New Payment Processors

To add support for a new payment processor:

1. **Add case to SvixProcessorConfig enum** (`Civi/Svixclient/Enum/SvixProcessorConfig.php`):
   ```php
   case NewProcessor = 'New Processor';
   ```

2. **Add match arms** for the new processor:
   - `getRoutingField()` - JSON path to match (e.g., 'account_id')
   - `getSourceIdSetting()` - Setting name (e.g., 'svix_source_new_processor')
   - `getDescriptionTemplate()` - Template with `{value}` placeholder

3. **Add webhook path** in `SvixWebhookMiddleware::getWebhookUrlForProcessor()`:
   ```php
   'New Processor' => 'civicrm/newprocessor/webhook',
   ```

4. **Configure the source ID** in `civicrm.settings.php`:
   ```php
   $civicrm_setting['Svix']['svix_source_new_processor'] = 'src_xxx';
   ```

## Adding New Integrations (Dedicated Source)

To add an integration that has its own Svix source per site:

1. **Add case to SvixIntegrationConfig enum** (`Civi/Svixclient/Enum/SvixIntegrationConfig.php`):
   ```php
   case NewIntegration = 'New Integration';
   ```

2. **Add match arms** for the new integration:
   - `getSourceIdSetting()` - Setting name (e.g., 'svix_source_new_integration')
   - `getWebhookPath()` - CiviCRM path that receives the webhook
   - `getDescriptionTemplate()` - Template with `{value}` placeholder

3. **Configure the source ID** in `civicrm.settings.php` **on each site**:
   ```php
   $civicrm_setting['Svix']['svix_source_new_integration'] = 'src_xxx';
   ```

## Multi-Site Support

This extension supports 100+ CiviCRM sites sharing a single Svix platform account.

| Component | Behavior |
|-----------|----------|
| API Key | Same across all sites (platform credential) |
| Source IDs | Same across all sites (one per provider) |
| Destinations | Unique per site (created during OAuth) |
| Filters | Unique per site (based on connected account/org ID) |
| Webhook URLs | Unique per site |
| DB Records | Each site stores only its own destination(s) |

## Development

### Running Tests

CI runs the PHPUnit suite on every pull request (`.github/workflows/tests.yml`) on CiviCRM 6.4.1 with PHP 8.3 (the `compucorp/php-fpm.civicrm:8.3` image), MySQL 8.0 and PHPUnit 9.

To run it locally you need a CiviCRM site with `cv` on your `PATH`, the extension enabled, and a separate test database set as `$GLOBALS['_CV']['TEST_DB_DSN']` in `civicrm.settings.php`. Then, from the extension directory:

```bash
# Install dev dependencies
composer install

# Run all PHPUnit tests
phpunit9

# Run a specific test
phpunit9 --filter testBuildEscapesSingleQuotes
```

## Build Branches

This extension uses automated build branches that include the `vendor/` folder with all dependencies. This is required for Drupal makefile deployments.

### Branch Naming Pattern

| Source | Build Branch | Purpose |
|--------|--------------|---------|
| `master` | `master-build` | Production deployment |
| `feature-branch` | `feature-branch-build` | Testing before merge |

### How It Works

1. **PR opened/updated** → Creates `{branch-name}-build` for testing
2. **PR merged** → Updates `{base-branch}-build` (e.g., `master-build`)
3. **PR closed** → Deletes `{branch-name}-build` (cleanup)

### Usage in Makefile

```yaml
# Production (use master-build)
io.compuco.svixclient:
  download:
    type: "git"
    url: "git@github.com:compucorp/io.compuco.svixclient.git"
    branch: "master-build"
  destination: "modules/contrib/civicrm/ext"

# Testing a PR (use feature-branch-build)
io.compuco.svixclient:
  download:
    type: "git"
    url: "git@github.com:compucorp/io.compuco.svixclient.git"
    branch: "CIVIMM-454-feature-build"
  destination: "modules/contrib/civicrm/ext"
```

## License

AGPL-3.0
