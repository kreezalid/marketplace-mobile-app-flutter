# Kreezalid marketplace app for Flutter

Flutter buyer app for iOS and Android, for multi-vendor marketplaces running on Kreezalid. Dart, talking to the Kreezalid Front API over HTTPS through a typed client. The app only uses the Front API: no admin key ships in the binary.

## Stack

| Layer | Choice |
|-------|--------|
| Framework | Flutter, stable channel, Material 3 |
| Language | Dart, sound null safety |
| API client | Typed Front API client in `lib/api`, models generated from the Front API OpenAPI specification |
| Payments | `flutter_stripe` |
| Token storage | `flutter_secure_storage` (iOS Keychain, Android Keystore) |
| i18n | English, French, German, Spanish, ARB files |

## Quick start

```sh
git clone https://github.com/kreezalid/marketplace-mobile-app-flutter.git
cd marketplace-mobile-app-flutter
flutter pub get
flutter run --dart-define=KREEZALID_MARKETPLACE_URL=https://acme.mykreezalid.com
```

The app opens on an iOS simulator or an Android emulator with the categories and latest listings of the marketplace. A 7-day trial marketplace works as a backend.

## Configuration

Passed at build time with `--dart-define`, or grouped in a JSON file with `--dart-define-from-file`.

| Key | Required | Purpose |
|-----|----------|---------|
| `KREEZALID_MARKETPLACE_URL` | yes | Base URL of the marketplace. The Front API is served under `/front_api/v1`. |
| `KREEZALID_STOREFRONT_KEY` | Build plan only | Opens the Front API of a marketplace still closed to the public. Generated in the back office under Settings → Account → API access. It grants no rights beyond the Front API. |

Build-time values end up in the binary: never put an Admin API key or secret there. The Stripe publishable key is not configured here: the checkout endpoint returns the one of the marketplace.

## Architecture

- **Catalog.** Screens read the public catalog endpoints (`GET /catalog/listings`, `GET /catalog/listings/{id}`) with no token. Search, filters and facets use the marketplace's own search engine.
- **Auth.** Short-lived access token and single-use refresh token (`POST /auth/refresh`), both in secure storage. An expired access token is refreshed once, then the user is sent back to login. Logout revokes the tokens server-side.
- **Cart.** A guest cart is created on first add and attached to the account at login.
- **Checkout.** `POST /carts/{url_key}/checkout` returns a SetupIntent secret for the Stripe payment sheet; `POST /carts/{url_key}/checkout/confirm` places the orders or answers `requires_action`, handled natively by the Stripe SDK (3-D Secure). Free orders are placed without a payment step.
- **Money.** Amounts, fees, captures and refunds are computed by the platform. The app renders what the API returns and never computes a price.

Scope today: catalog, buyer account, cart, shipping, Stripe Connect payments with custom accounts, order history. Not covered yet: push notifications, buyer–seller messaging, seller space.

## Project layout

```
lib/api/               Front API client, generated models, token refresh
lib/auth/              secure storage, session state
lib/features/          catalog, listing, seller, cart, checkout, account
lib/l10n/              ARB files, one per locale
lib/theme.dart         colors, logo, fonts
```

## Commands

| Command | Does |
|---------|------|
| `flutter run` | Debug build on a simulator or device |
| `flutter analyze` | Static analysis |
| `flutter test` | Unit and widget tests |
| `dart run build_runner build` | Regenerates the API models |
| `flutter build ipa` | App Store build (macOS with Xcode) |
| `flutter build appbundle` | Google Play build |

## Release

Set the app name, bundle identifier (iOS) and application ID (Android) before the first store build. Submitting requires an Apple Developer account and a Google Play developer account owned by the marketplace.

## Documentation

- [Front API reference](https://developers.kreezalid.com/apis/front-api/)
- [Build a mobile app](https://developers.kreezalid.com/guides/build-a-mobile-app/)

## Contributing

Issues and pull requests are welcome. The app is developed in Kreezalid's main repository and mirrored here: the team carries a merged pull request over, with you as its author.

## License

MIT. See [LICENSE](LICENSE).
