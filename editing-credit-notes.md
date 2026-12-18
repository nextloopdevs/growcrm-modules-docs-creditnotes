---
title: Editing credit notes
---

Credit notes are edited in the same kind of editor as invoices: line items, taxes, discounts, adjustments and
terms.

> New to Credit Notes? Start with **[Getting started](/getting-started)** (what the module does, where to
> find it, permissions). Those concepts apply to everything below and are not repeated here.

You need the `Manage` level or higher to edit credit notes.

## Opening the editor

The editor opens straight after you create a credit note. To edit one later, open it and click
**Edit Credit Note** in the edit menu, or click **Edit** in the **[Credit notes list](/credit-notes-list)**.

A credit note can be edited when it is:

- a **Draft**; or
- **Open**, with no credit applied to invoices yet.

Once credit has been applied, you'll see "This credit note cannot be edited. Remove the credit applied to
invoices first". Remove the credit first. See **[Applying credit](/applying-credit)**.

**Closed** and **Void** credit notes can't be edited.

## What you can change

| Part | How |
|---|---|
| **Line items** | Click **New Blank Line**, or add lines from your **Product Item** or **Product Category** lists. Edit the description, quantity, unit and rate, or delete a line. |
| **Taxes** | Choose **Inline Tax** (a tax rate per line) or **Summary Tax** (taxes on the total). Changing the tax mode refreshes the page. |
| **Discounts** and **Adjustments** | The same as on invoices. |
| **Date**, **Reason** | In the details at the top. |
| **Terms** | Filled in from the **Default Terms** setting. |

Click **Save Changes** to save, or **Exit Editing Mode** to go back to the credit note.

## Rules when saving

- The total can't be less than zero.
- An **Open** credit note must keep a total above zero. You'll see "A credit note with a zero total cannot
  be issued".
- A credit note made from an invoice can't be more than the invoice allows. See
  **[Creating credit notes](/creating-credit-notes)**.

Editing an **Open** credit note does not email the client again. To send the new version, use
**Email To Client**. See **[Issuing and emailing](/issuing-and-emailing)**.
