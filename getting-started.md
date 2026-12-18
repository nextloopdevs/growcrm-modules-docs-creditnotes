---
title: Getting started
---

The Credit Notes module lets you issue credit notes to your clients and apply the credit to their invoices.
A credit note can be created from an invoice, with the invoice's lines copied for you, or on its own. When you
apply credit to an invoice, the amount due drops straight away and the invoice status updates. Credit is not a
payment, so your payments list still shows only money you actually received.

## Requirements

- **The CRM's scheduled tasks (cron job) must be running.** Credit note emails, with their PDF attached, are
  sent by a background process that runs every minute.
- **Email** set up in the CRM, to email credit notes to clients.

## Where to find it

| Who | Where | What |
|---|---|---|
| Team members | **Credit Notes** (main menu) | Every credit note, with stats, filters and bulk actions. See **[Credit notes list](/credit-notes-list)**. |
| Team members | An invoice's page | **Apply Credit**, and **Create Credit Note** in the edit menu. See **[Applying credit](/applying-credit)**. |
| Team members | A client's page → **Financial → Credit Notes** | That client's credit notes. |
| Administrators | **Settings → Credit Notes** | **General** and **Email Template**. See **[Settings](/settings)**. |
| Clients | **Credit Notes** (client portal menu) | The client's own credit notes, read only. See **[Client portal](/client-portal)**. |
| Clients | The link in a credit note email | The credit note, without logging in. |

## How it works

1. **Create.** Create a credit note from an invoice, or for a client. It starts as a **Draft**. See
   **[Creating credit notes](/creating-credit-notes)**.
2. **Edit.** Add or change the line items in the same kind of editor you use for invoices. See
   **[Editing credit notes](/editing-credit-notes)**.
3. **Issue.** Issue the credit note. It becomes **Open** and is emailed to the client. See
   **[Issuing and emailing](/issuing-and-emailing)**.
4. **Apply.** Apply the credit to one or more of the client's unpaid invoices. When all of it is used, the
   credit note becomes **Closed**. See **[Applying credit](/applying-credit)**.

## Key concepts

| Term | Meaning |
|---|---|
| **Credit note** | A document that reduces what a client owes you, for example for a return, a discount given after invoicing, or a billing mistake. |
| **Applied** | The part of a credit note that has been used on invoices. |
| **Remaining** | The part of a credit note that can still be applied. |
| **Credits Applied** | The total credit applied to an invoice. It is shown on the invoice and reduces its amount due. |
| **Against Invoice** | The invoice a credit note was created from, if any. |

## Permissions

Access for team members is set per role in **Settings → User Roles**, under the role's module
permissions. The Credit Notes module has four levels:

| Level | What the team member can do |
|---|---|
| `None` | No access. The **Credit Notes** menu and the client page item are hidden. |
| `View` | See all credit notes, open them and download PDFs. |
| `Manage` | Everything in `View`, plus create, edit, issue, email, void, and apply or remove credit. |
| `Admin` | Everything in `Manage`, plus delete draft and void credit notes. |

**Settings → Credit Notes** is available to CRM administrators only.

Clients can see their own credit notes in the client portal, but never drafts, and they can't apply credit.

## Uninstalling

Uninstalling the module deletes all credit notes, their line items, the record of where credit was applied, the
module settings and email template, and any credit note emails still waiting to be sent.

Invoices keep the credit that was applied to them. Their **Credits Applied** row and reduced amount due stay
as they are, so your balances don't change.

## What is not included

The module does not refund credit to a client as money. Credit can only be applied to the same client's
invoices. Credit notes can't be created for leads, and recurring credit notes are not supported.

## Next steps

- **[Settings](/settings)**: numbering, default terms and the email template.
- **[Creating credit notes](/creating-credit-notes)**: from an invoice or on its own.
- **[Applying credit](/applying-credit)**: using credit on invoices.
- **[Invoices and reports](/invoices-and-reports)**: how credit shows on invoices, the dashboard and reports.
