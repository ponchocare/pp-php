# pp-php

Tools to integrate PonchoPay on PHP

## Installation

Install it from `packagist`:

```bash
composer require ponchopay/pp-php
```

## Usage

This package declares the following functions:
- [createToken](https://github.com/ponchocare/pp-php/blob/master/docs/token/createToken.md): This function allows the creation of tokens for the initialisation endpoints.
- [createJWT](https://github.com/ponchocare/pp-php/blob/master/docs/token/createJWT.md): This function allows the creation of JWTs for the payment manipulation endpoints.

And the `Client` class which provides the following methods:
- [validateLocationUrn](https://github.com/ponchocare/pp-php/blob/master/docs/client/validateLocationUrn.md): This method allows you to validate a location to ensure it is ready to process payments.
- [initiatePayment](https://github.com/ponchocare/pp-php/blob/master/docs/client/initiatePayment.md): This method allows to initialise a payment in PonchoPay.
- [initiateSubscription](https://github.com/ponchocare/pp-php/blob/master/docs/client/initiateSubscription.md): This method allows to initialise a subscription in PonchoPay.
- [updatePaymentMethod](https://github.com/ponchocare/pp-php/blob/master/docs/client/updatePaymentMethod.md): This method allows to change the Payment Method properties.
- [refundPaymentMethod](https://github.com/ponchocare/pp-php/blob/master/docs/client/refundPaymentMethod.md): This method allows to fully or partially refund a Payment Method.
- [cancelPayment](https://github.com/ponchocare/pp-php/blob/master/docs/client/cancelPayment.md): This method allows to cancel a Payment.
- [cancelRecursion](https://github.com/ponchocare/pp-php/blob/master/docs/client/cancelRecursion.md): This method allows to cancel a Recurring Payment.
- [isValidCallback](https://github.com/ponchocare/pp-php/blob/master/docs/client/isValidCallback.md): This method allows to validate a callback received from PonchoPay.
- [isValidRequest](https://github.com/ponchocare/pp-php/blob/master/docs/client/isValidRequest.md): This method allows to validate a request received from PonchoPay.
- [parseCallback](https://github.com/ponchocare/pp-php/blob/master/docs/client/parseCallback.md): This method allows to parse a callback received from PonchoPay.
- [parseRequest](https://github.com/ponchocare/pp-php/blob/master/docs/client/parseRequest.md): This method allows to parse a request received from PonchoPay.

## Integrating with an AI coding agent

The [PonchoPay API docs](https://ponchocare.github.io/ponchopay-api-docs/) have a prompt to give AI coding agents such as Claude Code, Cursor or GitHub Copilot: see [Integrate with an AI agent](https://ponchocare.github.io/ponchopay-api-docs/getting-started/ai-agents/). The whole of the docs is also in one file for agents: [`llms-full.txt`](https://ponchocare.github.io/ponchopay-api-docs/llms-full.txt).

If you're an agent adding this package to an application:

- Read [`llms-full.txt`](https://ponchocare.github.io/ponchopay-api-docs/llms-full.txt) before writing code, especially Payment lifecycle, Authentication and the Webhooks overview.
- Build against demo (`https://demo.ponchopay.com/`) with the integration key in an environment variable. Never put the key in browser code, logs or the repository.
- Change order state only from verified webhooks, never from the redirects. Skip webhooks whose `id` you've already handled.
- Create one `PonchoPay\Client` with the key and the base URL. `initiatePayment()` and `initiateSubscription()` return the URL to send the parent to.
- Verify and parse webhooks with `$client->parseCallback($signature, $rawBody)`, or `parseRequest()` with a PSR-7 request. See the [PHP SDK page](https://ponchocare.github.io/ponchopay-api-docs/sdks/php/#handle-webhooks).

## Development

### Linting and formatting

To automatically fix linting and formatting errors, run

```bash
composer exec php-cs-fixer fix .
```

### Testing

To ensure the project is bug-free, run

```bash
composer exec phpunit tests/
```
