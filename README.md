# stripe-decline-codes

> Complete database of Stripe decline codes with descriptions and localized messages

[![npm version](https://badge.fury.io/js/stripe-decline-codes.svg)](https://www.npmjs.com/package/stripe-decline-codes)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A lightweight, zero-dependency TypeScript library providing human-readable descriptions and localized user messages for all Stripe payment decline codes.

## Features

- 🎯 **Complete Coverage** - All 50 Stripe decline codes included
- 🌐 **Localization** - Built-in English and Japanese translations
- 📘 **TypeScript Support** - Full type definitions included
- 🪶 **Zero Dependencies** - Lightweight and fast
- 🔄 **Up-to-date** - Based on Stripe API documentation (2026-10-09)
- ✅ **Well Tested** - Comprehensive test coverage
- 🎨 **Message Formatting** - Customizable message templates with variable substitution
- 🔍 **Decline Categorization** - Soft/Hard decline classification based on Stripe guidelines
- ⚡ **Stripe SDK Integration** - Direct error object support for seamless integration

## About This Project

This library is a complete TypeScript rewrite and continuation of the original [`stripe-utils`](https://github.com/megumiteam/stripe-utils) package. The project has been:

- **Renamed** from `stripe-utils` to `stripe-decline-codes` to better reflect its focused scope
- **Rewritten** entirely in modern TypeScript with full type safety
- **Modernized** with current tooling (Vite, Biome, Vitest)
- **Focused** exclusively on Stripe decline code handling (subscription utilities removed)
- **Updated** with the latest Stripe decline codes (2026-10-09)

Credit to the original [stripe-utils project](https://github.com/megumiteam/stripe-utils) for the initial implementation.

## Installation

```bash
npm install stripe-decline-codes
```

## Usage

### Basic Usage

```typescript
import { getDeclineDescription } from 'stripe-decline-codes';

const result = getDeclineDescription('insufficient_funds');

if (result.code) {
  console.log(result.code.description);
  // => "The card has insufficient funds to complete the purchase."

  console.log(result.code.nextUserAction);
  // => "Please try again using an alternative payment method."
}

console.log(result.docVersion);
// => "2026-10-09"
```

### Localized Messages

Get user-facing messages in different languages:

```typescript
import { getDeclineMessage } from 'stripe-decline-codes';

// English (default)
const enMessage = getDeclineMessage('insufficient_funds');
console.log(enMessage);
// => "Please try again using an alternative payment method."

// Japanese
const jaMessage = getDeclineMessage('insufficient_funds', 'ja');
console.log(jaMessage);
// => "別のお支払い方法を使用してもう一度お試しください。"
```

### Validate Decline Codes

```typescript
import { isValidDeclineCode } from 'stripe-decline-codes';

isValidDeclineCode('insufficient_funds'); // => true
isValidDeclineCode('invalid_code'); // => false
```

### Get All Decline Codes

```typescript
import { getAllDeclineCodes } from 'stripe-decline-codes';

const codes = getAllDeclineCodes();
console.log(codes.length); // => 50
console.log(codes);
// => ['approve_with_id', 'call_issuer', 'card_not_supported', ...]
```

### With Stripe SDK

Perfect for error handling in your Stripe integration:

```typescript
import Stripe from 'stripe';
import { getDeclineMessage } from 'stripe-decline-codes';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

try {
  const charge = await stripe.charges.create({
    amount: 2000,
    currency: 'usd',
    source: 'tok_chargeDeclined',
  });
} catch (err) {
  const error = err as Stripe.StripeCardError;
  if (error.type === 'card_error' && error.decline_code) {
    const userMessage = getDeclineMessage(error.decline_code, 'en');
    console.log(userMessage);
    // Display this message to your user
  }
}
```

### Decline Code Categorization

Understand whether a decline is temporary (soft) or permanent (hard):

```typescript
import { getDeclineCategory, isSoftDecline, isHardDecline } from 'stripe-decline-codes';

// Get the category
const category = getDeclineCategory('insufficient_funds');
console.log(category); // => 'SOFT_DECLINE'

// Check if it's a soft decline (temporary, can retry)
if (isSoftDecline('insufficient_funds')) {
  console.log('This is a temporary issue, you can retry the payment');
}

// Check if it's a hard decline (permanent, should not retry)
if (isHardDecline('fraudulent')) {
  console.log('This is a permanent decline, do not retry');
}
```

### Extract Message from Stripe Error

Directly extract user-facing messages from Stripe error objects:

```typescript
import Stripe from 'stripe';
import { getMessageFromStripeError, isHardDecline } from 'stripe-decline-codes';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

try {
  const charge = await stripe.charges.create({
    amount: 2000,
    currency: 'usd',
    source: 'tok_chargeDeclined',
  });
} catch (err) {
  const error = err as Stripe.StripeCardError;
  if (error.type === 'card_error' && error.decline_code) {
    // Get localized message directly from error object
    const userMessage = getMessageFromStripeError(error, 'ja');

    // Check if retry is recommended
    if (isHardDecline(error.decline_code)) {
      // Ask for a different payment method
      console.log('Please use a different card');
    } else {
      // Retry is possible
      console.log('You may retry this payment');
    }
  }
}
```

### Typed Error Narrowing

Narrow an unknown caught error to one carrying a known `DeclineCode`:

```typescript
import { isStripeDeclineError, getDeclineCodeFromError, isSoftDecline } from 'stripe-decline-codes';

try {
  const charge = await stripe.charges.create({ ... });
} catch (err) {
  // Type guard — inside this block err.decline_code is typed as DeclineCode
  if (isStripeDeclineError(err)) {
    console.log(err.decline_code); // DeclineCode (not just string)
  }

  // Or extract the validated code directly from any caught value
  const code = getDeclineCodeFromError(err); // DeclineCode | undefined
  if (code && isSoftDecline(code)) {
    // safe to retry
  }
}
```

The narrowing assumes the `stripe-node` >= 18 error shape, where
`StripeCardError.decline_code` is a required `string`. Errors from
`stripe-node` <= 17 or plain objects fall back to the same runtime check, so
they work identically — only `decline_code` may be absent.

## API Reference

### Core Functions

#### `getDeclineDescription(declineCode?: string): DeclineCodeResult`

Returns detailed information about a decline code.

**Returns:**
```typescript
{
  docVersion: string;
  code: DeclineCodeInfo | undefined;
}
```

#### `getDeclineMessage(declineCode: string, locale?: Locale): string | undefined`

Returns a localized user-facing message for a decline code.

**Parameters:**
- `declineCode` - The Stripe decline code
- `locale` - The locale to use (`'en'` or `'ja'`, default: `'en'`)

#### `getAllDeclineCodes(): DeclineCode[]`

Returns an array of all supported decline code strings.

#### `isValidDeclineCode(code: string): code is DeclineCode`

Type guard to check if a string is a valid decline code.

#### `getDocVersion(): string`

Returns the Stripe API documentation version that this library is based on.

### Message Formatting

#### `formatDeclineMessage(declineCode: string, locale?: Locale, variables?: Record<string, string>): string | undefined`

Returns a formatted message with optional variable substitution.

**Example:**
```typescript
import { formatDeclineMessage } from 'stripe-decline-codes';

const message = formatDeclineMessage('insufficient_funds', 'en', {
  merchantName: 'Acme Store',
  supportEmail: 'support@acme.com'
});
```

### Decline Categorization Functions

#### `getDeclineCategory(code: string): DeclineCategory | undefined`

Returns the category of a decline code ('SOFT_DECLINE' or 'HARD_DECLINE').

**Parameters:**
- `code` - The Stripe decline code

**Returns:** `'SOFT_DECLINE' | 'HARD_DECLINE' | undefined`

#### `isHardDecline(code: string): boolean`

Checks if a decline code is a hard decline (permanent, should not retry).

**Returns:** `true` if the code is a hard decline, `false` otherwise

#### `isSoftDecline(code: string): boolean`

Checks if a decline code is a soft decline (temporary, can retry).

**Returns:** `true` if the code is a soft decline, `false` otherwise

### Stripe Error Integration

#### `getMessageFromStripeError(error: unknown, locale?: Locale): string | undefined`

Extracts a localized user-facing message directly from a Stripe error object. Accepts any caught value; returns `undefined` for non-object inputs or missing/unknown decline codes.

**Parameters:**
- `error` - The Stripe error object (or any caught value)
- `locale` - The locale to use (`'en'` or `'ja'`, default: `'en'`)

**Returns:** User-facing message in the specified locale, or undefined if no decline code is present

#### `isStripeDeclineError(error: unknown): error is StripeDeclineError`

Type guard that checks whether an unknown value is an object carrying a known decline code. Inside the guarded block, `error.decline_code` is typed as `DeclineCode`.

**Returns:** `true` if the value has a `decline_code` matching a known `DeclineCode`, `false` otherwise

#### `getDeclineCodeFromError(error: unknown): DeclineCode | undefined`

Extracts a validated decline code from any caught value. Returns `undefined` when the value has no decline code or an unrecognized one (e.g. a code newly added by Stripe).

**Returns:** The decline code typed as `DeclineCode`, or `undefined`

## Supported Decline Codes

This library includes all 50 Stripe decline codes:

- `approve_with_id` - Payment cannot be authorized
- `authentication_not_handled` - Required authentication was not performed
- `authentication_required` - Transaction requires authentication such as 3D Secure
- `call_issuer` - Card declined for unknown reason
- `card_not_supported` - Card doesn't support this purchase type
- `card_velocity_exceeded` - Balance or credit limit exceeded
- `currency_not_supported` - Card doesn't support the currency
- `do_not_honor` - Card declined for unknown reason
- `do_not_try_again` - Card declined for unknown reason (deprecated)
- `duplicate_transaction` - Identical transaction submitted recently
- `expired_card` - Card has expired
- `fraudulent` - Payment suspected to be fraudulent
- `generic_decline` - Card declined for unknown reason
- `incorrect_address` - Address is incorrect
- `incorrect_number` - Card number is incorrect
- `incorrect_cvc` - CVC number is incorrect
- `incorrect_pin` - PIN is incorrect
- `incorrect_zip` - ZIP/postal code is incorrect
- `insufficient_funds` - Insufficient funds
- `invalid_account` - Card or account is invalid
- `invalid_amount` - Payment amount is invalid or too large
- `invalid_cvc` - CVC number is incorrect
- `invalid_expiry_month` - Expiration month is invalid
- `invalid_expiry_year` - Expiration year is invalid
- `invalid_number` - Card number is incorrect
- `invalid_pin` - PIN is incorrect
- `issuer_not_available` - Card issuer could not be reached
- `lost_card` - Card reported lost
- `merchant_blacklist` - Payment matches merchant blocklist
- `mobile_device_authentication_required` - Transaction requires authentication via mobile device
- `new_account_information_available` - Card or account is invalid
- `no_action_taken` - Card declined for unknown reason
- `not_permitted` - Payment is not permitted
- `offline_pin_required` - Card requires a PIN
- `online_or_offline_pin_required` - Card requires a PIN
- `pickup_card` - Card cannot be used for this payment
- `pin_try_exceeded` - PIN attempts exceeded
- `processing_error` - Error processing the card
- `reenter_transaction` - Payment could not be processed
- `restricted_card` - Card cannot be used for this payment
- `revocation_of_all_authorizations` - Card declined
- `revocation_of_authorization` - Card declined
- `security_violation` - Card declined
- `service_not_allowed` - Card declined
- `stolen_card` - Card reported stolen
- `stop_payment_order` - Card declined
- `testmode_decline` - Stripe test card used
- `transaction_not_allowed` - Card declined
- `try_again_later` - Card declined, try again later (deprecated)
- `withdrawal_count_limit_exceeded` - Credit limit exceeded

## Compatibility

| Environment | Support |
| --- | --- |
| Node.js | 22.x, 24.x, and 26.x or later (22.x / 24.x / 26.x are tested in CI). [End-of-life](https://nodejs.org/en/about/previous-releases) versions are not supported |
| Cloudflare Workers (workerd) | Verified via [@cloudflare/vitest-plugin](https://developers.cloudflare.com/workers/testing/vitest-integration/) runtime tests |
| Other edge runtimes (Deno, Bun) | Should work (pure TypeScript, zero dependencies) but not CI-verified |
| Module formats | ESM (`index.mjs`), CJS (`index.cjs`), TypeScript types (`index.d.ts`) |

### Stripe SDK compatibility

This package has **no dependency** on the `stripe` package. The `StripeError`
type accepted by `getMessageFromStripeError` is a structural interface, so it
works with error objects from any `stripe-node` version — and with plain
objects such as `JSON.parse`d API responses.

The helpers are designed against the `stripe-node` **>= 18** error shape, in
which `StripeCardError.decline_code` is a required `string`. On `stripe-node`
**<= 17** (where `decline_code` is optional) errors still type-check and run
correctly via the structural fallback — the only difference is that
`decline_code` may be `undefined`, which the helpers already handle by
returning `undefined`.

## TypeScript

This library is written in TypeScript and includes full type definitions:

```typescript
import type {
  DeclineCode,
  DeclineCodeInfo,
  DeclineCodeResult,
  Locale,
  Translation,
  DeclineCategory,
  StripeError,
  StripeDeclineError,
} from 'stripe-decline-codes';
```

## Development

This project uses [pnpm](https://pnpm.io/) (`packageManager` is pinned in `package.json`).

```bash
# Install dependencies
pnpm install

# Run tests
pnpm test

# Run tests in watch mode
pnpm run test:watch

# Run tests in a real workerd runtime
pnpm run test:workers

# Build
pnpm run build

# Lint
pnpm run lint

# Format code
pnpm run format

# Type check
pnpm run typecheck

# Check decline codes against Stripe's documentation
pnpm run docs:sync-check
```

The `docs/` directory is a separate npm project (Starlight site) and keeps using `npm`.

## Publishing

Releases are automated by CircleCI. Merge a PR whose commits follow
[Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, …)
into `main`, and [semantic-release](https://github.com/semantic-release/semantic-release)
pushes the git tag, publishes to npm via Trusted Publishing (OIDC), and creates the
GitHub Release. Release notes are published on
[GitHub Releases](https://github.com/hideokamoto/stripe-decline-codes/releases).
Do not bump `version`, create tags, or run `npm publish` / `np` manually.

The pipeline definition is shared via
[`circleci-configurations`](https://github.com/hideokamoto/circleci-configurations)
(`workflows/publish/npm-polyrepo-semantic-release.yaml`).

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

MIT © [Hidetaka Okamoto](https://wp-kyoto.net)

## Related

- [Stripe API Documentation](https://docs.stripe.com/declines/codes)
- [Stripe Node.js Library](https://github.com/stripe/stripe-node)

## Changelog

### 0.1.0

- Forked and renewed from [stripe-utils](https://github.com/megumiteam/stripe-utils)
- Complete rewrite in TypeScript
- Modern build system with Vite + Biome
- Added comprehensive type definitions
- Updated to latest Stripe decline codes (2026-10-09)
- Zero dependencies
- Enhanced API with new utility functions
- Improved documentation
