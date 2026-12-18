---
title: Creating credit notes
---

A credit note can be created from an invoice, which copies the invoice's line items, or on its own for a
client. Either way it starts as a **Draft**, which the client can't see.

> New to Credit Notes? Start with **[Getting started](/getting-started)** (what the module does, where to
> find it, permissions). Those concepts apply to everything below and are not repeated here.

You need the `Manage` level or higher to create credit notes.

## From an invoice

Use this when the credit relates to one invoice, for example for returned items.

1. Open the invoice. It must not be a draft.
2. Open the edit menu and click **Create Credit Note**.
3. The client and invoice are filled in. Choose the **Date** and, optionally, enter a **Reason**.
4. Click **Submit**.

The invoice's line items, discounts, adjustments and tax settings are copied to the credit note, and the editor
opens. Remove or change the lines so that the credit note shows only what you are crediting. See
**[Editing credit notes](/editing-credit-notes)**.

The credit note shows the invoice under **Against Invoice**.

### The invoice limit

A credit note made from an invoice can't be more than the invoice total, less any other credit notes already
made from that invoice (void credit notes are not counted). If it is, you'll see "The credit note total is more
than the remaining value of the invoice", with the amount still available. This is checked when you save and
again when you issue.

## On its own

Use this for credit that is not tied to one invoice, for example a goodwill credit.

1. Go to **Credit Notes** and click the **+** button. On a client's **Credit Notes** tab, the client is
   filled in for you.
2. Choose the **Client** and the **Date**. Optionally, enter a **Reason**.
3. Click **Submit**.

The editor opens with an empty credit note. Add the lines. See **[Editing credit notes](/editing-credit-notes)**.

Credit from either kind of credit note can be applied to any of the client's unpaid invoices, not only the
invoice it was created from.

## Fields

| Field | Required | Notes |
|---|---|---|
| **Client** | Yes | Fixed when the credit note is created from an invoice. |
| **Invoice** | No | Only when created from an invoice. Shown as **Against Invoice**. |
| **Date** | Yes | The credit note date. |
| **Reason** | No | Shown on the credit note and its PDF. Can be changed in the editor. |
