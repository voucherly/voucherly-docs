---
slug: /guide/pagamenti-online/plugin-e-commerce/shopify
sidebar_position: 3
description: "Collega Voucherly a Shopify: crea un'app nel Dev Dashboard, installala sul negozio e aggiungi un metodo di pagamento manuale per accettare buoni pasto."
keywords:
  - Voucherly Shopify
  - plugin Shopify
  - pagamento Shopify
  - Dev Dashboard Shopify
  - buoni pasto
  - metodo di pagamento manuale
---

# Shopify

Manuale tecnico del plugin gratuito di Voucherly per la piattaforma e-commerce Shopify.

:::warning
Shopify non consente l'integrazione diretta di metodi di pagamento esterni all'interno del suo processo di checkout. Pertanto, i pagamenti tramite Voucherly vengono gestiti in modo asincrono. Consulta [Checkout](#checkout) per ulteriori informazioni.
:::

## Prerequisiti

- Leggi **[Come iniziare con un account Voucherly](/guide/inizia-a-integrare)**.

## Configurazione

Voucherly entra nel tuo negozio con un'app che crei tu, nel Dev Dashboard di Shopify. Dal 1° gennaio 2026 Shopify non consente più di creare app personalizzate dall'admin del negozio: se hai collegato Voucherly prima di quella data, la tua app continua a funzionare, vedi [App creata dall'admin prima del 2026](#app-creata-dalladmin-prima-del-2026).

Per creare l'app ti serve il ruolo **App developer**, oppure essere proprietario o amministratore dell'organizzazione Shopify. Un collaboratore non accede al Dev Dashboard.

### Shopify

1. Accedi all'admin di Shopify e apri il Dev Dashboard: vai su **Settings > Apps** e clicca **Develop apps**.
2. [Crea l'app](https://shopify.dev/docs/apps/build/dev-dashboard/create-apps-using-dev-dashboard).
    - In **Apps** clicca **Create app**, in alto a destra.
    - Scegli **Start from Dev Dashboard**, dai un nome all'app, per esempio *Voucherly*, e clicca **Create**.
3. Configura gli scope e rilascia la versione.
    - Nella pagina **Versions** compila **App URL** con l'indirizzo che preferisci, per esempio `https://voucherly.it`: l'app non ha pagine sue. Lascia vuoto **Allowed redirection URL(s)**.
    - In **Scopes** inserisci `read_orders`, `write_orders` e `read_products`.
    - Clicca **Release**.
4. Installa l'app sul negozio.
    - Nella scheda **Installs** dell'app clicca **Install app**.
    - Scegli il tuo negozio e clicca **Install**.
5. Copia le credenziali.
    - Apri **Settings** dell'app.
    - Copia il **Client ID** e il **Client secret**.
6. [Crea un metodo di pagamento manuale personalizzato](https://help.shopify.com/it/manual/payments/manual-payments#crea-un-metodo-di-pagamento-manuale-personalizzato).
    - Vai su **Settings > Payments**.
    - Nella sezione **Manual payment methods**, seleziona **Create custom payment method**.
    - In **Custom payment method name**, inserisci il nome del tuo metodo di pagamento. Il metodo di pagamento non deve necessariamente chiamarsi "Voucherly", ma deve includere la parola "Voucherly". Per esempio *Buoni Pasto - Paga con Voucherly*.
    - Valuta di arricchire la sezione del metodo di pagamento aggiungendo una nota relativa al flusso di pagamento. Questo può aiutare a rendere il processo più chiaro per i tuoi clienti. Per esempio:
        - In **Additional details**, *Dopo aver cliccato "Paga ora", riceverai una mail con le istruzioni per il pagamento*.
        - In **Payment instructions**, *Ti è stata inviata una mail contenente le istruzioni per il pagamento. Clicca sul link ricevuto e completa l'acquisto in modo sicuro su Voucherly*.

7. Vai su **Settings > Domains** e ottieni l'URL del tuo negozio Shopify, nel formato mydomain.myshopify.com.
8. (facoltativo) Per impostazione predefinita, l'intero importo dell'ordine sarà pagabile con i buoni. Per limitare i pagamenti tramite buoni solo a determinati prodotti, assegna loro un tag dedicato (*Food Product Tag*).

### Voucherly

1. Accedi alla Dashboard.
2. Vai su **Impostazioni** > **Attività** > **[Integrazioni](https://dashboard.voucherly.it/merchant/integrations)** e clicca su Shopify:
    - Clicca su ⚙️ accanto a *Parametri*.
    - Inserisci **Shopify URL**, **Client ID**, **Client secret** e, se lo usi, il **Food Product Tag**.
    - Clicca **Modifica**.
3. Clicca **Attiva**. Voucherly controlla le credenziali e si iscrive alle modifiche degli ordini del negozio: se qualcosa non va, il messaggio ti dice cosa correggere.

### App creata dall'admin prima del 2026

Un'app creata dall'admin del negozio prima del 1° gennaio 2026 continua a funzionare con le credenziali che hai già inserito: l'**Admin API access token** e l'**API secret key**. Non devi cambiare nulla.

Se un giorno passi a un'app del Dev Dashboard, inserisci **Client ID** e **Client secret**: quando ci sono, Voucherly usa quelli.

## Guida all'uso

### Checkout

Shopify utilizza un processo di checkout standard che non supporta direttamente i metodi di pagamento esterni. Per questo motivo, i pagamenti con Voucherly vengono elaborati al di fuori del flusso di checkout:

- Durante il checkout, il cliente seleziona Voucherly come metodo di pagamento.
- Il cliente riceve automaticamente un'email contenente un link di pagamento.
- Cliccando sul link, il cliente viene reindirizzato a Voucherly.
- Il cliente completa il pagamento su Voucherly.
- Una volta completato il pagamento, l'ordine Shopify viene automaticamente contrassegnato come pagato e il cliente torna alla pagina dello stato dell'ordine.

Sul piano Basic Shopify non dà alle app email e telefono del cliente, quindi il link non parte da solo. Trovi il pagamento nella Dashboard, in **Pagamenti**, cercando il nome dell'ordine (per esempio `#1234`), e da lì copi il link da mandare al cliente.

:::info support

- Scrivi a support@voucherly.it.
- Invia una richiesta di supporto su [voucherly.it/contattaci](https://voucherly.it/contattaci).
- Consulta [Voucherly Shopify](https://voucherly.it/soluzioni/plugin/shopify) per ulteriori informazioni.
:::
