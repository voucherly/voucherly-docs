---
slug: /api/generale/best-practice/gestione-clienti
sidebar_position: 5
description: "Gestisci i clienti registrati con Voucherly per ottimizzare il checkout, riutilizzare i metodi di pagamento salvati e semplificare la riconciliazione."
keywords:
  - gestione clienti Voucherly
  - customerId
  - metodi di pagamento salvati
  - checkout
  - riconciliazione
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import Accordion from '@site/src/components/Accordion';

# Gestione dei clienti

Una corretta gestione dei clienti non è solo una best practice tecnica, ma è anche essenziale per migliorare l'esperienza utente, semplificare le operazioni e favorire il successo del business.

Questa guida spiega come e perché utilizzare i clienti registrati con Voucherly.

## Guida allo sviluppo

### 1. Prepara la richiesta

<Tabs groupId="payment" queryString>
<TabItem value="first" label="Primo pagamento">

Quando crei un Payment, includi i dettagli del cliente.

**Esempio di richiesta**

```json
{
    "mode": "Payment",
    [...]
    "customerEmail": "mario.rossi@voucherly.it",
    "customerFirstName": "Mario",
    "customerLastName": "Rossi",
    [...]
}
```

</TabItem>

<TabItem value="next" label="Pagamento successivo">

Prima di creare un Payment, recupera il `customerId` di Voucherly. Poi includilo nel payload della richiesta per garantire una corretta elaborazione.

**Esempio di richiesta**

```json
{
    "mode": "Payment",
    [...]
    "customerId": "my-customer-id-1",
    [...]
}
```

Puoi anche passare i dettagli del cliente per aggiornarli.

**Esempio di richiesta**

```json
{
    "mode": "Payment",
    [...]
    "customerId": "my-customer-id-1",
    "customerEmail": "mario.rossi@voucherly.it",
    "customerFirstName": "Mario Luigi",
    "customerLastName": "Rossi",
    [...]
}
```

</TabItem>
</Tabs>

### 2. Gestisci la risposta

**Esempio di risposta**

```json
{
    "id": "my-payment-id-1",
    "tenant": "live",
    "mode": "Payment",
    "customerId": "my-customer-id-1",
    [...]
    "checkoutUrl": "https://example.voucherly.it/checkout",
    "status": "Requested",
    [...]
}
```

<Tabs groupId="payment" queryString>
<TabItem value="first" label="Primo pagamento">

Se non hai fornito un `customerId` nella richiesta iniziale, dovresti:

- Estrarre il `customerId` dalla risposta.
- Salvarlo nel tuo database.
- Includerlo nelle richieste successive per lo stesso cliente.

</TabItem>

<TabItem value="next" label="Pagamento successivo">

Poiché hai fornito un `customerId` nella richiesta iniziale, il pagamento farà automaticamente riferimento al Customer esistente corrispondente.

Non è richiesta alcuna ulteriore azione da parte tua.

</TabItem>
</Tabs>

<Accordion>
    <>
        ### Recupera i metodi di pagamento del cliente
    </>
    <>

        Utilizza la `GET Customer Payment Methods API` per recuperare i metodi di pagamento salvati di un cliente. Questa funzionalità può essere utilizzata per:
        - Mostrare i metodi di pagamento salvati nella pagina del profilo del cliente.
        - Ridurre i tempi di checkout e aumentare i tassi di conversione offrendo accesso diretto ai metodi di pagamento preferiti del cliente.


        Il Checkout di Voucherly mostra automaticamente tutti i metodi di pagamento salvati dell'utente. Non è quindi necessario mostrarli in anticipo, poiché il processo di checkout garantisce già un'esperienza utente fluida ed efficiente.

        Se utilizzi una Custom integration, consulta la guida [Custom integration](/guide/pagamenti-online/custom-integration) per un esempio completo.

        #### Flusso della Custom integration

        - Recupera i metodi di pagamento salvati.
        - Mostrali sul tuo sito web.
        - Usa `customerPaymentMethodId` per preselezionare il metodo di pagamento preferito del cliente durante la creazione del pagamento.

        **Esempio di richiesta**

        ```json
        {
            "mode": "Payment",
            [...]
            "customerId": "my-customer-id-1",
            "customerPaymentMethodId": "my-customer-method-1",
            [...]
        }
        ```
    </>
</Accordion>

## Usa i tuoi ID {#reference-id}

Non serve salvare il `customerId` di Voucherly. Invia l'ID che il cliente ha nel tuo sistema come `customer.referenceId`: il pagamento va al Customer con quel riferimento, e al primo pagamento lo crea.

```json
{
    "mode": "Payment",
    [...]
    "customer": {
        "referenceId": "user-4821",
        "email": "mario.rossi@voucherly.it",
        "firstName": "Mario",
        "lastName": "Rossi"
    },
    [...]
}
```

Un riferimento è unico tra i tuoi Customer in ogni ambiente. Puoi impostarlo anche quando crei o aggiorni un Customer, e trovare il Customer con `GET /v1/customers?referenceId=user-4821`. Dare a un Customer un riferimento che un altro Customer ha già fallisce con `409 Conflict` e codice `REFERENCE_ID_ALREADY_EXISTS`, e il `customerId` della risposta è il Customer che lo ha.

## Solo l'email {#email-only}

Un pagamento con `mode` `Payment` che non ha `customerId`, `customer.referenceId` né un contatto verificato va al Customer che ha già quell'email, come un ordine da ospite. Se più Customer hanno l'email vince quello con un `referenceId`, poi il più recente. Se nessuno ce l'ha, il pagamento crea un Customer nuovo. Il telefono da solo non trova nessun Customer.

Nessuno ha provato che l'email sia di chi paga, quindi su quel pagamento:

- il Checkout non mostra le carte salvate né il credito del Customer, e non propone di salvare la carta;
- nome, cognome e telefono che invii riempiono solo i campi vuoti del Customer e non sovrascrivono niente.

La risposta e il `customerId` restano quelli di sempre. Se il cliente ha un account sul tuo sito, invia `customer.referenceId`: il pagamento va sempre alla stessa persona, anche quando cambia email. Se il cliente è entrato con un'email confermata, invia anche `customer.emailVerified: true`: il Checkout gli mostra le carte salvate e il credito, e i dati che invii aggiornano il Customer.

Un `customer.referenceId` che non hai mai inviato crea un Customer nuovo anche se l'email è già nota, a meno che l'email sia verificata.

## Aziende {#companies}

Quando i tuoi clienti ordinano come dipendenti di un'azienda, invia l'azienda insieme al pagamento. Voucherly la trova con l'ID che ha nel tuo sistema, quindi non c'è niente da creare prima.

```json
{
    "mode": "Payment",
    [...]
    "customer": {
        "referenceId": "user-4821",
        "email": "mario.rossi@voucherly.it"
    },
    "company": {
        "referenceId": "company-318",
        "name": "Acme Srl",
        "joinCode": "ACME01"
    },
    [...]
}
```

- Quando nessuna Company ha il `company.referenceId`, il pagamento la crea con `name` e `joinCode`. Un `joinCode` assente, non di 6 caratteri o già usato da un'altra Company viene sostituito da uno generato da Voucherly: il pagamento non fallisce mai per questo.
- Quando la Company esiste con un altro `name`, il pagamento la rinomina. Vale il nome del tuo sistema.
- `company` e `companyId` sono alternativi: inviane uno solo.

Il Customer del pagamento entra poi nella Company e ci resta per i pagamenti successivi, in qualunque modo lo identifichi: con `customerId`, con `customer.referenceId` o con un'email o un telefono verificati.

| Il Customer | Cosa succede |
| --- | --- |
| è nuovo | Viene creato nella Company. |
| non ha una Company | Entra nella Company. |
| è già nella Company | Non cambia niente. |
| è in un'altra Company | Passa alla nuova Company, come quando la persona cambia azienda nel tuo sistema. |

Lo stesso vale quando invii `companyId` al posto di `company`.

Fuori dai pagamenti, tieni la Company allineata al tuo sistema: imposta `referenceId` quando la crei, cambia `name`, `joinCode` o `referenceId` con `POST /v1/companys/{idOrCode}`, e trovala con `GET /v1/companys?referenceId=company-318`. Un `joinCode` o un `referenceId` che un'altra Company ha già fallisce con `409 Conflict` e codice `JOIN_CODE_ALREADY_EXISTS` o `REFERENCE_ID_ALREADY_EXISTS`, e il `companyId` della risposta è la Company che lo ha.

## Perché? I vantaggi! {#why}

- **Ottimizza il checkout**.
  - Precompila i dettagli del cliente come nome ed email, riducendo l'inserimento manuale.
  - Salva le preferenze e i metodi di pagamento del cliente per checkout futuri più rapidi.
  - Riduci gli attriti. Ad esempio, gateway di pagamento come Edenred utilizzano il Single Sign-On (SSO). Voucherly può mantenere attive le sessioni, migliorando il flusso di acquisto.
- **Riconciliazione semplificata**. Associare ogni pagamento a un cliente consente un tracciamento chiaro delle transazioni. Questo è particolarmente utile per gestire i rimborsi, l'analisi delle vendite e le verifiche contabili.
