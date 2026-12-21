<p align="center"><img src="assets/icon.png" alt="Agendo" width="160"></p>

# Agendo plugin for Claude

Privacy policy: [agendoapp.it/privacy](https://agendoapp.it/privacy)

This repository is the Agendo plugin for Claude: `.claude-plugin/plugin.json` is the manifest and `.mcp.json` holds the server address and `assets/icon.png` is the plugin icon. It contains no code: all tools run on the Agendo server.

Agendo (https://agendoapp.it) is an online booking platform for Italian professionals such as psychologists, physiotherapists, nutritionists, coaches and consultants. This plugin connects Claude to the Agendo MCP server at `https://agendoapp.it/mcp`.

It works in two ways:

- Without a token, Claude can find a professional, read their services and free times, and book an appointment for you.
- With a professional's personal token (Agendo › Impostazioni › App e assistenti AI), Claude can also read and manage that professional's own agenda. The token can be revoked at any time from the same page.

## What the tools can do

Most tools only read data. The 8 tools below change data or have effects outside Claude: they can **send** emails, **delete** (cancel) bookings and days off, **publish** or hide services, record **payments** and **change access** to booking times. Their descriptions on the server start with "WRITE ACTION" and they are marked as not read-only (cancel and remove are also marked destructive), so Claude asks you to confirm before using them.

### Tools that send, publish, delete, pay or change access

| Tool | Token | What it does |
|---|---|---|
| `book_appointment` | No | Creates a real booking and **sends** emails: a confirmation to the client, with a link to manage or cancel it, and a notification to the professional. It adds the event to the professional's connected calendar. If the professional turned them on, a reminder and a follow-up message (email or WhatsApp Business) are **sent** later. For paid services it may return a payment link: the tool does **not** pay. The client pays only if they open the link and pay with SumUp, PayPal or Satispay. |
| `cancel_appointment` | Yes | **Cancels (deletes)** a booking, **sends** a cancellation email to the client and removes the calendar event. It does not refund payments. |
| `reschedule_appointment` | Yes | Moves a booking to a new time, **sends** the updated invitation to the client and updates the calendar event. |
| `mark_appointment_paid` | Yes | Records that the client **paid** on site. It does not charge any card or move money. If the professional turned on automatic invoicing, the invoice is issued. |
| `set_service_active` | Yes | **Publishes** a service on the professional's public booking page or hides it, which **changes who can book** it. |
| `add_closure` | Yes | Adds days off or special working hours, which **changes the times clients can book**. Existing bookings are not cancelled. |
| `remove_closure` | Yes | **Deletes** a day off or special-hours entry, which reopens those times to bookings. |
| `set_appointment_notes` | Yes | Overwrites the private notes on a booking. Nothing is sent to the client. |

No tool sends SMS, publishes social posts, charges or refunds payments, or changes user accounts, passwords or tokens. WhatsApp messages are never sent directly by a tool: only the professional's own reminders after a booking, if turned on.

### Read-only tools

| Tool | Token | What it does |
|---|---|---|
| `search_professionals` | No | Finds professionals by name, profession, city or service. |
| `get_professional` | No | Reads a professional's profile, services, prices, booking rules and privacy notice link. |
| `get_availability` | No | Lists free times for a service, up to 14 days. |
| `find_nearest_slots` | No | Checks a preferred time and lists the nearest free times. |
| `get_my_account` | Yes | Reads the professional's account and subscription status. |
| `get_agenda_summary` | Yes | Reads today's appointments, the next appointment and monthly totals. |
| `list_my_appointments` | Yes | Lists the professional's bookings. |
| `get_appointment` | Yes | Reads one booking in full, including answers and notes. |
| `get_free_slots` | Yes | Lists free times on a date, for moving a booking. |
| `list_my_services` | Yes | Lists the professional's services. |
| `list_closures` | Yes | Lists upcoming days off and special hours. |

## Privacy

Before booking, Claude must show the professional's privacy notice and get your explicit acceptance. Bookings for minors are possible only from the web page. With a token, the client data Claude reads is passed to Anthropic. Agendo privacy policy: [agendoapp.it/privacy](https://agendoapp.it/privacy). Terms: https://agendoapp.it/termini.

## Support

Documentation: https://agendoapp.it/sviluppatori. Support: support@agendoapp.it. Publisher: ACIDSOFT S.R.L.

## License

Copyright (c) 2026 ACIDSOFT S.R.L. (www.acidsoft.net). See [LICENSE](LICENSE).
