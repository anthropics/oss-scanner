# Threat model: lib-webtopay

## What this project does and where untrusted input enters

`webtopay/libwebtopay` is the PHP library that web shops use to take payments through Paysera. The shop runs it
inside its own PHP application. The library builds the signed payment request that sends the buyer to Paysera, and it
checks the callback that Paysera sends to the shop when the payment changes state. The shop marks the order as paid on
the strength of that check.

Untrusted input enters through:

- The callback parameters, usually `$_GET`, given to `WebToPay::validateAndParseData()` or to
  `WebToPay_CallbackValidator::validateAndParseData()`. Anyone on the internet can call the shop's callback URL. The
  buyer can also see and change the parameters of the browser return to the shop.
- HTTP responses that `WebToPay_WebClient` reads: the public key, the payment method list (XML) and the SMS answer.
  Treat the network between the shop and Paysera as hostile.

Trusted input: the shop's own code and configuration, the project ID and password, environment variables, and the
order data the shop passes to `buildRequest()`, `buildRepeatRequest()` and `redirectToPayment()`. Shops do pass buyer
data, such as names and e-mail addresses, in that order data. A value there must not be able to change another field of
the signed request.

## Components that matter most / least

- Most: `src/WebToPay/CallbackValidator.php`, `src/WebToPay/Sign/`, `src/WebToPay/Util.php`,
  `src/WebToPay/Factory.php` and `src/WebToPay/WebClient.php`.
- Next: `src/WebToPay/RequestBuilder.php`, `src/WebToPay/UrlBuilder.php`, `src/WebToPay/PaymentMethodListProvider.php`
  and `src/WebToPay.php`.
- `WebToPay.php` in the root is generated from `src/`. Report a flaw once, against `src/`, and make the patch there.
- Out of scope: `build/`, `tests/`, the Docker files, and Paysera's own servers.

## How to exercise it

- `composer run phpunit` runs the test suite. One factory test
  downloads the public key and fails without a network. All other tests run offline.
- A callback can be tested offline with a key pair of your own: sign the `data` parameter and give the public key to
  `WebToPay_Sign_SSOpenSslSignChecker`. `tests/WebToPay/` has examples.
- Supported PHP versions: 7.4 and later. A flaw that exists on only one supported version is in scope.

## How you rate severity

- Critical: a person without the project password or Paysera's private key makes the library accept a forged or altered
  callback, or code runs on the shop's server.
- High: the library accepts a callback of another project as this project's own, the project password leaks, or an
  attacker on the network replaces the public key.
- Medium: an attacker changes a field of the signed payment request through buyer data, or an unauthenticated request
  uses far more server resources than its size explains.
- Low: missing hardening with no attack path in a normal integration.

## Anything to leave alone

- Do not propose a patch that skips or loosens a signature check, or that adds a fallback to a weaker one.
- Shops depend on the public classes and methods. A patch must keep their signatures.
- The library does not track orders. Replay protection and the comparison of amount, currency and order ID belong to
  the shop.
