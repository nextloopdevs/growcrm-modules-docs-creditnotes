---
title: Voiding and deleting
---

Void an issued credit note to cancel it while keeping a record. Delete a credit note only when it is a draft or
already void.

> New to Credit Notes? Start with **[Getting started](/getting-started)** (what the module does, where to
> find it, permissions). Those concepts apply to everything below and are not repeated here.

## Voiding a credit note

You need the `Manage` level or higher.

1. Open an **Open** credit note and click **Void Credit Note**, or choose it in the row's menu in the list.
2. Enter the **Reason for voiding**. It is required.
3. Click **Submit**. "A void credit note cannot be applied to invoices. This cannot be undone."

The credit note becomes **Void**. It stays in the list and the client can still see it, marked as void.

A credit note can only be voided when it is **Open** and no credit has been applied. Otherwise you'll see
"Remove the credit applied to invoices before voiding this credit note". See
**[Applying credit](/applying-credit)**.

## Deleting a credit note

You need the `Admin` level.

Only **Draft** and **Void** credit notes can be deleted. Issued credit notes keep their history: void them
first.

- **One credit note:** click **Delete** on the credit note page or in the list, and confirm.
- **Several:** tick them in the **[Credit notes list](/credit-notes-list)** and click **Delete** at the bottom.
  Credit notes that are not draft or void are skipped, and you'll see "Some items were skipped because they are
  not allowed for this action".

Deleting removes the credit note and its line items.

## When a client is deleted

Deleting a client deletes all of their credit notes, whatever their status.
