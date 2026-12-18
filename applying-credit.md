---
title: Applying credit
---

Applying credit uses some or all of a credit note to reduce what the client owes on one or more of their unpaid
invoices. You can start from the credit note or from the invoice.

> New to Credit Notes? Start with **[Getting started](/getting-started)** (what the module does, where to
> find it, permissions). Those concepts apply to everything below and are not repeated here.

You need the `Manage` level or higher to apply or remove credit.

## From a credit note

Use this to spread one credit note across several invoices.

1. Open an **Open** credit note and click **Apply Credit**, or choose **Apply Credit** in the row's menu in the
   list.
2. The client's unpaid invoices are listed with their **Date**, **Due Date** and **Balance**.
3. Enter an **Amount To Apply** against each invoice you want to reduce. Leave the others empty.
4. Check the **Total to apply** and the **Remaining** credit, then click **Submit**.

## From an invoice

Use this to settle one invoice with credit from one or more credit notes.

1. Open the invoice and click **Apply Credit**. The button shows when the invoice has a balance and the client
   has open credit.
2. The client's open credit notes are listed with what is **Remaining** on each.
3. Enter an **Amount To Apply** from each credit note you want to use.
4. Click **Submit**. You're taken back to the invoice.

## Limits

- An amount can't be more than the invoice's balance: "The amount is more than the invoice balance".
- The total can't be more than the credit available: "The total is more than the available credit".
- Only the same client's invoices can receive credit. Draft and cancelled invoices are not listed.

The form shows these errors as you type, and they are checked again when you submit. If someone else changed
the balances at the same moment, you'll see "The credit could not be applied because the balances have
changed. Please try again".

If the client has no unpaid invoices, or no open credit notes, the form says so.

## What happens

- The invoice's **Credits Applied** goes up and its amount due goes down. Its status updates. For example, an
  invoice that is fully covered becomes **Paid**.
- The credit note's **Applied** goes up and its **Remaining** goes down. When nothing remains it becomes
  **Closed**.
- No payment is recorded. Your payments list and payment reports show only money received.

The invoice lists each credit note applied to it, with the amount. See
**[Invoices and reports](/invoices-and-reports)**.

The credit note shows the invoices under **Applied To Invoices**, with the **Invoice**, **Date** and
**Amount**.

## Removing credit

To undo, open the credit note. Under **Applied To Invoices**, click **Remove Credit** on the invoice and
confirm. "The credit will be removed from the invoice and returned to the credit note".

The invoice's amount due goes back up, and a **Closed** credit note becomes **Open** again.

## When an invoice changes

| Change | What happens |
|---|---|
| The invoice is deleted | The credit applied to it returns to the credit notes. A credit note made from that invoice is kept, without its **Against Invoice** link. |
| The invoice is cancelled | The credit applied to it returns to the credit notes, and its **Credits Applied** is reset to zero. |
| The invoice is later paid in full, or its total is reduced | Nothing is blocked. The invoice may show an overpayment. Remove the credit if you want to use it elsewhere. |
| The invoice is cloned, or a recurring invoice creates a new one | The new invoice starts with no credit applied. |
