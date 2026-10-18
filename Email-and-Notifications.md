# Email and notifications

The **Email** page (sidebar → Setup, administrators) sends plain-text emails over your SMTP server and keeps a history. SMTP is configured with server environment variables ([Installation](Installation-and-Local-Development#environment-variables)); without it, sending fails before anything is recorded as sent.

## Sending a campaign

1. Pick a template or *Custom*: Tournament announcement, Round details, Adjudicator assignment, Feedback reminder, Adjudicator private portal credentials, Team private portal credentials.
2. Pick recipients:

   | Group | Recipients |
   | --- | --- |
   | All teams / Breaking teams / Non-breaking teams | Every speaker with an email on those teams |
   | All adjudicators / Checked-in adjudicators / Trainees | |
   | All participants | Teams and adjudicators |
   | Round participants / Round adjudicators / Chairs / Panellists | For a selected round |

   Addresses are de-duplicated (case-insensitive).
3. Edit the subject and body, then send. A test email can be sent first.

Limits: at most **100 unique recipients per send**, subject up to 200 characters (single line), body up to 20,000 characters.

### Placeholders

`{{name}}` `{{email}}` `{{tournament}}` `{{team}}` `{{institution}}` `{{round}}` `{{debate}}` `{{venue}}` `{{chair}}` `{{panellists}}` `{{private_url}}` `{{passcode}}` `{{side}}` `{{result}}` `{{points}}` `{{ballot}}`

Spaces inside the braces are allowed; an unknown placeholder is an error. If the template uses `{{private_url}}` or `{{passcode}}` and a recipient has none, the send is refused ("Generate private URLs and try again"). A send is also refused if one address would receive two different private links. For teams, each speaker receives the team's link.

## History and retries

The history lists the last 50 campaigns with status (sending, completed, failed) and per-recipient results. **Retry failed** resends only to the failed recipients, once per campaign. Private links and passcodes are never stored in the history; a retry looks them up again.

## Automatic notifications

Opt in per event on the Email page. All are off by default.

| Setting | Sent to | When |
| --- | --- | --- |
| Draw released | Each team's speakers | The round's draw is released (panels show "TBA" until revealed) |
| Draw released | Each allocated adjudicator | The draw is released **and** panels are revealed |
| Team points | Each team's speakers | Results are published, the round is not silent and public results are on |
| Ballot receipt | The submitting adjudicator | They submit a ballot from their private URL |

How they work:

- The server reads the **cloud copy**, so a release is emailed only after it has been **uploaded**. Each upload sends whatever is due; the Email page also has **Send due notifications now**.
- Turning an event on first marks rounds already released in the cloud as skipped, so you do not email old rounds.
- Each (event, round) is logged; recipients are sent in chunks of at most 100 per request, each claimed in a transaction first, so concurrent triggers do not double-send. Ballot receipts are sent once per ballot.
- Running team points use released, non-silent preliminary rounds only. Teams without a confirmed result get no email. Elimination rounds are not covered.
- Each send appears in the history as an automatic notification. A claimed chunk that fails is not retried automatically; use **Retry failed**.
- A failing ballot receipt never fails the ballot submission.
- Notification texts are fixed in code.

## Deliverability tips

- Use an SMTP provider that authenticates your sending domain (SPF/DKIM), and set `SMTP_FROM` to an address on that domain.
- Check your provider's daily limit against teams × speakers × rounds.
- Emails are plain text only.
