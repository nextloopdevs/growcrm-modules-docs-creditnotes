---
title: Emails
---

The Credit Notes module sends one email: the credit note email, with the credit note PDF attached. This page
covers when it is sent, how to edit it and the variables you can use.

> New to Credit Notes? Start with **[Getting started](/getting-started)** (what the module does, where to
> find it, permissions). Those concepts apply to everything below and are not repeated here.

## The credit note email

| Sent to | Default subject | When it is sent |
|---|---|---|
| The client's account owner | Credit Note - #{credit_note_id} | A credit note is issued, **Email To Client** is used, or bulk email is used. See **[Issuing and emailing](/issuing-and-emailing)**. |

The default email greets the account owner by first name and has a button to view the credit note online. The
credit note PDF is always attached.

No email is sent when the account owner has no email address, or when **Disable all client emails** is turned
on in **Settings → Clients**.

## Editing the email

Go to **Settings → Credit Notes → Email Template**. You can change:

- **Subject**
- **Email body**, in an HTML editor

The editor lists the **Template Variables** and the CRM's **General Variables** (such as
`{our_company_name}`, `{email_signature}` and `{email_footer}`). Click **Save Changes** to save. Both the
subject and the body are required.

## Variables

| Variable | Value |
|---|---|
| `{first_name}` | The account owner's first name. |
| `{last_name}` | The account owner's last name. |
| `{client_name}` | The client's company name. |
| `{credit_note_id}` | The credit note number, for example `CN-000012`. |
| `{credit_note_amount}` | The credit note total, for example `$250.00`. |
| `{credit_note_url}` | The public link to view the credit note. See **[Client portal](/client-portal)**. |

All emails are sent through the CRM's normal email settings. Credit note emails are sent by the module's own
background process, which runs every minute and creates each PDF as it sends.
