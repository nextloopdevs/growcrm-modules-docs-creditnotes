---
title: Credit notes list
---

The **Credit Notes** page lists every credit note, with stats, search, filters and bulk actions.

> New to Credit Notes? Start with **[Getting started](/getting-started)** (what the module does, where to
> find it, permissions). Those concepts apply to everything below and are not repeated here.

Go to **Credit Notes** in the main menu. A client's credit notes are also on the client's page, under
**Financial → Credit Notes**.

## Stats

| Panel | Shows |
|---|---|
| **Open** | The credit still remaining on open credit notes, and how many there are. |
| **Applied** | The total credit applied to invoices, and how many credit notes it came from. |
| **Draft** | The total of draft credit notes, and how many there are. |
| **Void** | The total of void credit notes, and how many there are. |

## The list

| Column | Shows |
|---|---|
| **ID** | The credit note number, for example `CN-000012`, as a link to the credit note. |
| **Date** | The credit note date. |
| **Client** | The client. |
| **Invoice** | The invoice it was created from, or `---`. |
| **Total** | The credit note total. |
| **Remaining** | The credit not yet applied. |
| **Status** | **Draft**, **Open**, **Closed** or **Void**. See **[Statuses](/statuses)**. |
| **Action** | The buttons below. |

### Row actions

| Action | Shown when |
|---|---|
| **Download** | Always. Downloads the PDF. |
| **View** | Always. |
| **Edit** | The credit note can be edited. See **[Editing credit notes](/editing-credit-notes)**. |
| **Delete** | Draft or void, `Admin` level. |
| **Issue Credit Note** | Draft (in the row's menu). |
| **Apply Credit** | Open (in the row's menu). |
| **Email To Client** | Open, closed or void (in the row's menu). |
| **Credit Note URL** | Not a draft (in the row's menu). |
| **Void Credit Note** | Open, with no credit applied (in the row's menu). |

The row's menu is shown to team members with the `Manage` level or higher.

## Search and filters

**Search** finds credit notes by number, client name or reason.

Click **Filter** to filter by:

- **Client**;
- **Status**;
- **Date**, with **Start** and **End**;
- **Amount**, with **Minimum** and **Maximum**;
- **Linked To An Invoice**: **Yes** or **No**.

Click **Apply Filter** to apply, or **Reset** to clear.

## Bulk actions

Tick credit notes to show the actions at the bottom of the list:

- **Email To Client** (`Manage` level). See **[Issuing and emailing](/issuing-and-emailing)**.
- **Delete** (`Admin` level). See **[Voiding and deleting](/voiding-and-deleting)**.
