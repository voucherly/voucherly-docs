---
sidebar_position: 3
description: "Connect Voucherly to Shopify: create an app in the Dev Dashboard, install it on your store and add a manual payment method to accept meal vouchers."
keywords:
  - Voucherly Shopify
  - Shopify plugin
  - Shopify payment
  - Shopify Dev Dashboard
  - meal vouchers
  - manual payment method
---

# Shopify

Technical manual for Voucherly's free plugin for Shopify e-commerce platform.

:::warning
Shopify does not allow direct integration of external payment methods within its checkout process. Therefore, payments through Voucherly are handled asynchronously. See [Checkouts](#checkouts) for additional info.
:::

## Prerequisites

- Read **[Getting started with a Voucherly account](/guides/start-building)**.

## Configuration

Voucherly reaches your store through an app you create yourself, in the Shopify Dev Dashboard. Since January 1, 2026 Shopify no longer lets you create custom apps from the store admin: if you connected Voucherly before that date, your app keeps working, see [App created in the admin before 2026](#app-created-in-the-admin-before-2026).

To create the app you need the **App developer** role, or to be the owner or an administrator of the Shopify organization. A collaborator can't open the Dev Dashboard.

### Shopify

1. Sign in to the Shopify admin and open the Dev Dashboard: go to **Settings > Apps** and click **Develop apps**.
2. [Create the app](https://shopify.dev/docs/apps/build/dev-dashboard/create-apps-using-dev-dashboard).
    - In **Apps**, click **Create app** in the top right corner.
    - Choose **Start from Dev Dashboard**, name the app, for example *Voucherly*, and click **Create**.
3. Set the scopes and release the version.
    - On the **Versions** page, fill in **App URL** with any address, for example `https://voucherly.it`: the app has no pages of its own. Leave **Allowed redirection URL(s)** empty.
    - In **Scopes**, enter `read_orders`, `write_orders` and `read_products`.
    - Click **Release**.
4. Install the app on your store.
    - In the app's **Installs** card, click **Install app**.
    - Choose your store and click **Install**.
5. Copy the credentials.
    - Open the app's **Settings**.
    - Copy the **Client ID** and the **Client secret**.
6. [Create a custom manual payment method](https://help.shopify.com/en/manual/payments/manual-payments).
    - Go to **Settings > Payments**.
    - In the **Manual payment methods** section, select **Create custom payment method**.
    - In **Custom payment method name**, enter the name of your payment method. The payment method does not necessarily need to be called "Voucherly", but it must include the word "Voucherly". For example *Buoni Pasto - Paga con Voucherly*.
    - Consider enhancing the payment method section by adding a note related to the payment flow. This can help make the process clearer for your customers. For example:
        - In **Additional details**, *Dopo aver cliccato "Paga ora", riceverai una mail con le istruzioni per il pagamento*.
        - In **Payment instructions**, *Ti è stata inviata una mail contenente le istruzioni per il pagamento. Clicca sul link ricevuto e completa l'acquisto in modo sicuro su Voucherly*.

7. Go to **Settings > Domains** and get your Shopify store URL, in the format mydomain.myshopify.com.
8. (optional) By default, the entire amount of the order will be payable with vouchers. To limit payments via vouchers to only certain products, assign a dedicated tag (*Food Product Tag*) to them.

### Voucherly

1. Sign in to the Dashboard.
2. Go to **Impostazioni** > **Attività** > **[Integrazioni](https://dashboard.voucherly.it/merchant/integrations)** and click on Shopify:
    - Click on ⚙️ next to *Parametri*.
    - Enter **Shopify URL**, **Client ID**, **Client secret** and, if you use it, the **Food Product Tag**.
    - Click **Modifica**.
3. Click **Attiva**. Voucherly checks the credentials and subscribes to the store's order updates: if something is wrong, the message tells you what to fix.

### App created in the admin before 2026

An app created in the store admin before January 1, 2026 keeps working with the credentials you already entered: the **Admin API access token** and the **API secret key**. You don't need to change anything.

If you later move to a Dev Dashboard app, enter **Client ID** and **Client secret**: when they are there, Voucherly uses them.

## User guide

### Checkouts

Shopify uses a standard checkout process that doesn’t support external payment methods directly. For this reason, payments with Voucherly are processed outside the checkout flow:

- During checkout, the customer selects Voucherly as the payment method.
- The customer automatically receives an email containing a payment link.
- By clicking the link, the customer is redirected to Voucherly.
- The customer completes the payment on Voucherly.
- After the payment is completed, the Shopify order is automatically marked as paid and the customer goes back to the order status page.

On the Basic plan Shopify doesn't give apps the customer's email and phone, so the link isn't sent automatically. Find the payment in the Dashboard, under **Pagamenti**, by searching for the order name (for example `#1234`), and copy the link to send to the customer from there.

:::info support

- Email support@voucherly.it.
- Submit a support request at [voucherly.it/contattaci](https://voucherly.it/contattaci).
- Refer to [Voucherly Shopify](https://voucherly.it/soluzioni/plugin/shopify) for additional info.
:::
