---
title: Issuing and emailing
---

Issuing a credit note makes it official: it becomes **Open**, the client can see it, its credit can be applied
to invoices, and it is emailed to the client. You can email it again at any time.

> New to Credit Notes? Start with **[Getting started](/getting-started)** (what the module does, where to
> find it, permissions). Those concepts apply to everything below and are not repeated here.

You need the `Manage` level or higher to issue and email credit notes.

## Issuing a credit note

1. Open the draft credit note, or find it in the **[Credit notes list](/credit-notes-list)**.
2. Click **Issue Credit Note**. The confirmation says "The credit note will be issued and emailed to the
   client".
3. Confirm.

The credit note becomes **Open** and is emailed to the client's account owner, with the PDF attached and a link
to view it online. See **[Emails](/emails)**.

A credit note can only be issued when:

- it is a **Draft**;
- its total is more than zero ("A credit note with a zero total cannot be issued"); and
- for a credit note made from an invoice, it is still within the invoice's limit. See
  **[Creating credit notes](/creating-credit-notes)**.

If the client's account owner has no email address, the credit note is still issued, and you'll see "The client
does not have an email address. The email was not sent".

If **Disable all client emails** is turned on in **Settings → Clients**, the credit note is still issued but
not emailed. You'll see a message saying so.

## Emailing a credit note again

Click **Email To Client** on the credit note page (the email button) or in the row's menu in the list, and
confirm. You can email **Open**, **Closed** and **Void** credit notes. Drafts can't be emailed.

### Emailing several credit notes

In the **[Credit notes list](/credit-notes-list)**, tick the credit notes and click **Email To Client** at
the bottom of the list. Drafts, and credit notes whose client has no email address, are skipped. You'll see
"Some items were skipped because they are not allowed for this action".

### When client emails are disabled

If **Disable all client emails** is turned on in **Settings → Clients**, **Email To Client** and bulk email are
refused with the message "Credit notes cannot be emailed because all client emails are disabled in the CRM
settings".

## PDF and link

- **Download** on the credit note page or in the list downloads the PDF. The PDF of a void credit note shows
  that it is void.
- **Printable View** in the edit menu opens a print-friendly page.
- **Credit Note URL** in the edit menu, or in the row's menu, gives the public link. Anyone with the link can
  view the credit note without logging in. Draft credit notes have no public link.
