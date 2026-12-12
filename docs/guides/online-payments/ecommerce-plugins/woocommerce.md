---
slug: /guide/pagamenti-online/plugin-e-commerce/woocommerce
sidebar_position: 1
description: "Installa e configura il plugin gratuito Voucherly per WooCommerce: setup WordPress, configurazione API key, rimborsi e supporto ai Checkout Blocks."
keywords:
  - Voucherly WooCommerce
  - plugin WooCommerce
  - pagamento WordPress
  - buoni pasto
  - API key
  - Checkout Blocks
---

# WooCommerce

Manuale tecnico del plugin gratuito di Voucherly per la piattaforma e-commerce WooCommerce.

## Prerequisiti

- Leggi **[Come iniziare con un account Voucherly](/guide/inizia-a-integrare)**.
- **WordPress** 5.0 o superiore.
- **PHP** 5.6 o superiore.

## Download

- Da [Github](https://github.com/voucherly/voucherly-woocommerce) (clicca [qui](https://github.com/voucherly/voucherly-woocommerce/releases/latest/download/voucherly-woocommerce.zip) per scaricare l'ultima release).
- Dal [Marketplace WordPress](https://wordpress.org/plugins/voucherly/).

## Installazione

:::warning
Ti consigliamo di installare prima il plugin in un ambiente di test, seguendo la procedura di installazione di WooCommerce. Crea sempre un backup.
:::

Ci sono due modi per installare il plugin Voucherly:

### 1. Installazione da WordPress

1. Accedi al backend di WooCommerce.
2. Vai su **Plugins > Add new**.
3. Cerca **Voucherly**.
4. Per il plugin Voucherly per WooCommerce, clicca **Install now > Activate**.

### 2. Installazione manuale

1. Clicca il pulsante **Download** qui sopra.
2. Accedi al backend di WooCommerce.
3. Vai su **Plugins > Add new**.
4. Clicca **Browse file**.
5. Carica il file `voucherly-woocommerce.zip`.

## Configurazione

1. Accedi alla Dashboard.
1. Vai su **Sviluppatori > [API keys](https://dashboard.voucherly.it/Developer/ApiKey)**:
   - Ottieni la tua secret key (chiave segreta).
1. Accedi al backend di WooCommerce.
1. Vai su **WooCommerce > Settings > Payments > Voucherly**:
   - Inserisci la tua API key.
   - Modifica le tue impostazioni.
   - Clicca **Save changes**.
1. Vai su **WooCommerce > Settings > Payments**:
   - Abilita Voucherly come metodo di pagamento.

## Guida all'uso

### Rimborsi

Puoi effettuare rimborsi completi direttamente dalla dashboard di WooCommerce.

### Checkout

Il plugin supporta il checkout di WooCommerce ed è compatibile con la maggior parte dei temi premium, a meno che tu non abbia un checkout personalizzato.

#### WooCommerce Checkout Blocks

Puoi usare i Checkout Blocks per WooCommerce per personalizzare il tuo checkout.

### Punto vendita

Se il tuo e-commerce vende per più punti vendita, ad esempio con il ritiro in negozio, puoi assegnare ogni pagamento al punto vendita dell'ordine. Voucherly lo usa nei report per punto vendita e per scegliere gli account del gateway di pagamento di quel punto vendita, se la tua API key non ha una configurazione propria: vedi [Configurazione per punto vendita](../../about/resources/payment-gateways/per-store-configuration.md).

WooCommerce non sa quale punto vendita ha scelto il cliente: lo sa il tema o il plugin che gestisce la scelta del negozio. Per questo il plugin Voucherly chiede il punto vendita con il filtro `voucherly_payment_store`, che lo sviluppatore del tuo sito aggiunge, ad esempio nel `functions.php` del tema.

Il filtro riceve `null` e l'ordine WooCommerce, e restituisce uno di questi valori:

- Un oggetto `VoucherlyApi\Request\CreatePaymentRequestStore`, con i tuoi identificativi del negozio in `externalId1` ed `externalId2`, ad esempio il codice del negozio nel tuo gestionale, e il `name`. Se nessun punto vendita Voucherly ha quegli identificativi, Voucherly lo crea con quel nome.
- L'ID di un punto vendita Voucherly, nella forma `sto_01jkqh8ksaeszr3kme0vcq0hbz`.

Con qualsiasi altro valore il pagamento viene creato senza punto vendita. Sono i campi `store` e `storeId` di [Create a Payment](/api/webapi/create-payment).

```php
add_filter('voucherly_payment_store', function ($store, $order) {
    $store = new \VoucherlyApi\Request\CreatePaymentRequestStore();
    $store->externalId1 = 'MI01';
    $store->name = 'Milano Centro';

    return $store;
}, 10, 2);
```

:::info
Con una publishable key (chiave pubblicabile) il cliente paga nella pagina di checkout e il pagamento viene creato prima dell'ordine. In quel caso il filtro riceve `null` al posto dell'ordine e il punto vendita va letto dalla sessione del cliente, ad esempio dal cookie in cui il tuo plugin salva il negozio scelto.

Se il cliente cambia negozio prima di pagare, il plugin sposta il pagamento sul nuovo punto vendita e il checkout mostra i metodi di pagamento della sua configurazione. Dopo un pagamento parziale il punto vendita non cambia più.
:::

### Aggiornamenti

Puoi aggiornare il plugin dal tuo backend e dal marketplace del CMS, oppure via SFTP.

:::warning
Assicurati di avere un backup del tuo ambiente di produzione e di testare il plugin in un ambiente di staging.
:::

:::info support

- Scrivi a support@voucherly.it.
- Crea una issue tecnica su [GitHub](https://github.com/voucherly/voucherly-woocommerce/issues/new).
- Invia una richiesta di supporto su [voucherly.it/contattaci](https://voucherly.it/contattaci).
- Consulta [Voucherly WooCommerce](https://voucherly.it/soluzioni/plugin/woocommerce) per ulteriori informazioni.
:::
