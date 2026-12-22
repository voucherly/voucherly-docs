---
title: Voucherly.js reference
sidebar_label: Voucherly.js reference
sidebar_position: 2
description: "Reference of Voucherly.js: how to include it, the options of the Payment and Express Checkout Components, the redirect after the payment, popup mode, callbacks, methods, errors and versioning."
keywords:
  - Voucherly.js
  - Voucherly Components
  - JavaScript reference
  - Voucherly.init
  - redirect after payment
  - popup mode
  - appearance
  - callbacks
  - embedded payment form
---

# Voucherly.js reference

Voucherly.js is the library that renders [Voucherly Components](./index.md) on your page. It exposes a single global, `Voucherly`, described here. Amounts are always integers in cents.

## Including Voucherly.js

```html
<script src="https://js.voucherly.it/embed/v1/voucherly.js"></script>
```

Or, with npm, through the loader package:

```sh
npm install @voucherly/voucherly-js
```

```js
import { loadVoucherly } from "@voucherly/voucherly-js";

const Voucherly = await loadVoucherly();
```

`loadVoucherly()` injects the script once — later calls share the same promise — and resolves with the `Voucherly` global. It resolves with `null` where there is no `window`, so it can be called during server-side rendering. The package contains the loader and the TypeScript types, not Voucherly.js itself.

Load Voucherly.js from `js.voucherly.it` only: do not bundle it and do not serve a copy from your own domain.

### Versioning

The version is the segment in the path, `v1`. A version receives backward-compatible updates continuously — new payment methods, fixes, improvements — without any change to your integration; the file is cached by browsers for five minutes, so an update reaches your customers within minutes. A change that would break an existing integration ships on a new path, `/embed/v2/`, and the previous version keeps working.

Each major version of the npm package loads one version of Voucherly.js; the two numbers are independent, and this table is the mapping:

| `@voucherly/voucherly-js` | Voucherly.js |
| --- | --- |
| `2.x` | `https://js.voucherly.it/embed/v1/voucherly.js` |

## Voucherly.init(options, componentOptions)

Renders the Payment Component in the container. Calling it again replaces the component.

```js
Voucherly.init({
    publicKey: "pk_live_…",
    paymentId: "pay_…",
    containerId: "voucherly-payment",
}, {
    appearance: { variables: { colorPrimary: "#0f766e" } },
    showSubmitButton: true,
});
```

### options

The same object is accepted by `Voucherly.init` and `Voucherly.initExpress`.

| Parameter | Type | Description |
| --- | --- | --- |
| `publicKey` | `string` (**required**) | The publishable key of your merchant account, `pk_live_…` or `pk_sand_…`. It decides the environment: a `pk_sand_` key renders sandbox Payments, a `pk_live_` key renders live ones. A secret key (`sk_`) or a restricted key (`rk_`) throws. |
| `paymentId` | `string` (**required**) | The `id` of the Payment created with [Create a Payment](/api/webapi/create-payment), `pay_…`. The Payment must belong to the merchant of the key. |
| `containerId` | `string` (**required**) | The `id` of the element the component is rendered into. Its content is replaced. |
| `redirect` | `"always"` \| `"if_required"` | What your page does when the Payment closes. `always` (default) sends it to the `redirectOkUrl` or `redirectKoUrl` of the Payment; `if_required` keeps it and fires `onPaymentComplete` or `onPaymentError`. See [Redirect after the payment](#redirect-after-the-payment). |
| `returnUrl` | `string` | The page the customer comes back to after a redirect-based payment method, to finish paying in the component. Defaults to the current URL of the page. Must be an absolute URL of your site, and that page must mount the component with the same `paymentId`. It is not the result page of the Payment. |
| `onReady` | `function` | See [Callbacks](#callbacks). |
| `onResize` | `function` | |
| `onPaymentComplete` | `function` | |
| `onPaymentPartialComplete` | `function` | |
| `onPaymentError` | `function` | |
| `onRedirect` | `function` | |
| `onLockedAttempt` | `function` | |
| `onProcessing` | `function` | |
| `onMethodChange` | `function` | |
| `onWalletClick` | `function` | |
| `onWalletConfirm` | `function` | |

### componentOptions

| Parameter | Type | Description |
| --- | --- | --- |
| `appearance.variables` | `object` | Colours, fonts and radius of the component. See [Appearance](#appearance). |
| `paymentGateways.wallets.applePay` | `"auto"` \| `"never"` | `auto` (default) shows Apple Pay if the customer's browser can pay with it. `never` hides it. |
| `paymentGateways.wallets.googlePay` | `"auto"` \| `"never"` | `auto` (default) shows Google Pay if the customer's browser can pay with it. `never` hides it. |
| `paymentGateways.voucherlyCustoms.wallet.show` | `"auto"` \| `"never"` | The personal credit of the customer. `auto` (default) shows it when you enabled it, `never` hides it, top-up included. |
| `paymentGateways.voucherlyCustoms.wallet.topUp` | `"auto"` \| `"never"` | `auto` (default) lets the customer top up personal credit, if you enabled it. `never` removes the top-up and leaves the credit to spend. |
| `paymentGateways.voucherlyCustoms.prepaid.show` | `"auto"` \| `"never"` | The prepaid quota of the customer, with the same values as `wallet.show`. |
| `paymentGateways.voucherlyCustoms.manual.show` | `"auto"` \| `"never"` | `auto` (default) shows the manual methods you enabled for checkout, such as cash at the counter. `never` hides them. |
| `paymentGateways.savedPaymentMethods.show` | `"auto"` \| `"never"` | `auto` (default) shows the customer's saved cards and accounts, above the new methods. `never` hides them, for a checkout that lists them itself: [`Voucherly.submit({ customerPaymentMethodId })`](#paying-a-saved-card-chosen-in-your-page) still pays the one chosen there. |
| `paymentGateways.savedPaymentMethods.remove` | `"auto"` \| `"never"` | `auto` (default) lets the customer remove a saved payment method. `never` hides it. |
| `paymentGateways.savedPaymentMethods.save` | `"auto"` \| `"never"` | `auto` (default) offers the customer to save a new card or account for next time. `never` removes the offer: use it for a guest, whose Payment carries no `customerId` your site keeps, so the saved method would never be offered to them again. |
| `paymentGateways.allowed` | `string[]` \| `null` | Shows only the methods listed. An entry can be the `id` of a gateway that `GET /v1/payment_gateways` returns (for example `STRIPE`), with all its modalities. It can be a single modality, as the gateway `id`, a colon and the `code` that `include=Methods` returns (for example `STRIPE:cards` for cards without Apple Pay and Google Pay, or `SATISPY:digital`). Or it can be a type, which takes every method of that type, such as `MealVoucher` for one option with every meal voucher. Use it when your checkout has one option per method: mount the component in the option the customer chose, limited to that method. The limit holds after a partial payment too, and the customer pays the rest from another option of your checkout. An option that cannot pay what remains shows a message, such as the meal vouchers once their share is used up, so hide the meal-voucher option when `foodAmount` minus `paidVoucherAmount` is zero. When one method is left, the component opens it. Default `null`, no limit. To switch gateway on the same payment, use [`Voucherly.configure`](#voucherlyconfigurename-options). |
| `layout` | `string` \| `object` | How the methods are laid out. See [Layout](#layout). |
| `showSubmitButton` | `boolean` | Whether the component shows its own pay button. Default `true`. With `false`, submit the form from your page with [`Voucherly.submit()`](#voucherlysubmit). |
| `showProviderButtons` | `boolean` | Whether the component shows the provider's own pay button, such as PayPal's, in place of its own for that method. Defaults to `showSubmitButton`. With `showSubmitButton: false` and this `true`, hide your own button while [`onMethodChange`](#onmethodchangeevent) says `ownButton: true`. |
| `locked` | `boolean` | While `true` no payment starts from the component, Apple Pay and Google Pay included, and Voucherly.js calls [`onLockedAttempt`](#onlockedattemptevent) instead. Default `false`. Keep it current with [`Voucherly.configure`](#voucherlyconfigurename-options) while something is missing on your page, such as the acceptance of your terms. |

Apple Pay and Google Pay also need a gateway with wallet support enabled on your account. When the Express Checkout Component is on the same page, the Payment Component does not show them, whatever `paymentGateways.wallets` says: they are already in the express row. Personal credit and prepaid quota are left out of the Payment Component in the same way whenever the express row shows them, that is when they cover the whole remaining amount.

### Layout

The component shows personal credit and prepaid quota first, then meal vouchers in a group that opens, then Apple Pay and Google Pay as buttons, then the customer's saved payment methods, and last every other method, of which the first few show and the rest wait behind the «Altri metodi di pagamento» row.

`layout` takes the type as a string, `"auto"` (default) or `"list"`, or an object. With `auto` Voucherly chooses, and today it is `list`. It applies from mounting: to change it, mount the component again.

| Parameter | Type | Description |
| --- | --- | --- |
| `type` | `"auto"` \| `"list"` | Default `auto`. |
| `radios` | `"auto"` \| `"always"` \| `"never"` \| `"if_multiple"` | The selection button of every row. `auto` (default) and `always` show it, `never` hides it, `if_multiple` shows it only when the component offers more than one method. Without the button the chosen row stays highlighted. |
| `header` | `"auto"` \| `"always"` \| `"never"` | The name, logo and group header when a single method is left, for a checkout that already has an option with its name. `auto` (default) drops them when `paymentGateways.allowed` leaves one row or only the meal vouchers, which stay rows to choose from and lose only the group header. `never` drops them whenever a single method is left, `always` keeps them. How much the meal vouchers can pay, which the group header showed, is returned by [`Voucherly.getMealVoucherSummary`](#voucherlygetmealvouchersummary). |
| `paymentGatewayLogoPosition` | `"start"` \| `"end"` | Where the method's logo goes in its row: `start` right after the selection button, `end` (default) at the end. |
| `visibleItemsCount` | `number` | How many of the other methods show before the «Altri metodi di pagamento» row. Default `4`; `0` shows them all. |

```js
Voucherly.init({ publicKey, paymentId, containerId: "voucherly-payment" }, {
    layout: { type: "list", radios: "if_multiple", visibleItemsCount: 0 },
});
```

An unsupported value throws when `Voucherly.init` is called.

### Redirect after the payment

`redirect` decides what your page does when the Payment closes. It works the same way inline and in popup mode, and for both components.

| Value | When the Payment closes |
| --- | --- |
| `always` (default) | Voucherly.js sends your page to the `redirectOkUrl` of the Payment if it was paid, to its `redirectKoUrl` otherwise. Neither `onPaymentComplete` nor `onPaymentError` is called for the closed Payment. |
| `if_required` | Your page stays where it is, and `onPaymentComplete` or `onPaymentError` receives the outcome. The page is left only when a payment method needs it: inline, for a redirect-based method; in popup mode, never. |

The outcome travels in the query string of the redirect, with the same parameters as the [hosted checkout](/guides/online-payments/hosted-checkout#3-show-a-success-page): `success` (`OK` or `KO`), `status`, `paymentId`, `referenceId`, `amount`, `customerId` and `tenant`. Use them to decide what to show, and check the Payment from your server before fulfilling the order.

With `always`:

- **The Payment needs both `redirectOkUrl` and `redirectKoUrl`.** Create a Payment requires them, so a Payment without them has been created some other way: the component is not rendered, and `onPaymentError` receives [`redirect_url_missing`](#errors) as soon as you call `Voucherly.init`, before the customer pays.
- **A Payment already closed when the component is mounted is not redirected**: `onPaymentComplete` or `onPaymentError` fires, as with `if_required`. The page that mounts the component can therefore be your result page too, without a redirect loop.
- **The callbacks of an open Payment are still called**: `onPaymentPartialComplete` after a partial payment, and `onPaymentError` for a failed transaction the customer can retry.
- **`onRedirect` is not involved**: it handles the navigation to a provider's page during the payment, not the redirect at the end.
- Inline, after a redirect-based method, the customer comes back to your page first: the component loads the closed Payment, and only then Voucherly.js sends the page to the result URL.

### Popup mode

With `displayMode: "popup"`, `Voucherly.init` renders nothing in your page: [`Voucherly.submit()`](#voucherlysubmit) opens the Voucherly checkout in a popup window over it. Redirect-based payment methods stay inside the popup, and when the Payment closes the popup closes and [`redirect`](#redirect-after-the-payment) applies as inline.

```js
Voucherly.init({
    displayMode: "popup",
    publicKey: "pk_live_…",
    paymentId: "pay_…",
    onPopupClosed: function () { /* … */ },
});

document.getElementById("pay-button").addEventListener("click", function () {
    Voucherly.submit();
});
```

| Parameter | Type | Description |
| --- | --- | --- |
| `displayMode` | `"inline"` \| `"popup"` | `inline` (default) renders the component in `containerId`. `popup` opens it in a window on `Voucherly.submit()`. |
| `publicKey` | `string` (**required**) | As in [options](#options). |
| `paymentId` | `string` (**required**) | As in [options](#options). |
| `redirect` | `"always"` \| `"if_required"` | As in [options](#options). |
| `overlay` | `boolean` | Dims your page while the popup is open, with a button to bring the popup back to the front and one to close it. Default `true`. With `false`, show your own waiting state from `onPopupOpened` and `onPopupClosed`. |
| `onPaymentComplete` | `function` | See [Callbacks](#callbacks). |
| `onPaymentPartialComplete` | `function` | |
| `onPaymentError` | `function` | |
| `onPopupOpened` | `function` | |
| `onPopupClosed` | `function` | |

In popup mode:

- `containerId` and `returnUrl` are not used, and `onReady`, `onResize` and `onRedirect` are never called.
- `componentOptions` is ignored, with a warning in the console: the popup shows the Voucherly checkout page, so `appearance` does not apply.
- Right after `Voucherly.init`, Voucherly.js checks the Payment: an already closed Payment fires `onPaymentComplete` or `onPaymentError`, and a key that is not accepted, or a Payment without the URLs `redirect: "always"` needs, fires `onPaymentError` with a [code](#errors), before the customer clicks anything.
- When the Payment closes, the popup closes by itself, as soon as Voucherly.js or the popup notices, and the overlay stays until the popup is gone. The customer can also cancel the Payment from the popup: it closes without success and follows the same path.
- The popup is the Payment Component only. The Express Checkout Component is always rendered in its container, and can sit on the same page; Apple Pay and Google Pay then appear both in the express row and in the popup.
- If your page reloads while the popup is open, call `Voucherly.init` again with the same `paymentId`: Voucherly.js keeps following the Payment for 30 minutes from when the popup was opened, and `Voucherly.submit()` brings the same popup to the front instead of opening a new one.
- The popup opens on the checkout domain of your account, your custom domain if you have one, so it can be a different origin from the script.
- On mobile browsers the popup opens as a new tab. A browser can refuse to let the popup close itself, for instance after some providers' pages: the popup then asks the customer to close it, and your page goes on as usual.

## Voucherly.initExpress(options, componentOptions)

Renders the Express Checkout Component: the buttons of the payment methods that complete the Payment in one gesture. Takes the same `options` as `Voucherly.init` and its own `componentOptions`. When both components are on the page, pass them the same `redirect` and callbacks: the result is handled once, whichever component closes the Payment.

```js
Voucherly.initExpress({
    publicKey: "pk_live_…",
    paymentId: "pay_…",
    containerId: "voucherly-express",
}, {
    buttonHeight: 48,
    buttonType: { applePay: "buy", googlePay: "buy" },
    paymentGateways: { voucherlyCustoms: { prepaid: { show: "never" } } },
});
```

The Express calls `onReady({ height, empty })` once per load, when its buttons are drawn, which for a payment provider's express can take a couple of seconds. With `empty: true` there is nothing to pay with on this device, for example `paymentGateways.allowed: ["APLPAY"]` in Chrome, or a provider's express whose provider draws no button: the iframe is then 0px tall, and you can show your own message or another payment method in its place.

### componentOptions

| Parameter | Type | Description |
| --- | --- | --- |
| `appearance.variables` | `object` | See [Appearance](#appearance). |
| `buttonHeight` | `number` | Height of the Apple Pay and Google Pay buttons, in pixels. |
| `buttonType.applePay` | `string` | Label of the Apple Pay button: `"buy"` (default), `"pay"`, `"plain"` or another type supported by Apple Pay. |
| `buttonType.googlePay` | `string` | Label of the Google Pay button: `"buy"` (default), `"pay"`, `"plain"` or another type supported by Google Pay. |
| `paymentGateways.wallets.applePay` | `"auto"` \| `"never"` | `auto` (default) shows the Apple Pay button if the customer's browser can pay with it. `never` hides it. |
| `paymentGateways.wallets.googlePay` | `"auto"` \| `"never"` | `auto` (default) shows the Google Pay button if the customer's browser can pay with it. `never` hides it. |
| `paymentGateways.voucherlyCustoms.wallet.show` | `"auto"` \| `"never"` | The personal credit of the customer. `auto` (default) shows it only when it covers the whole remaining amount: a partial payment stays in the Payment Component. `never` hides it. The Express does not offer the top-up. |
| `paymentGateways.voucherlyCustoms.prepaid.show` | `"auto"` \| `"never"` | The prepaid quota of the customer, with the same values. |
| `paymentGateways.allowed` | `string[]` \| `null` | Shows only the methods listed, with the same entries as the Payment Component. |

## Voucherly.initFiscalDocuments(options, componentOptions)

Shows the receipt and invoice element: the email for the receipt and the invoice request, as you set them in Voucherly, the same as on Voucherly's payment page. The `billingDetails` you sent when creating the Payment are already in the fields, and the customer corrects them. Put it in your checkout, usually above the Payment Component, on the same Payment.

```js
Voucherly.initFiscalDocuments({
    publicKey: "pk_live_…",
    paymentId: "pay_…",
    containerId: "voucherly-fiscal-documents",
    onReady: ({ empty }) => {
        document.getElementById("voucherly-fiscal-documents").hidden = empty;
    },
});
```

While something you made mandatory is missing, such as the billing data when every payment asks for an invoice, or the receipt's email, no payment of the page starts: the Payment Component and the Express stay locked, Apple Pay and Google Pay included, [`onLockedAttempt`](#onlockedattemptevent) receives `blockedBy: "fiscalDocuments"`, and [`Voucherly.submit()`](#voucherlysubmit) answers `locked`. The element brings the customer to what is missing. Once the customer saves, the components unlock without reloading the page. This lock adds to your own `locked`, which stays as you set it.

The element also locks the payments until it is drawn. If it cannot be drawn it calls `onError` and locks nothing, but Voucherly still declines the payment of a Payment whose invoice lacks its data. It shows nothing, and locks nothing, when you issue neither receipts nor invoices.

### options

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `publicKey` | `string` | yes | Your publishable key, `pk_live_…` or `pk_sand_…`. |
| `paymentId` | `string` | yes | The same Payment as the Payment Component, `pay_…`. |
| `containerId` | `string` | yes | The id of the page element to show it in. |
| `onReady` | `function` | | Called once, when the element is drawn, with `{ blocker, complete, empty }`. |
| `onChange` | `function` | | Called with `{ blocker, complete }` when what is missing changes, for example when the customer saves the billing data. |
| `onResize` | `function` | | Called with the height, once it settles. |
| `onError` | `function` | | Called with `{ code }` when the element cannot be drawn. |

| Field | Type | Description |
| --- | --- | --- |
| `blocker` | `string` | What is missing before paying: `"receipt_email"` the receipt's email, `"invoice"` the invoice data, `"none"` nothing. |
| `complete` | `boolean` | `true` when nothing locks the payment. |
| `empty` | `boolean` | Only in `onReady`: `true` when the element has nothing to ask, and you can hide its container. |

### componentOptions

| Parameter | Type | Description |
| --- | --- | --- |
| `appearance.variables` | `object` | See [Appearance](#appearance). |

## Voucherly.paymentMessages(options)

Shows the official message of each pay-later gateway active on your account — PayPal Pay Later, Klarna, Scalapay, HeyLight, Floa — and for Younited Pay, which has no message of its own, a box drawn by Voucherly with Younited's figures, one under the other, so the customer sees "3 interest-free payments of €15" before choosing how to pay. It needs no Payment: put it on a product page, in the cart, or next to any price.

```js
const messages = Voucherly.paymentMessages({
    publicKey: "pk_live_…",
    container: "#pay-later",
    amount: 4500,
    currency: "EUR",
});

messages.update({ amount: 6000 });
```

| Parameter | Type | Description |
| --- | --- | --- |
| `publicKey` | `string` | Your publishable key, `pk_live_…` or `pk_sand_…`. |
| `container` | `string` \| `HTMLElement` | Where the messages go: a CSS selector or the element itself. Place it close to the price it describes, as every provider requires. |
| `amount` | `number` | The price, in cents. |
| `currency` | `string` | Defaults to `EUR`. |

It returns an object with two methods: `update({ amount })` changes the price, and groups changes that come close together, so it can follow a field as the customer types; `destroy()` removes the messages.

- **The text is the provider's.** Each message is the provider's own component, with its own "learn more": Voucherly adds no text and does not restyle it.
- **Nothing is loaded that is not needed.** A provider's script is loaded only when the gateway is active on your account and the amount is within its range. Without any, the container stays empty.
- **What each gateway needs.** PayPal uses the client ID it already has. Klarna needs the client ID of the Klarna Web SDK, from the On-site messaging section of the Klarna portal, and every domain where the message appears authorized there. Scalapay needs the merchant token of the Developer section of the Scalapay Merchant Portal. HeyLight shows its instalment plan with nothing more; its financing appears only with the public key and the pricing structure code HeyLight gives you. Floa needs nothing more: Voucherly computes the instalments with your Floa account. The same goes for Younited Pay, with your Younited account. Add them in the configuration of the gateway in the Dashboard.
- **Consent.** The providers' scripts can store data in the customer's browser: Klarna, for instance, keeps a session in local storage. If your site asks for cookie consent, call `Voucherly.paymentMessages` after the customer gives it.
- **Content Security Policy.** Add `https://api.voucherly.it` to `connect-src`, and the hosts of the providers you use: `*.paypal.com` and `*.paypalobjects.com` for PayPal, `js.klarna.com` in `script-src` and `https://*.klarna.com` in `frame-src` for Klarna, `cdn.scalapay.com` for Scalapay. For HeyLight, `upstream.heidipay.com` in `script-src`, `connect-src`, `font-src` and `frame-src`, `fonts.googleapis.com` in `style-src`, `fonts.gstatic.com` in `font-src`, `storage.googleapis.com` in `img-src`, and `'unsafe-inline'` in `script-src` and `style-src`, because its message carries inline scripts and an inline click handler. For Floa, `widget.floa.com` in `script-src` and `img-src`, and `'unsafe-inline'` in `style-src`. Younited Pay needs nothing more. PayPal does not draw its messages on pages served over HTTP.

## Appearance

The component starts from your branding in the Dashboard: colours, fonts and radius. `appearance.variables` overrides it, one variable at a time. Every value is a CSS value, passed as a string.

| Variable | Default | Applies to |
| --- | --- | --- |
| `colorPrimary` | Your primary colour | Pay button, selected method, focus ring |
| `colorPrimaryHover` | The primary colour, slightly transparent | Pay button on hover |
| `colorPrimaryText` | Black or white, whichever reads better on the primary colour | Text on the primary colour |
| `colorText` | From your branding | Text |
| `colorTextMuted` | From your branding | Secondary text and hints |
| `colorBackground` | `#ffffff` | Background of the methods |
| `colorBorder` | From your branding | Borders of methods and inputs |
| `colorDanger` | A red | Error messages |
| `borderRadius` | Your radius | Radius of cards, inputs and buttons |
| `fontFamily` | Your body font | Text |
| `fontFamilyHeading` | Your heading font | Headings |
| `fontSize` | `16px` | Base size: the whole component scales with it |

When you pass `colorPrimary` alone, the selection background and the text on the button follow it.

The component sets these on load; to change them later, use [`Voucherly.configure`](#voucherlyconfigurename-options). The component loads the fonts of your branding; any other `fontFamily` can only name fonts installed on the customer's device, because the component cannot load the web fonts of your page, so end the stack with a generic family.

## Callbacks

Every callback is optional. They are passed in `options` and receive plain objects.

### onReady(event)

The component is rendered and interactive.

| Field | Type | Description |
| --- | --- | --- |
| `height` | `number` | Express Checkout Component only: height in pixels of the drawn buttons, already applied to its iframe; later changes come through `onResize`. The Payment Component takes its height in your page by itself. |
| `empty` | `boolean` | Express Checkout Component only: `true` when it has nothing to show on this device, and its iframe is 0px tall. It is the only signal of an empty Express: an `onResize(0)` is a height, not this. |
| `resumed` | `boolean` | `true` when the component is loading again after the customer came back from a redirect-based payment method. |
| `mealVoucherSummary` | `object` \| `null` | Payment Component only, as [`Voucherly.getMealVoucherSummary`](#voucherlygetmealvouchersummary) returns it. |

### onResize(height)

The height of the component changed, for instance when the customer opened a payment method. The component takes it by itself; the callback is called once, with the final height, when the height has settled. Use it only if your layout needs to react. A height of 0 is applied to the Express's iframe too.

### onPaymentComplete(event)

The Payment is fully paid. Called with `redirect: "if_required"`, and with `always` only for a Payment that was already paid when the component was mounted: otherwise the customer is sent to the `redirectOkUrl`. Confirm it from your server before fulfilling the order.

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Always `true`. |
| `paymentId` | `string` | The Payment. |
| `amount` | `number` | The total paid, in cents. |
| `status` | `string` | The status of the Payment: `Confirmed` when the method captures at checkout or the Payment has `isAutoConfirm`, `Paid` when it still needs [Confirm a Payment](/api/webapi/confirm-payment). |

### onPaymentPartialComplete(event)

A transaction was paid but the Payment is not closed yet, typically after a meal voucher that covers part of the amount. The component reloads on its own and asks for the remaining amount. Called whatever `redirect` is.

| Field | Type | Description |
| --- | --- | --- |
| `paymentId` | `string` | The Payment. |
| `paidAmount` | `number` | The amount paid so far, in cents. |
| `remainingAmount` | `number` | The amount still to pay, in cents. |
| `transactionId` | `string` | The transaction just paid. |
| `gatewayName` | `string` | The name of the payment gateway of the transaction. |

### onPaymentError(event)

A transaction failed, the Payment was closed without success, or the component could not be rendered. The component stays usable after a failed transaction: the customer can retry with another method. A Payment closed without success reaches this callback with `redirect: "if_required"`, or with `always` when it was already closed at mount; otherwise the customer is sent to the `redirectKoUrl`. The fields depend on what happened, and all of them are optional.

| Field | Type | Description |
| --- | --- | --- |
| `paymentId` | `string` | The Payment. |
| `error` | `object` | The error of the failed transaction, the same object as `transactions[].error` in [Retrieve a Payment](/api/webapi/retrieve-payment): `code` (`Declined`, `Cancelled`, `Generic`, …) and, when the provider reported one, `externalError` with `message` and `code`. |
| `gatewayName` | `string` | The name of the payment gateway of the failed transaction. |
| `success` | `boolean` | `false` when the Payment was closed without success. |
| `status` | `string` | The status of the Payment when it was closed without success. |
| `message` | `string` | A short description, when the failure happened in the component rather than in a transaction. |
| `code` | `string` | A configuration error: the component was not rendered. See [Errors](#errors). |

### onRedirect(url)

The chosen payment method needs the provider's own page. The default implementation navigates the page with `window.location.href = url`; provide your own to save state first. The navigation must happen at the top level of the page, never in a frame. When the customer comes back, mount the component again with the same `paymentId`: it resumes with `resumed: true` in `onReady` and reports the result.

It is not called for the redirect to the result page when the Payment closes: see [Redirect after the payment](#redirect-after-the-payment). Not called in popup mode either: the provider's page opens inside the popup.

### onLockedAttempt(event)

The customer tried to pay while the component is `locked`, and no payment started. Show what is missing on your page, then unlock the component with `Voucherly.configure("element", { locked: false })`.

| Field | Type | Description |
| --- | --- | --- |
| `paymentGatewayId` | `string` | The payment method the customer tried, when there is one. |
| `blockedBy` | `string` | `"fiscalDocuments"` when the [receipt and invoice element](#voucherlyinitfiscaldocumentsoptions-componentoptions) stopped the payment, and already brought the customer to what is missing. Absent when only your own `locked` stopped it. |

### onProcessing(event)

The customer approved Google Pay or Apple Pay in the wallet's own sheet, and the payment is going on. The component shows the wait on the wallet's button; if your page has a pay button of its own, keep it waiting until `processing: false` arrives. A payment that takes the customer to another page, through a redirect or to the result page, sends no `processing: false`.

| Field | Type | Description |
| --- | --- | --- |
| `processing` | `boolean` | `true` while the payment goes on, `false` once it ends on the page, as after an error. |

### onMethodChange(event)

The customer chose a payment method, or no longer has one chosen. It is for a page that pays from a button of its own: while the component shows the provider's pay button for the chosen method, such as PayPal's with `showProviderButtons: true`, the customer pays from that one, and your button stays hidden until `ownButton` is `false` again.

| Field | Type | Description |
| --- | --- | --- |
| `paymentGatewayId` | `string` \| `null` | The chosen method's gateway, as in `GET /v1/payment_gateways`. `null` when no method is chosen. |
| `paymentGatewayMethodCode` | `string` \| `null` | The chosen modality, the `code` of `include=Methods`, such as `paylater`. `null` for a gateway with one modality. |
| `ownButton` | `boolean` | `true` while the component shows the provider's pay button for the chosen method. |

### onWalletClick(event)

For a Google Pay or Apple Pay button that takes the place of your own place-order button, so the customer pays in one tap. The customer tapped the button, and the wallet's sheet has not opened yet. Check your form without calling your server, and return `true`, or a promise of `true`, within a second. With `false`, an error or no answer in time the sheet stays closed, and you show on your page what is missing.

| Field | Type | Description |
| --- | --- | --- |
| `paymentGatewayId` | `string` | `GPAY` or `APLPAY` for Voucherly's wallets, the provider's id when the provider draws them, such as `STRIPE`. |
| `wallet` | `"googlePay"` \| `"applePay"` | The wallet chosen. Missing when the provider does not say. |

### onWalletConfirm(event)

The customer approved the payment in the wallet's sheet, and nothing has been charged yet. Create your order here and resolve the promise, within 20 seconds. Reject it with an `Error` and no charge starts, and the sheet shows its message. Apple Pay closes the sheet. Google Pay keeps it open, and if the customer tries again from there `onWalletConfirm` is called again, so creating the order must survive a second call. It receives the same fields as [`onWalletClick`](#onwalletclickevent).

```js
Voucherly.initExpress({
    publicKey: "pk_live_…",
    paymentId: "pay_…",
    containerId: "wallet-button",
    onWalletClick: () => checkoutForm.reportValidity(),
    onWalletConfirm: async () => {
        const order = await createOrder();
        if (!order.ok) {
            throw new Error(order.message);
        }
    },
});
```

### onPopupOpened()

Popup mode only. The popup window opened.

### onPopupClosed()

Popup mode only. The popup window was closed — by the customer, with the **Cancel** button of the overlay, or by itself when the Payment closed — or your page can no longer reach it. **It does not mean the payment was abandoned**: some providers, PayPal among them, detach the popup from your page while the customer is still paying, so Voucherly.js keeps checking the Payment and the outcome can still follow. Leave the customer a way to open the popup again with `Voucherly.submit()`, and decide from your server when to give up on the Payment.

## Methods

### Voucherly.configure(name, options)

Sends new `componentOptions` to a mounted component. `name` is `"element"` for the Payment Component or `"express"` for the Express Checkout Component; omit it to send the options to both.

```js
Voucherly.configure("element", { showSubmitButton: false });
Voucherly.configure({ appearance: { variables: { colorPrimary: "#b91c1c" } } });
```

### Voucherly.submit()

Submits the Payment Component with the method the customer selected, as its own pay button would. Meant for pages that hide the button with `showSubmitButton: false`.

Returns a promise of `{ status }`, settled once the component has handled the submission: until then your button can show it is busy. The outcome of the payment still reaches the [callbacks](#callbacks).

| `status` | Meaning |
| --- | --- |
| `done` | The attempt is over, whatever its outcome. |
| `no_method` | The customer has not chosen a payment method: the component asks for one. This includes the credit top-up panel being open: a top-up starts only from its own button, never from `submit()`. |
| `locked` | The component is `locked`, or the receipt and invoice element waits for mandatory data, and called `onLockedAttempt`. |
| `unanswered` | The component did not answer. |

```js
payButton.addEventListener("click", async () => {
    payButton.disabled = true;
    await Voucherly.submit();
    payButton.disabled = false;
});
```

In [popup mode](#popup-mode) it opens the popup, or brings it to the front if it is already open. Call it directly from a user gesture, such as the click handler of your pay button, and do not wait for anything before calling it: browsers block a popup that is not opened in response to a click.

#### Paying a saved card chosen in your page

If your checkout lists the customer's saved cards on its own, read with `GET /v1/customers/{id}/payment_methods`, pass the chosen one to `submit`. The component pays its own Payment with that card, including what is left after a partial payment, and the outcome reaches the same [callbacks](#callbacks).

```js
await Voucherly.submit({ customerPaymentMethodId: "pm_9kQ2mXr7Lw4" });
```

- The component must be mounted on the Payment, even hidden. It pays the card even when [`paymentGateways.allowed`](#componentoptions) leaves its option out. To keep the saved cards out of the component as well, use [`paymentGateways.savedPaymentMethods.show: "never"`](#componentoptions).
- The card must be one the component offers to the Payment's customer, otherwise the `status` is `no_method`.
- The card is charged without the customer in front of it. If the bank asks for 3D Secure the payment is declined and reaches `onPaymentError`: the customer chooses another method.
- It is not available in popup mode, where the `status` is `unanswered`.

### Voucherly.getMealVoucherSummary()

How much the meal vouchers can still pay on the Payment of the Payment Component, as the header of their group says it. Use it to show that in your own option when [`layout.header`](#layout) drops the header. It returns `null` before the component is ready, or when the Payment has no part that meal vouchers can pay.

| Field | Type | Description |
| --- | --- | --- |
| `payableAmount` | `number` | How much the meal vouchers can still pay, in cents. |
| `paidAmount` | `number` | How much was already paid with meal vouchers, in cents. |
| `text` | `string` | The component's sentence, in Italian, such as `Puoi pagare fino a 12,50 €. Hai già pagato 5,00 €.`. |

After a partial payment the component loads again, and the value is updated at its `onReady`.

### Voucherly.canMakePayment(options)

Tells which wallets the customer's browser can pay with. It needs no Payment: call it when your checkout loads, to show your Google Pay or Apple Pay row only where it works, for example from `canMakePayment` of a WooCommerce Blocks payment method.

```js
const { applePay, googlePay } = await Voucherly.canMakePayment({
    publicKey: "pk_live_…",
});
```

| Parameter | Type | Description |
| --- | --- | --- |
| `publicKey` | `string` (**required**) | As in `Voucherly.init`. |

It returns a promise of `{ applePay: boolean, googlePay: boolean }`. It checks the device, not your account: read the rows to show from [List all PaymentGateways](/api/webapi/list-payment-gateway) first, and look at the wallet of each. `GPAY` and `NEXI:googlepay` are Google Pay, `APLPAY` is Apple Pay. A provider's express, such as `STRIPE:express`, shows either, so it works when at least one is `true`, and the provider may still show neither.

It cannot foresee what a provider's express decides. That express asks the provider's own SDK, which weighs your account with the provider too, such as the wallets enabled there and the domain registered for Apple Pay, and may judge the browser differently: a desktop Chrome emulating a phone gets `googlePay: true` here and no Google Pay button from Stripe. When it happens the Express calls `onReady` with `empty: true`, so a shop that mounts it for a provider's express row should handle that case.

Every call on the page shares one check. Without an answer within 5 seconds both wallets are `false`. It rejects only when `publicKey` is missing or is not a `pk_` key.

### Voucherly.destroy()

Removes every component, the receipt and invoice element included, and their listeners.

In popup mode the popup stays open, because the customer may be paying in it: Voucherly.js stops following the Payment, and a new `Voucherly.init` with the same `paymentId` picks it up again.

### Voucherly.destroyComponent(name)

Removes one component, `"element"`, `"express"` or `"fiscalDocuments"`.

## Errors

When the component cannot be rendered, `onPaymentError` receives an event with a `code`, and the same code is logged in the browser console. These are integration errors: fix the page rather than showing them to the customer.

| Code | Cause | Fix |
| --- | --- | --- |
| `public_key_required` | No `publicKey` reached the component. | Pass your `pk_` key in `options`. |
| `invalid_public_key` | The key is not a publishable key of an existing account, or has been revoked. | Copy the key from **Sviluppatori > [API keys](https://dashboard.voucherly.it/Developer/ApiKey)**. |
| `public_key_tenant_mismatch` | The environment of the key does not match the one of the Payment. | Create the Payment with the `sk_` key of the same environment as the `pk_` key: sandbox with sandbox, live with live. |
| `payment_not_found` | No Payment with that id belongs to the merchant of the key. | Check the `paymentId`, and that the Payment was created by the same account that owns the key. |
| `merchant_not_active` | The merchant account is not active. | Complete the activation of the account, or contact support. |
| `redirect_url_missing` | `redirect` is `always`, the default, and the Payment lacks `redirectOkUrl` or `redirectKoUrl`. | Create the Payment with both URLs, or pass `redirect: "if_required"` and handle the outcome in your callbacks. |
| `popup_blocked` | Popup mode: the browser refused to open the popup. | Call `Voucherly.submit()` directly from the click handler of a button, without awaiting anything first. |

Voucherly.js itself throws, at the call of `Voucherly.init` or `Voucherly.initExpress`, when `publicKey`, `paymentId` or `containerId` are missing, when the key is not a `pk_` key, when `redirect`, `displayMode` or `layout` has an unsupported value, or when the container does not exist in the page. In popup mode `containerId` is not required.

## Security notes

- The publishable key is not a secret: it is visible in the source of your page. It identifies your account and lets Voucherly check that the Payment belongs to you; it cannot create, retrieve or refund Payments, and those operations need the secret key, on your server. In popup mode it only lets Voucherly.js read the status of the Payment while the popup is open: the status, the amount paid and remaining, and the name of the payment gateway.
- The Payment Component is drawn in your page, in a shadow root that isolates it from your CSS. Card numbers are entered in the payment providers' own fields, in their iframes, and never reach your page; Google Pay and Apple Pay stay in an iframe served by `checkout.voucherly.it`.
- The fields the component draws itself, such as the OTP code and the tax code of some meal vouchers, sit in your page like the rest of your checkout: treat the third-party scripts of your payment page with the same care.
- The component talks to `checkout.voucherly.it` without cookies: the payment session travels in a header, and is registered only for a valid Payment and publishable key.
- In popup mode the payment details are entered in the Voucherly checkout page, in its own window, and your page exchanges no messages with it: Voucherly.js reads the status of the Payment from `checkout.voucherly.it` with your publishable key.
- The `redirectOkUrl` and `redirectKoUrl` of the Payment never reach the browser before the customer is sent there: with `redirect: "always"`, Voucherly.js navigates to `checkout.voucherly.it`, which checks the publishable key and redirects to the URL stored on the Payment.
- The outcome delivered to your page, in the callbacks or in the query string of your result page, is meant for the customer experience. What your systems act upon must come from the [S2S callback](/api/general/best-practices/s2s) or from [Retrieve a Payment](/api/webapi/retrieve-payment).
