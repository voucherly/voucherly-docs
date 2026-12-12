---
sidebar_position: 1
description: "Install and configure Voucherly's free WooCommerce plugin: WordPress setup, API key configuration, refunds and Checkout Blocks support."
keywords:
  - Voucherly WooCommerce
  - WooCommerce plugin
  - WordPress payment
  - meal vouchers
  - API key
  - Checkout Blocks
---

# WooCommerce

Technical manual for Voucherly's free plugin for WooCommerce e-commerce platform.

## Prerequisites

- Read **[Getting started with a Voucherly account](/guides/start-building)**.
- **WordPress** 5.0 or higher.
- **PHP** 5.6 or higher.

## Download

- From [Github](https://github.com/voucherly/voucherly-woocommerce) (click [here](https://github.com/voucherly/voucherly-woocommerce/releases/latest/download/voucherly-woocommerce.zip) to download the latest release).
- From [WordPress Marketplace](https://wordpress.org/plugins/voucherly/).

## Installation

:::warning
We recommend installing the plugin in a test environment first, following the WooCommerce installation procedure. Always create a backup.
:::

There are two ways to install the Voucherly plugin:

### 1. WordPress Installation

1. Sign in to your WooCommerce backend.
2. Go to **Plugins > Add new**.
3. Search for **Voucherly**.
4. For the Voucherly plugin for WooCommerce, click **Install now > Activate**.

### 2. Manual Installation

1. Click the **Download** button above.
2. Sign in to your WooCommerce backend.
3. Go to **Plugins > Add new**.
4. Click **Browse file**.
5. Upload the `voucherly-woocommerce.zip` file.

## Configuration

1. Sign in to the Dashboard.
1. Go to **Sviluppatori > [API keys](https://dashboard.voucherly.it/Developer/ApiKey)**:
   - Get your secret key.
1. Sign in to your WooCommerce backend.
1. Go to **WooCommerce > Settings > Payments > Voucherly**:
   - Enter your API key.
   - Edit your settings.
   - Click **Save changes**.
1. Go to **WooCommerce > Settings > Payments**:
   - Enable Voucherly as payment method.

## User guide

### Refunds

You can process full refunds directly from the WooCommerce dashboard.

### Checkouts

The plugin supports the WooCommerce checkout and is compatible with most premium themes, unless you have a custom checkout.

#### WooCommerce Checkout Blocks

You can use the Checkout Blocks for WooCommerce to customize your checkout.

### Store

If your e-commerce sells for more than one store, for example with in-store pickup, you can assign each payment to the store of the order. Voucherly uses it in the reports per store and to choose the payment gateway accounts of that store, unless your API key has a configuration of its own: see [Per-store configuration](../../about/resources/payment-gateways/per-store-configuration.md).

WooCommerce does not know which store the customer chose: the theme or the plugin that handles the store choice does. This is why the Voucherly plugin asks for the store through the `voucherly_payment_store` filter, which your site's developer adds, for example in the theme's `functions.php`.

The filter receives `null` and the WooCommerce order, and returns one of these values:

- A `VoucherlyApi\Request\CreatePaymentRequestStore` object, with your own store identifiers in `externalId1` and `externalId2`, for example the store code in your management system, and the `name`. When no Voucherly store has those identifiers, Voucherly creates one with that name.
- The ID of a Voucherly store, in the form `sto_01jkqh8ksaeszr3kme0vcq0hbz`.

With any other value the payment is created without a store. These are the `store` and `storeId` fields of [Create a Payment](/api/webapi/create-payment).

```php
add_filter('voucherly_payment_store', function ($store, $order) {
    $store = new \VoucherlyApi\Request\CreatePaymentRequestStore();
    $store->externalId1 = 'MI01';
    $store->name = 'Milano Centro';

    return $store;
}, 10, 2);
```

:::info
With a publishable key the customer pays on the checkout page and the payment is created before the order. In that case the filter receives `null` instead of the order, and the store has to be read from the customer's session, for example from the cookie where your plugin keeps the chosen store.

When the customer changes store before paying, the plugin moves the payment to the new store and the checkout shows the payment methods of its configuration. After a partial payment the store no longer changes.
:::

### Updates

You can update the plugin in your backend and the CMS marketplace, or via SFTP.

:::warning
Make sure you have a backup of your production environment, and that you test the plugin in a staging environment.
:::

:::info support

- Email support@voucherly.it.
- Create a technical issue on [GitHub](https://github.com/voucherly/voucherly-woocommerce/issues/new).
- Submit a support request at [voucherly.it/contattaci](https://voucherly.it/contattaci).
- Refer to [Voucherly WooCommerce](https://voucherly.it/soluzioni/plugin/woocommerce) for additional info.
:::
