---
slug: /guide/pagamenti-online/components/riferimento
title: Riferimento di Voucherly.js
sidebar_label: Riferimento di Voucherly.js
sidebar_position: 2
description: "Riferimento di Voucherly.js: come includerlo, le opzioni del Payment Component e dell'Express Checkout Component, il redirect dopo il pagamento, la modalità popup, callback, metodi, errori e versionamento."
keywords:
  - Voucherly.js
  - Voucherly Components
  - riferimento JavaScript
  - Voucherly.init
  - redirect dopo il pagamento
  - modalità popup
  - aspetto
  - callback
  - modulo di pagamento incorporato
---

# Riferimento di Voucherly.js

Voucherly.js è la libreria che mostra i [Voucherly Components](./index.md) nella tua pagina. Espone un solo oggetto globale, `Voucherly`, descritto qui. Gli importi sono sempre interi in centesimi.

## Includere Voucherly.js

```html
<script src="https://js.voucherly.it/embed/v1/voucherly.js"></script>
```

Oppure, con npm, attraverso il pacchetto loader:

```sh
npm install @voucherly/voucherly-js
```

```js
import { loadVoucherly } from "@voucherly/voucherly-js";

const Voucherly = await loadVoucherly();
```

`loadVoucherly()` inietta lo script una sola volta — le chiamate successive condividono la stessa promise — e risolve con l'oggetto globale `Voucherly`. Risolve con `null` dove non esiste `window`, quindi può essere chiamata durante il rendering lato server. Il pacchetto contiene il loader e i tipi TypeScript, non Voucherly.js.

Carica Voucherly.js solo da `js.voucherly.it`: non includerlo nel tuo bundle e non servirne una copia dal tuo dominio.

### Versionamento

La versione è il segmento nel percorso, `v1`. Una versione riceve aggiornamenti retrocompatibili in continuo — nuovi metodi di pagamento, correzioni, miglioramenti — senza alcuna modifica alla tua integrazione; il file resta nella cache dei browser per cinque minuti, quindi un aggiornamento raggiunge i tuoi clienti in pochi minuti. Una modifica che romperebbe un'integrazione esistente esce su un nuovo percorso, `/embed/v2/`, e la versione precedente continua a funzionare.

Ogni major del pacchetto npm carica una versione di Voucherly.js; i due numeri sono indipendenti, e questa tabella è la corrispondenza:

| `@voucherly/voucherly-js` | Voucherly.js |
| --- | --- |
| `2.x` | `https://js.voucherly.it/embed/v1/voucherly.js` |

## Voucherly.init(options, componentOptions)

Mostra il Payment Component nel contenitore. Chiamarla di nuovo sostituisce il componente.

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

Lo stesso oggetto è accettato da `Voucherly.init` e da `Voucherly.initExpress`.

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| `publicKey` | `string` (**obbligatorio**) | La publishable key (chiave pubblicabile) del tuo account merchant, `pk_live_…` o `pk_sand_…`. Decide l'ambiente: una chiave `pk_sand_` mostra i Payment sandbox, una chiave `pk_live_` quelli live. Una secret key (`sk_`) o una restricted key (`rk_`) genera un'eccezione. |
| `paymentId` | `string` (**obbligatorio**) | L'`id` del Payment creato con [Create a Payment](/api/webapi/create-payment), `pay_…`. Il Payment deve appartenere al merchant della chiave. |
| `containerId` | `string` (**obbligatorio**) | L'`id` dell'elemento in cui il componente viene mostrato. Il suo contenuto viene sostituito. |
| `redirect` | `"always"` \| `"if_required"` | Cosa fa la tua pagina quando il Payment si chiude. `always` (default) la manda sul `redirectOkUrl` o sul `redirectKoUrl` del Payment; `if_required` la lascia dov'è e fa scattare `onPaymentComplete` o `onPaymentError`. Vedi [Redirect dopo il pagamento](#redirect-dopo-il-pagamento). |
| `returnUrl` | `string` | La pagina su cui il cliente torna dopo un metodo di pagamento con redirect, per finire di pagare nel componente. Il default è l'URL corrente della pagina. Deve essere un URL assoluto del tuo sito, e quella pagina deve montare il componente con lo stesso `paymentId`. Non è la pagina di esito del Payment. |
| `onReady` | `function` | Vedi [Callback](#callback). |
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

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| `appearance.variables` | `object` | Colori, font e raggio del componente. Vedi [Aspetto](#aspetto). |
| `paymentGateways.wallets.applePay` | `"auto"` \| `"never"` | `auto` (default) mostra Apple Pay se il browser del cliente può pagarci. `never` lo nasconde. |
| `paymentGateways.wallets.googlePay` | `"auto"` \| `"never"` | `auto` (default) mostra Google Pay se il browser del cliente può pagarci. `never` lo nasconde. |
| `paymentGateways.voucherlyCustoms.wallet.show` | `"auto"` \| `"never"` | Il credito personale del cliente. `auto` (default) lo mostra quando lo hai attivato, `never` lo nasconde, ricarica compresa. |
| `paymentGateways.voucherlyCustoms.wallet.topUp` | `"auto"` \| `"never"` | `auto` (default) permette al cliente di ricaricare il credito personale, se lo hai attivato. `never` toglie la ricarica e lascia il credito da spendere. |
| `paymentGateways.voucherlyCustoms.prepaid.show` | `"auto"` \| `"never"` | La quota prepagata del cliente, con gli stessi valori di `wallet.show`. |
| `paymentGateways.voucherlyCustoms.manual.show` | `"auto"` \| `"never"` | `auto` (default) mostra i metodi manuali che hai attivato per il checkout, come il contante alla cassa. `never` li nasconde. |
| `paymentGateways.savedPaymentMethods.show` | `"auto"` \| `"never"` | `auto` (default) mostra le carte e i conti salvati del cliente, sopra i metodi nuovi. `never` li nasconde, per un checkout che li elenca da sé: [`Voucherly.submit({ customerPaymentMethodId })`](#pagare-una-carta-salvata-scelta-nella-tua-pagina) paga comunque quello scelto lì. |
| `paymentGateways.savedPaymentMethods.remove` | `"auto"` \| `"never"` | `auto` (default) permette al cliente di eliminare un metodo di pagamento salvato. `never` lo nasconde. |
| `paymentGateways.savedPaymentMethods.save` | `"auto"` \| `"never"` | `auto` (default) offre al cliente di salvare una carta o un conto nuovo per la volta dopo. `never` toglie la proposta: usalo per un ospite, il cui Payment non porta un `customerId` che il tuo sito conserva, perché il metodo salvato non gli verrebbe più riproposto. |
| `paymentGateways.allowed` | `string[]` \| `null` | Mostra solo i metodi elencati. Una voce può essere l'`id` di un gateway restituito da `GET /v1/payment_gateways` (per esempio `STRIPE`), con tutte le sue modalità. Può essere una sola modalità, con l'`id` del gateway, i due punti e il `code` che restituisce `include=Methods` (per esempio `STRIPE:cards` per le carte senza Apple Pay e Google Pay, o `SATISPY:digital`). Oppure un tipo, che prende tutti i metodi di quel tipo, come `MealVoucher` per una sola voce con tutti i buoni pasto. Serve quando il tuo checkout ha una voce per ogni metodo: monti il componente nella voce scelta, limitato a quel metodo. Il limite vale anche dopo un pagamento parziale, e il cliente paga il resto da un'altra voce del tuo checkout. Una voce che non può pagare quello che resta mostra un messaggio, per esempio quella dei buoni pasto quando la loro quota è esaurita, quindi nascondi quella dei buoni quando `foodAmount` meno `paidVoucherAmount` è zero. Con un solo metodo rimasto, il componente lo apre già. Default `null`, nessun limite. Per cambiare gateway sullo stesso pagamento usa [`Voucherly.configure`](#voucherlyconfigurename-options). |
| `layout` | `string` \| `object` | Come si dispongono i metodi. Vedi [Layout](#layout). |
| `showSubmitButton` | `boolean` | Se il componente mostra il proprio pulsante di pagamento. Default `true`. Con `false`, invia il modulo dalla tua pagina con [`Voucherly.submit()`](#voucherlysubmit). |
| `showProviderButtons` | `boolean` | Se il componente mostra il pulsante di pagamento del provider, come quello di PayPal, al posto del proprio per il suo metodo. Default uguale a `showSubmitButton`. Con `showSubmitButton: false` e questa a `true`, nascondi il tuo pulsante mentre [`onMethodChange`](#onmethodchangeevent) dice `ownButton: true`. |
| `locked` | `boolean` | Con `true` nessun pagamento parte dal componente, Apple Pay e Google Pay compresi, e Voucherly.js chiama [`onLockedAttempt`](#onlockedattemptevent). Default `false`. Tienilo aggiornato con [`Voucherly.configure`](#voucherlyconfigurename-options) finché nella tua pagina manca qualcosa, per esempio l'accettazione dei tuoi termini. |

Apple Pay e Google Pay richiedono inoltre un gateway con il supporto ai wallet attivo sul tuo account. Quando nella stessa pagina c'è l'Express Checkout Component, il Payment Component non li mostra, qualunque cosa dica `paymentGateways.wallets`: sono già nella riga express. Allo stesso modo il Payment Component non mostra credito personale e quota prepagata quando la riga express li mostra, cioè quando coprono l'intero importo residuo.

### Layout

Il componente mostra in cima credito personale e quota prepagata, poi i buoni pasto in un gruppo che si apre, poi Apple Pay e Google Pay come pulsanti, poi i metodi di pagamento salvati del cliente e infine gli altri metodi, di cui si vedono i primi e gli altri restano dietro la riga «Altri metodi di pagamento».

`layout` accetta il tipo come stringa, `"auto"` (default) o `"list"`, oppure un oggetto. Con `auto` sceglie Voucherly, e oggi vale `list`. Vale dal montaggio: per cambiarlo monta di nuovo il componente.

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| `type` | `"auto"` \| `"list"` | Default `auto`. |
| `radios` | `"auto"` \| `"always"` \| `"never"` \| `"if_multiple"` | Il pulsante di scelta di ogni riga. `auto` (default) e `always` lo mostrano, `never` lo nasconde, `if_multiple` lo mostra solo quando il componente offre più di un metodo. Senza il pulsante la riga scelta resta evidenziata. |
| `header` | `"auto"` \| `"always"` \| `"never"` | Nome, logo e intestazione del gruppo quando resta un metodo solo, per un checkout che ha già una voce con il suo nome. `auto` (default) li toglie quando `paymentGateways.allowed` lascia una sola riga o solo i buoni pasto, che restano righe da scegliere e perdono solo l'intestazione del gruppo. `never` li toglie ogni volta che resta un metodo solo, `always` li tiene. Quanto si può pagare con i buoni, che l'intestazione del gruppo mostrava, lo restituisce [`Voucherly.getMealVoucherSummary`](#voucherlygetmealvouchersummary). |
| `paymentGatewayLogoPosition` | `"start"` \| `"end"` | Dove sta il logo del metodo nella sua riga: `start` subito dopo il pulsante di scelta, `end` (default) in fondo. |
| `visibleItemsCount` | `number` | Quanti degli altri metodi si vedono prima della riga «Altri metodi di pagamento». Default `4`; `0` li mostra tutti. |

```js
Voucherly.init({ publicKey, paymentId, containerId: "voucherly-payment" }, {
    layout: { type: "list", radios: "if_multiple", visibleItemsCount: 0 },
});
```

Un valore non supportato genera un'eccezione alla chiamata di `Voucherly.init`.

### Redirect dopo il pagamento

`redirect` decide cosa fa la tua pagina quando il Payment si chiude. Funziona allo stesso modo inline e in modalità popup, e per entrambi i componenti.

| Valore | Quando il Payment si chiude |
| --- | --- |
| `always` (default) | Voucherly.js manda la tua pagina sul `redirectOkUrl` del Payment se è stato pagato, sul suo `redirectKoUrl` altrimenti. Né `onPaymentComplete` né `onPaymentError` vengono chiamate per il Payment chiuso. |
| `if_required` | La tua pagina resta dov'è, e `onPaymentComplete` o `onPaymentError` riceve l'esito. La pagina viene lasciata solo quando un metodo di pagamento lo richiede: inline, per un metodo con redirect; in modalità popup, mai. |

L'esito viaggia nella query string del redirect, con gli stessi parametri dell'[Hosted Checkout](/guide/pagamenti-online/hosted-checkout#3-mostra-una-pagina-di-successo): `success` (`OK` o `KO`), `status`, `paymentId`, `referenceId`, `amount`, `customerId` e `tenant`. Usali per decidere cosa mostrare, e controlla il Payment dal tuo server prima di evadere l'ordine.

Con `always`:

- **Il Payment deve avere sia `redirectOkUrl` sia `redirectKoUrl`.** Create a Payment li richiede, quindi un Payment senza è stato creato in un altro modo: il componente non viene mostrato, e `onPaymentError` riceve [`redirect_url_missing`](#errori) appena chiami `Voucherly.init`, prima che il cliente paghi.
- **Un Payment già chiuso quando il componente viene montato non viene reindirizzato**: scatta `onPaymentComplete` o `onPaymentError`, come con `if_required`. La pagina che monta il componente può quindi essere anche la tua pagina di esito, senza un ciclo di redirect.
- **Le callback di un Payment aperto vengono comunque chiamate**: `onPaymentPartialComplete` dopo un pagamento parziale, e `onPaymentError` per una transazione fallita che il cliente può riprovare.
- **`onRedirect` non c'entra**: gestisce la navigazione verso la pagina di un provider durante il pagamento, non il redirect alla fine.
- Inline, dopo un metodo con redirect, il cliente torna prima sulla tua pagina: il componente carica il Payment chiuso, e solo allora Voucherly.js manda la pagina sull'URL di esito.

### Modalità popup

Con `displayMode: "popup"`, `Voucherly.init` non mostra nulla nella tua pagina: [`Voucherly.submit()`](#voucherlysubmit) apre il checkout Voucherly in una finestra popup sopra di essa. I metodi di pagamento con redirect restano dentro il popup, e quando il Payment si chiude il popup si chiude e [`redirect`](#redirect-dopo-il-pagamento) si applica come inline.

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

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| `displayMode` | `"inline"` \| `"popup"` | `inline` (default) mostra il componente in `containerId`. `popup` lo apre in una finestra a `Voucherly.submit()`. |
| `publicKey` | `string` (**obbligatorio**) | Come in [options](#options). |
| `paymentId` | `string` (**obbligatorio**) | Come in [options](#options). |
| `redirect` | `"always"` \| `"if_required"` | Come in [options](#options). |
| `overlay` | `boolean` | Oscura la tua pagina finché il popup è aperto, con un pulsante per riportare il popup in primo piano e uno per chiuderlo. Default `true`. Con `false`, mostra un tuo stato di attesa a partire da `onPopupOpened` e `onPopupClosed`. |
| `onPaymentComplete` | `function` | Vedi [Callback](#callback). |
| `onPaymentPartialComplete` | `function` | |
| `onPaymentError` | `function` | |
| `onPopupOpened` | `function` | |
| `onPopupClosed` | `function` | |

In modalità popup:

- `containerId` e `returnUrl` non si usano, e `onReady`, `onResize` e `onRedirect` non vengono mai chiamate.
- `componentOptions` viene ignorato, con un avviso nella console: il popup mostra la pagina di checkout Voucherly, quindi `appearance` non si applica.
- Subito dopo `Voucherly.init`, Voucherly.js controlla il Payment: un Payment già chiuso fa scattare `onPaymentComplete` o `onPaymentError`, e una chiave non accettata, o un Payment senza gli URL richiesti da `redirect: "always"`, fa scattare `onPaymentError` con un [codice](#errori), prima che il cliente clicchi qualsiasi cosa.
- Quando il Payment si chiude, il popup si chiude da solo, appena Voucherly.js o il popup se ne accorgono, e l'overlay resta finché il popup non c'è più. Il cliente può anche annullare il Payment dal popup: si chiude senza successo e segue la stessa strada.
- Il popup vale solo per il Payment Component. L'Express Checkout Component viene sempre mostrato nel suo contenitore, e può stare nella stessa pagina; in quel caso Apple Pay e Google Pay compaiono sia nella riga express sia nel popup.
- Se la tua pagina si ricarica mentre il popup è aperto, chiama di nuovo `Voucherly.init` con lo stesso `paymentId`: Voucherly.js continua a seguire il Payment per 30 minuti dall'apertura del popup, e `Voucherly.submit()` riporta in primo piano lo stesso popup invece di aprirne un altro.
- Il popup si apre sul dominio di checkout del tuo account, il tuo dominio custom se ne hai uno, quindi può essere un'origine diversa da quella dello script.
- Sui browser mobile il popup si apre come una nuova scheda. Un browser può impedire al popup di chiudersi da solo, per esempio dopo le pagine di alcuni provider: il popup chiede allora al cliente di chiuderlo, e la tua pagina prosegue normalmente.

## Voucherly.initExpress(options, componentOptions)

Mostra l'Express Checkout Component: i pulsanti dei metodi di pagamento che completano il Payment in un gesto. Accetta le stesse `options` di `Voucherly.init` e le proprie `componentOptions`. Quando entrambi i componenti sono nella pagina, passa loro lo stesso `redirect` e le stesse callback: l'esito viene gestito una volta sola, qualunque componente chiuda il Payment.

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

L'Express chiama `onReady({ height, empty })` una volta per caricamento, quando i suoi pulsanti sono disegnati, il che per l'express di un provider può richiedere un paio di secondi. Con `empty: true` su questo dispositivo non c'è niente con cui pagare, per esempio `paymentGateways.allowed: ["APLPAY"]` in Chrome, o l'express di un provider che non disegna nessun pulsante: l'iframe è allora alto 0px, e al suo posto puoi mostrare un tuo messaggio o un altro metodo di pagamento.

### componentOptions

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| `appearance.variables` | `object` | Vedi [Aspetto](#aspetto). |
| `buttonHeight` | `number` | Altezza dei pulsanti Apple Pay e Google Pay, in pixel. |
| `buttonType.applePay` | `string` | Etichetta del pulsante Apple Pay: `"buy"` (default), `"pay"`, `"plain"` o un altro tipo supportato da Apple Pay. |
| `buttonType.googlePay` | `string` | Etichetta del pulsante Google Pay: `"buy"` (default), `"pay"`, `"plain"` o un altro tipo supportato da Google Pay. |
| `paymentGateways.wallets.applePay` | `"auto"` \| `"never"` | `auto` (default) mostra il pulsante Apple Pay se il browser del cliente può pagarci. `never` lo nasconde. |
| `paymentGateways.wallets.googlePay` | `"auto"` \| `"never"` | `auto` (default) mostra il pulsante Google Pay se il browser del cliente può pagarci. `never` lo nasconde. |
| `paymentGateways.voucherlyCustoms.wallet.show` | `"auto"` \| `"never"` | Il credito personale del cliente. `auto` (default) lo mostra solo quando copre l'intero importo residuo: un pagamento parziale resta nel Payment Component. `never` lo nasconde. L'Express non offre la ricarica. |
| `paymentGateways.voucherlyCustoms.prepaid.show` | `"auto"` \| `"never"` | La quota prepagata del cliente, con gli stessi valori. |
| `paymentGateways.allowed` | `string[]` \| `null` | Mostra solo i metodi elencati, con le stesse voci del Payment Component. |

## Voucherly.initFiscalDocuments(options, componentOptions)

Mostra l'elemento scontrino e fattura: l'email per lo scontrino e la richiesta della fattura, come le hai impostate in Voucherly, uguali a quelle della pagina di pagamento di Voucherly. I `billingDetails` che hai mandato creando il Payment sono già nei campi, e il cliente li corregge. Mettilo nel tuo checkout, di solito sopra il Payment Component, sullo stesso Payment.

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

Finché manca qualcosa che hai reso obbligatorio, come i dati di fatturazione con la fattura chiesta per ogni pagamento o l'email dello scontrino, nessun pagamento della pagina parte: Payment Component ed Express restano bloccati, Apple Pay e Google Pay compresi, [`onLockedAttempt`](#onlockedattemptevent) riceve `blockedBy: "fiscalDocuments"` e [`Voucherly.submit()`](#voucherlysubmit) risponde `locked`. L'elemento porta il cliente a quello che manca. Quando il cliente salva, i componenti si sbloccano senza ricaricare la pagina. Il blocco si somma al tuo `locked`, che resta com'è.

L'elemento blocca i pagamenti anche finché non è disegnato. Se non si può disegnare chiama `onError` e non blocca più nulla, ma Voucherly rifiuta comunque il pagamento di un Payment la cui fattura non ha i dati. Non mostra nulla, e non blocca nulla, se non emetti né scontrino né fattura.

### options

| Parametro | Tipo | Obbligatorio | Descrizione |
| --- | --- | --- | --- |
| `publicKey` | `string` | sì | La chiave pubblicabile, `pk_live_…` o `pk_sand_…`. |
| `paymentId` | `string` | sì | Lo stesso Payment del Payment Component, `pay_…`. |
| `containerId` | `string` | sì | L'id dell'elemento della pagina in cui mostrarlo. |
| `onReady` | `function` | | Chiamata una volta, a elemento disegnato, con `{ blocker, complete, empty }`. |
| `onChange` | `function` | | Chiamata con `{ blocker, complete }` quando cambia quello che manca, per esempio quando il cliente salva i dati di fatturazione. |
| `onResize` | `function` | | Chiamata con l'altezza, quando si assesta. |
| `onError` | `function` | | Chiamata con `{ code }` quando l'elemento non si può disegnare. |

| Campo | Tipo | Descrizione |
| --- | --- | --- |
| `blocker` | `string` | Quello che manca prima di pagare: `"receipt_email"` l'email dello scontrino, `"invoice"` i dati della fattura, `"none"` niente. |
| `complete` | `boolean` | `true` quando niente blocca il pagamento. |
| `empty` | `boolean` | Solo in `onReady`: `true` quando l'elemento non ha niente da chiedere, e puoi nascondere il suo contenitore. |

### componentOptions

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| `appearance.variables` | `object` | Vedi [Aspetto](#aspetto). |

## Voucherly.paymentMessages(options)

Mostra il messaggio ufficiale di ogni gateway a rate attivo sul tuo account — Paga in 3 rate di PayPal, Klarna, Scalapay, HeyLight, Floa — e per Younited Pay, che un messaggio suo non ce l'ha, un riquadro disegnato da Voucherly con i numeri di Younited, uno sotto l'altro, così il cliente vede «3 rate senza interessi da 15 €» prima di scegliere come pagare. Non serve un Payment: mettilo nella scheda di un prodotto, nel carrello o accanto a qualunque prezzo.

```js
const messages = Voucherly.paymentMessages({
    publicKey: "pk_live_…",
    container: "#paga-a-rate",
    amount: 4500,
    currency: "EUR",
});

messages.update({ amount: 6000 });
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| `publicKey` | `string` | La tua chiave pubblica, `pk_live_…` o `pk_sand_…`. |
| `container` | `string` \| `HTMLElement` | Dove vanno i messaggi: un selettore CSS o l'elemento stesso. Mettilo vicino al prezzo che descrive, come chiedono tutti i provider. |
| `amount` | `number` | Il prezzo, in centesimi. |
| `currency` | `string` | Di default `EUR`. |

Restituisce un oggetto con due metodi: `update({ amount })` cambia il prezzo e raggruppa i cambi ravvicinati, così può seguire un campo mentre il cliente scrive; `destroy()` toglie i messaggi.

- **Il testo è del provider.** Ogni messaggio è il componente del provider, con il suo «scopri di più»: Voucherly non aggiunge testo e non ne cambia lo stile.
- **Non si carica niente che non serva.** Lo script di un provider si carica solo quando il gateway è attivo sul tuo account e l'importo sta nella sua soglia. Se non ce n'è nessuno, il contenitore resta vuoto.
- **Cosa serve a ogni gateway.** PayPal usa il client ID che ha già. Klarna vuole il client ID del Web SDK di Klarna, dalla sezione On-site messaging del portale Klarna, e lì vanno autorizzati tutti i domini in cui compare il messaggio. Scalapay vuole il merchant token della sezione Developer del Merchant Portal di Scalapay. HeyLight mostra la Dilazione senza altro; il Finanziamento compare solo con la chiave pubblica e il codice tabella che ti dà HeyLight. Floa non chiede niente in più: le rate le calcola Voucherly con il tuo account Floa. Lo stesso vale per Younited Pay, con il tuo account Younited. Li aggiungi nella configurazione del gateway nella Dashboard.
- **Consenso.** Gli script dei provider possono salvare dati nel browser del cliente: Klarna, per esempio, tiene una sessione nel local storage. Se il tuo sito chiede il consenso ai cookie, chiama `Voucherly.paymentMessages` dopo che il cliente lo ha dato.
- **Content Security Policy.** Aggiungi `https://api.voucherly.it` a `connect-src`, e gli host dei provider che usi: `*.paypal.com` e `*.paypalobjects.com` per PayPal, `js.klarna.com` in `script-src` e `https://*.klarna.com` in `frame-src` per Klarna, `cdn.scalapay.com` per Scalapay. Per HeyLight `upstream.heidipay.com` in `script-src`, `connect-src`, `font-src` e `frame-src`, `fonts.googleapis.com` in `style-src`, `fonts.gstatic.com` in `font-src`, `storage.googleapis.com` in `img-src` e `'unsafe-inline'` in `script-src` e `style-src`, perché il suo messaggio ha script inline e un gestore di clic inline. Per Floa `widget.floa.com` in `script-src` e `img-src` e `'unsafe-inline'` in `style-src`. Younited Pay non chiede niente in più. PayPal non disegna i suoi messaggi sulle pagine servite in HTTP.

## Aspetto

Il componente parte dal tuo branding nella Dashboard: colori, font e raggio. `appearance.variables` lo sostituisce, una variabile alla volta. Ogni valore è un valore CSS, passato come stringa.

| Variabile | Default | Si applica a |
| --- | --- | --- |
| `colorPrimary` | Il tuo colore primario | Pulsante di pagamento, metodo selezionato, anello di focus |
| `colorPrimaryHover` | Il colore primario, appena trasparente | Pulsante di pagamento al passaggio del mouse |
| `colorPrimaryText` | Nero o bianco, quello che si legge meglio sul primario | Testo sul colore primario |
| `colorText` | Dal tuo branding | Testo |
| `colorTextMuted` | Dal tuo branding | Testo secondario e suggerimenti |
| `colorBackground` | `#ffffff` | Sfondo dei metodi |
| `colorBorder` | Dal tuo branding | Bordi dei metodi e dei campi |
| `colorDanger` | Un rosso | Messaggi di errore |
| `borderRadius` | Il tuo raggio | Raggio di schede, campi e pulsanti |
| `fontFamily` | Il font del testo del tuo branding | Testo |
| `fontFamilyHeading` | Il font dei titoli del tuo branding | Titoli |
| `fontSize` | `16px` | Dimensione base: tutto il componente si scala con lei |

Quando passi solo `colorPrimary`, lo sfondo della selezione e il testo sul pulsante lo seguono.

Il componente le imposta al caricamento; per cambiarle in seguito usa [`Voucherly.configure`](#voucherlyconfigurename-options). I font del tuo branding li carica il componente; un altro `fontFamily` può indicare solo font installati sul dispositivo del cliente, perché il componente non può caricare i web font della tua pagina, quindi chiudi l'elenco con una famiglia generica.

## Callback

Ogni callback è facoltativa. Si passano in `options` e ricevono oggetti semplici.

### onReady(event)

Il componente è stato mostrato ed è interattivo.

| Campo | Tipo | Descrizione |
| --- | --- | --- |
| `height` | `number` | Solo per l'Express Checkout Component: altezza in pixel dei pulsanti disegnati, già applicata al suo iframe; i cambi successivi arrivano da `onResize`. Il Payment Component prende la sua altezza nella pagina da solo. |
| `empty` | `boolean` | Solo per l'Express Checkout Component: `true` quando su questo dispositivo non ha niente da mostrare, e il suo iframe è alto 0px. È l'unico segnale di un Express vuoto: un `onResize(0)` è un'altezza, non questo. |
| `resumed` | `boolean` | `true` quando il componente si sta ricaricando dopo che il cliente è tornato da un metodo di pagamento con redirect. |
| `mealVoucherSummary` | `object` \| `null` | Solo per il Payment Component, come lo restituisce [`Voucherly.getMealVoucherSummary`](#voucherlygetmealvouchersummary). |

### onResize(height)

L'altezza del componente è cambiata, per esempio quando il cliente ha aperto un metodo di pagamento. Il componente la prende da solo; la callback viene chiamata una volta, con l'altezza finale, quando l'altezza si è assestata. Usala solo se il tuo layout deve reagire. Anche un'altezza di 0 viene applicata all'iframe dell'Express.

### onPaymentComplete(event)

Il Payment è interamente pagato. Viene chiamata con `redirect: "if_required"`, e con `always` solo per un Payment già pagato quando il componente è stato montato: altrimenti il cliente viene mandato sul `redirectOkUrl`. Confermalo dal tuo server prima di evadere l'ordine.

| Campo | Tipo | Descrizione |
| --- | --- | --- |
| `success` | `boolean` | Sempre `true`. |
| `paymentId` | `string` | Il Payment. |
| `amount` | `number` | Il totale pagato, in centesimi. |
| `status` | `string` | Lo stato del Payment: `Confirmed` quando il metodo cattura al checkout o il Payment ha `isAutoConfirm`, `Paid` quando serve ancora [Confirm a Payment](/api/webapi/confirm-payment). |

### onPaymentPartialComplete(event)

Una transazione è stata pagata ma il Payment non è ancora chiuso, tipicamente dopo un buono pasto che copre parte dell'importo. Il componente si ricarica da solo e chiede l'importo residuo. Viene chiamata qualunque sia `redirect`.

| Campo | Tipo | Descrizione |
| --- | --- | --- |
| `paymentId` | `string` | Il Payment. |
| `paidAmount` | `number` | L'importo pagato finora, in centesimi. |
| `remainingAmount` | `number` | L'importo ancora da pagare, in centesimi. |
| `transactionId` | `string` | La Transaction appena pagata. |
| `gatewayName` | `string` | Il nome del gateway di pagamento della Transaction. |

### onPaymentError(event)

Una Transaction è fallita, il Payment è stato chiuso senza successo, oppure il componente non è stato mostrato. Dopo una Transaction fallita il componente resta utilizzabile: il cliente può riprovare con un altro metodo. Un Payment chiuso senza successo arriva a questa callback con `redirect: "if_required"`, o con `always` quando era già chiuso al montaggio; altrimenti il cliente viene mandato sul `redirectKoUrl`. I campi dipendono da cosa è successo, e sono tutti facoltativi.

| Campo | Tipo | Descrizione |
| --- | --- | --- |
| `paymentId` | `string` | Il Payment. |
| `error` | `object` | L'errore della Transaction fallita, lo stesso oggetto di `transactions[].error` in [Retrieve a Payment](/api/webapi/retrieve-payment): `code` (`Declined`, `Cancelled`, `Generic`, …) e, quando il provider ne ha riportato uno, `externalError` con `message` e `code`. |
| `gatewayName` | `string` | Il nome del gateway di pagamento della Transaction fallita. |
| `success` | `boolean` | `false` quando il Payment è stato chiuso senza successo. |
| `status` | `string` | Lo stato del Payment quando è stato chiuso senza successo. |
| `message` | `string` | Una breve descrizione, quando il problema è avvenuto nel componente e non in una transazione. |
| `code` | `string` | Un errore di configurazione: il componente non è stato mostrato. Vedi [Errori](#errori). |

### onRedirect(url)

Il metodo di pagamento scelto richiede la pagina del provider. L'implementazione di default naviga la pagina con `window.location.href = url`; fornisci la tua per salvare prima lo stato. La navigazione deve avvenire al livello più alto della pagina, mai in un frame. Quando il cliente torna, monta di nuovo il componente con lo stesso `paymentId`: riprende con `resumed: true` in `onReady` e riporta l'esito.

Non viene chiamata per il redirect alla pagina di esito quando il Payment si chiude: vedi [Redirect dopo il pagamento](#redirect-dopo-il-pagamento). Non viene chiamata nemmeno in modalità popup: la pagina del provider si apre dentro il popup.

### onLockedAttempt(event)

Il cliente ha provato a pagare mentre il componente è `locked`, e nessun pagamento è partito. Mostra nella tua pagina cosa manca, poi sblocca il componente con `Voucherly.configure("element", { locked: false })`.

| Campo | Tipo | Descrizione |
| --- | --- | --- |
| `paymentGatewayId` | `string` | Il metodo di pagamento che il cliente ha provato, quando c'è. |
| `blockedBy` | `string` | `"fiscalDocuments"` quando il pagamento l'ha fermato l'[elemento scontrino e fattura](#voucherlyinitfiscaldocumentsoptions-componentoptions), che ha già portato il cliente a quello che manca. Assente quando l'ha fermato solo il tuo `locked`. |

### onProcessing(event)

Il cliente ha confermato Google Pay o Apple Pay nella finestra del wallet, e il pagamento è in corso. Il componente mostra l'attesa sul bottone del wallet; se nella tua pagina c'è un tuo bottone di pagamento, mettilo in attesa finché arriva `processing: false`. Un pagamento che porta il cliente su un'altra pagina, con un redirect o alla pagina di esito, non manda `processing: false`.

| Campo | Tipo | Descrizione |
| --- | --- | --- |
| `processing` | `boolean` | `true` mentre il pagamento è in corso, `false` quando finisce nella pagina, per esempio dopo un errore. |

### onMethodChange(event)

Il cliente ha scelto un metodo di pagamento, o non ne ha più uno scelto. Serve a una pagina che paga con un proprio pulsante: quando il componente mostra il pulsante del provider per il metodo scelto, come quello di PayPal con `showProviderButtons: true`, il cliente paga da quello, e il tuo pulsante va nascosto finché `ownButton` torna `false`.

| Campo | Tipo | Descrizione |
| --- | --- | --- |
| `paymentGatewayId` | `string` \| `null` | Il gateway del metodo scelto, come in `GET /v1/payment_gateways`. `null` quando nessun metodo è scelto. |
| `paymentGatewayMethodCode` | `string` \| `null` | La modalità scelta, il `code` di `include=Methods`, come `paylater`. `null` per un gateway con una modalità sola. |
| `ownButton` | `boolean` | `true` mentre il componente mostra il pulsante del provider per il metodo scelto. |

### onWalletClick(event)

Per un bottone Google Pay o Apple Pay che prende il posto del tuo pulsante dell'ordine, così il cliente paga con un tocco solo. Il cliente ha toccato il bottone, e la finestra del wallet non si è ancora aperta. Controlla il tuo modulo senza chiamare il tuo server, e restituisci `true`, o una promessa di `true`, entro un secondo. Con `false`, un errore o nessuna risposta in tempo la finestra resta chiusa, e mostri nella tua pagina cosa manca.

| Campo | Tipo | Descrizione |
| --- | --- | --- |
| `paymentGatewayId` | `string` | `GPAY` o `APLPAY` per i wallet di Voucherly, l'id del provider quando li disegna lui, come `STRIPE`. |
| `wallet` | `"googlePay"` \| `"applePay"` | Il wallet scelto. Manca quando il provider non lo dice. |

### onWalletConfirm(event)

Il cliente ha approvato il pagamento nella finestra del wallet, e niente è ancora stato addebitato. Crea qui il tuo ordine e risolvi la promessa, entro 20 secondi. Se la rifiuti con un `Error` nessun addebito parte, e la finestra mostra il suo messaggio. Apple Pay chiude la finestra. Google Pay la lascia aperta, e se il cliente riprova da lì `onWalletConfirm` viene chiamata di nuovo, quindi la creazione dell'ordine deve reggere una seconda chiamata. Riceve gli stessi campi di [`onWalletClick`](#onwalletclickevent).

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

Solo in modalità popup. La finestra popup si è aperta.

### onPopupClosed()

Solo in modalità popup. La finestra popup è stata chiusa — dal cliente, con il pulsante **Annulla** dell'overlay, o da sola quando il Payment si è chiuso — oppure la tua pagina non riesce più a raggiungerla. **Non significa che il pagamento sia stato abbandonato**: alcuni provider, tra cui PayPal, staccano il popup dalla tua pagina mentre il cliente sta ancora pagando, quindi Voucherly.js continua a controllare il Payment e l'esito può ancora arrivare. Lascia al cliente la possibilità di riaprire il popup con `Voucherly.submit()`, e decidi dal tuo server quando rinunciare al Payment.

## Metodi

### Voucherly.configure(name, options)

Invia nuove `componentOptions` a un componente montato. `name` è `"element"` per il Payment Component o `"express"` per l'Express Checkout Component; omettilo per inviare le opzioni a entrambi.

```js
Voucherly.configure("element", { showSubmitButton: false });
Voucherly.configure({ appearance: { variables: { colorPrimary: "#b91c1c" } } });
```

### Voucherly.submit()

Invia il Payment Component con il metodo selezionato dal cliente, come farebbe il suo pulsante di pagamento. Pensato per le pagine che nascondono il pulsante con `showSubmitButton: false`.

Restituisce una promise di `{ status }`, risolta quando il componente ha gestito l'invio: fino ad allora il tuo pulsante può mostrare un'attesa. L'esito del pagamento arriva comunque alle [callback](#callback).

| `status` | Significato |
| --- | --- |
| `done` | Il tentativo è finito, qualunque sia l'esito. |
| `no_method` | Il cliente non ha scelto un metodo di pagamento: il componente glielo chiede. Vale anche con il pannello di ricarica del credito aperto: la ricarica parte solo dal suo pulsante, mai da `submit()`. |
| `locked` | Il componente è `locked`, o l'elemento scontrino e fattura aspetta dati obbligatori, e ha chiamato `onLockedAttempt`. |
| `unanswered` | Il componente non ha risposto. |

```js
payButton.addEventListener("click", async () => {
    payButton.disabled = true;
    await Voucherly.submit();
    payButton.disabled = false;
});
```

In [modalità popup](#modalità-popup) apre il popup, o lo riporta in primo piano se è già aperto. Chiamalo direttamente da un gesto dell'utente, come il gestore del click del tuo pulsante di pagamento, e non attendere nulla prima di chiamarlo: i browser bloccano un popup che non viene aperto in risposta a un click.

#### Pagare una carta salvata scelta nella tua pagina

Se il tuo checkout mostra le carte salvate del cliente in un elenco tuo, letto con `GET /v1/customers/{id}/payment_methods`, passa quella scelta a `submit`. Il componente paga con quella carta il suo stesso Payment, compreso il resto dopo un pagamento parziale, e l'esito arriva alle stesse [callback](#callback).

```js
await Voucherly.submit({ customerPaymentMethodId: "pm_9kQ2mXr7Lw4" });
```

- Il componente deve essere montato sul Payment, anche nascosto. Paga la carta anche se [`paymentGateways.allowed`](#componentoptions) esclude la sua voce. Per non mostrare le carte salvate anche nel componente usa [`paymentGateways.savedPaymentMethods.show: "never"`](#componentoptions).
- La carta deve essere tra quelle che il componente offre al cliente del Payment, altrimenti lo `status` è `no_method`.
- La carta viene addebitata senza il cliente davanti. Se la banca chiede il 3D Secure, il pagamento è rifiutato e arriva a `onPaymentError`: il cliente sceglie un altro metodo.
- In modalità popup non è disponibile, e lo `status` è `unanswered`.

### Voucherly.getMealVoucherSummary()

Quanto possono ancora pagare i buoni pasto sul Payment del Payment Component, come lo dice l'intestazione del loro gruppo. Serve per mostrarlo nella tua voce quando [`layout.header`](#layout) toglie quell'intestazione. Restituisce `null` prima che il componente sia pronto, o quando il Payment non ha una parte pagabile con i buoni.

| Campo | Tipo | Descrizione |
| --- | --- | --- |
| `payableAmount` | `number` | Quanto possono ancora pagare i buoni, in centesimi. |
| `paidAmount` | `number` | Quanto è già stato pagato con i buoni, in centesimi. |
| `text` | `string` | La frase del componente, in italiano, per esempio `Puoi pagare fino a 12,50 €. Hai già pagato 5,00 €.`. |

Dopo un pagamento parziale il componente si ricarica, e il valore si aggiorna al suo `onReady`.

### Voucherly.canMakePayment(options)

Dice con quali wallet il browser del cliente può pagare. Non serve un Payment: chiamalo al caricamento del checkout per mostrare la tua voce Google Pay o Apple Pay solo dove funziona, per esempio dal `canMakePayment` di un metodo di pagamento di WooCommerce Blocks.

```js
const { applePay, googlePay } = await Voucherly.canMakePayment({
    publicKey: "pk_live_…",
});
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| `publicKey` | `string` (**obbligatorio**) | Come in `Voucherly.init`. |

Restituisce una promessa di `{ applePay: boolean, googlePay: boolean }`. Controlla il dispositivo, non il tuo account: le voci da mostrare le leggi prima da [List all PaymentGateways](/api/webapi/list-payment-gateway), e per ciascuna guardi il suo wallet. `GPAY` e `NEXI:googlepay` sono Google Pay, `APLPAY` è Apple Pay. L'express di un provider, come `STRIPE:express`, mostra l'uno o l'altro, quindi funziona quando almeno uno dei due è `true`, e il provider può comunque non mostrarne nessuno.

Non può prevedere che cosa decide l'express di un provider. Quell'express interroga l'SDK del provider, che tiene conto anche del tuo account presso il provider, come i wallet attivi e il dominio registrato per Apple Pay, e può giudicare il browser in modo diverso: un Chrome desktop che emula un telefono riceve qui `googlePay: true` e da Stripe nessun pulsante Google Pay. Quando succede l'Express chiama `onReady` con `empty: true`, quindi un negozio che lo monta per la voce dell'express di un provider deve gestire quel caso.

Tutte le chiamate della pagina condividono un solo controllo. Senza risposta entro 5 secondi tutti e due i wallet valgono `false`. Viene rifiutata solo quando `publicKey` manca o non è una chiave `pk_`.

### Voucherly.destroy()

Rimuove tutti i componenti, l'elemento scontrino e fattura compreso, e i loro listener.

In modalità popup il popup resta aperto, perché il cliente potrebbe stare pagando: Voucherly.js smette di seguire il Payment, e un nuovo `Voucherly.init` con lo stesso `paymentId` lo riprende.

### Voucherly.destroyComponent(name)

Rimuove un componente, `"element"`, `"express"` o `"fiscalDocuments"`.

## Errori

Quando il componente non può essere mostrato, `onPaymentError` riceve un evento con un `code`, e lo stesso codice viene scritto nella console del browser. Sono errori di integrazione: correggi la pagina invece di mostrarli al cliente.

| Codice | Causa | Rimedio |
| --- | --- | --- |
| `public_key_required` | Nessuna `publicKey` è arrivata al componente. | Passa la tua chiave `pk_` in `options`. |
| `invalid_public_key` | La chiave non è una publishable key di un account esistente, oppure è stata revocata. | Copia la chiave da **Sviluppatori > [API keys](https://dashboard.voucherly.it/Developer/ApiKey)**. |
| `public_key_tenant_mismatch` | L'ambiente della chiave non corrisponde a quello del Payment. | Crea il Payment con la chiave `sk_` dello stesso ambiente della chiave `pk_`: sandbox con sandbox, live con live. |
| `payment_not_found` | Nessun Payment con quell'id appartiene al merchant della chiave. | Controlla il `paymentId`, e che il Payment sia stato creato dallo stesso account a cui appartiene la chiave. |
| `merchant_not_active` | L'account merchant non è attivo. | Completa l'attivazione dell'account, oppure contatta il supporto. |
| `redirect_url_missing` | `redirect` è `always`, il default, e al Payment manca `redirectOkUrl` o `redirectKoUrl`. | Crea il Payment con entrambi gli URL, oppure passa `redirect: "if_required"` e gestisci l'esito nelle tue callback. |
| `popup_blocked` | Modalità popup: il browser ha rifiutato di aprire il popup. | Chiama `Voucherly.submit()` direttamente dal gestore del click di un pulsante, senza attendere nulla prima. |

Voucherly.js genera un'eccezione, alla chiamata di `Voucherly.init` o `Voucherly.initExpress`, quando mancano `publicKey`, `paymentId` o `containerId`, quando la chiave non è una chiave `pk_`, quando `redirect`, `displayMode` o `layout` hanno un valore non supportato, o quando il contenitore non esiste nella pagina. In modalità popup `containerId` non è richiesto.

## Note di sicurezza

- La publishable key non è un segreto: è visibile nel sorgente della tua pagina. Identifica il tuo account e permette a Voucherly di verificare che il Payment ti appartenga; non può creare, recuperare o rimborsare Payment, e quelle operazioni richiedono la secret key, sul tuo server. In modalità popup permette solo a Voucherly.js di leggere lo stato del Payment mentre il popup è aperto: lo stato, l'importo pagato e il residuo, e il nome del gateway di pagamento.
- Il Payment Component viene disegnato nella tua pagina, in uno shadow root che lo isola dal tuo CSS. I numeri di carta vengono inseriti nei campi dei provider di pagamento, in iframe loro, e non raggiungono mai la tua pagina; Google Pay e Apple Pay restano in un iframe servito da `checkout.voucherly.it`.
- I campi che il componente disegna da sé, come il codice OTP e il codice fiscale di alcuni buoni pasto, stanno nella tua pagina, come il resto del tuo checkout: tratta gli script di terze parti della pagina di pagamento con la stessa cura.
- Il componente parla con `checkout.voucherly.it` senza cookie: la sessione di pagamento viaggia in un header, ed è registrata solo per un Payment e una publishable key validi.
- In modalità popup i dati di pagamento vengono inseriti nella pagina di checkout Voucherly, nella sua finestra, e la tua pagina non scambia messaggi con essa: Voucherly.js legge lo stato del Payment da `checkout.voucherly.it` con la tua publishable key.
- Il `redirectOkUrl` e il `redirectKoUrl` del Payment non raggiungono mai il browser prima che il cliente ci venga mandato: con `redirect: "always"`, Voucherly.js naviga su `checkout.voucherly.it`, che verifica la publishable key e reindirizza all'URL salvato sul Payment.
- L'esito consegnato alla tua pagina, nelle callback o nella query string della tua pagina di esito, serve all'esperienza del cliente. Ciò su cui agiscono i tuoi sistemi deve arrivare dalla [callback S2S](/api/generale/best-practice/s2s) o da [Retrieve a Payment](/api/webapi/retrieve-payment).
