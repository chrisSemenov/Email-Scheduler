# Email Scheduler (SMTP + Excel + Templates)

This project is a small “email outbox” system:

- You prepare a list of emails in an Excel file (who to send to, when to send, and what template to use).
- The script imports that Excel file into a local database (`outbox.sqlite`).
- A worker process continuously checks what emails are “due” (based on time) and sends them through SMTP.

It is designed so you can:

- Schedule emails for the future.
- Personalize each email using placeholders like `{first_name}` or `{company}`.
- Add *unlimited* extra columns to your Excel file and use them in templates (no code changes required).


## Who This Is For

Non-technical explanation:

- Think of the Excel file as your “send plan”. Each row is one email you want to send.
- Think of the `templates/` folder as your “message drafts”. The draft contains placeholders.
- When you run the importer, each row is combined with the template to generate a real subject + body.
- The database remembers what should be sent and when.
- The worker sends emails automatically once the scheduled time arrives.


## What’s In This Repo

- `main.ipynb` — the full implementation (import + queue + send worker).
- `queue.xlsx` — an example Excel queue file (you replace/edit this).
- `templates/` — text (and optionally HTML) email templates.
- `outbox.sqlite` — the local database file where queued/sent emails are stored.


## How To Run

This project currently lives in a Jupyter notebook (`main.ipynb`). You run it by executing the cells.

1) Install Python

- Recommended: Python 3.10+ (Python 3.9+ also works).

2) Install dependencies

```bash
pip install pandas openpyxl
```

3) Open and run the notebook

- Open `main.ipynb` in Jupyter / VS Code.
- Run the cells from top to bottom.

The last cells typically:

- Import from Excel into the outbox database
- Start the sending worker loop


## Excel File Format (Queue)

The importer reads `queue.xlsx` from the sheet named `Emails`.

Each row is one email to schedule.

### Required Columns

These columns must exist (exact names):

- `to_email`
  - Recipient email address.
  - The importer lowercases it and validates it looks like an email.

- `send_at_local`
  - The time you want the email to be sent, interpreted in the project’s configured “local” timezone (see Time Zones section).
  - Excel date/time cells work.
  - Text formats also work, for example:
    - `2026-01-19 12:33:00`
    - ISO format (for example `2026-01-19T12:33:00`)

- `template_id`
  - Which template file to use.
  - Example: `intro` means the project loads `templates/intro.txt` (and optionally `templates/intro.html`).

- `subject_template`
  - The email subject line, with placeholders.
  - Example: `Hello {first_name} from {company}`

### Optional Columns

You can add other columns. Some common ones:

- `mailbox_key`
  - Which sending mailbox/account to use.
  - If you leave it blank, the sender is chosen automatically in a round-robin cycle.

And you can add any personalization fields you want:

- `first_name`, `company`, `pain`, `area`, etc.


## Unlimited Excel Fields (How Personalization Works)

The most important feature of this project is that you can add *unlimited columns* to the Excel file, and you can use every column inside templates.

How it works internally:

- When importing, the code converts each Excel row into a dictionary called `variables`.
- `variables` contains **all columns from the row** (not just the required ones).
- When building the subject and body, the template is rendered with Python’s string formatting:
  - Placeholders look like `{column_name}`

Practical result:

- If your Excel file has a column named `linkedin_url`, you can write `{linkedin_url}` inside:
  - `subject_template` (in Excel)
  - `templates/<template_id>.txt`
  - `templates/<template_id>.html` (optional)

No code changes needed.

### Column Naming Rules (Important)

Template placeholders use Python’s `{name}` formatting rules.

To keep everything working reliably, use column names like:

- `first_name`
- `company`
- `linkedin_url`

Avoid spaces and special characters in column headers (for example `First Name`), because they may not be valid placeholder names.

### Writing a Literal `{` or `}`

If you need curly braces as normal text (not placeholders), escape them by doubling:

- Write `{{` to display `{`
- Write `}}` to display `}`

### Missing Values

- If a column exists but the cell is empty, it becomes an empty string.
- If your template references a placeholder that does not exist in the Excel file, it is also replaced with an empty string.
  - This prevents the script from crashing because of a missing field.

### Example

Given this Excel row:

- `first_name = Maria`
- `company = Example Ltd`

And this template in `templates/intro.txt`:

```text
Hey {first_name},

Saw {company} and noticed {pain}.
I can help automate {area} using Python + AI.

Worth a quick chat?

- Christian
```

The final email body will replace `{first_name}` and `{company}` using the Excel row.

If `pain` or `area` are missing in that row, they become blank.


## Templates Folder

Templates live in `templates/`.

For a `template_id` like `intro`:

- Required: `templates/intro.txt`
- Optional: `templates/intro.html`

If an HTML template exists, the project sends a multipart email:

- Plain text version from `.txt`
- HTML version from `.html`

If the `.html` file does not exist, only a plain text email is sent.


## Time Zones (How Scheduling Works)

This project uses a single “local scheduling timezone” that is hard-coded at the top of the notebook:

- `TZ_LOCAL = zoneinfo.ZoneInfo("Europe/Sofia")`

This matters because your Excel file contains `send_at_local`, which is interpreted as being in that timezone.

### What You Enter in Excel

- You enter the date/time you *mean locally* (Europe/Sofia).
- Example: `2026-01-19 12:33:00` means “send at 12:33 Sofia time”.

### What The System Stores

When an email is queued, two timestamps are stored:

- `send_at_local`
  - The scheduled time in Europe/Sofia timezone (saved as an ISO string, including offset).

- `send_at_utc`
  - The same moment converted to UTC (also saved as an ISO string).

The worker decides whether something is due by comparing:

- `send_at_utc` (stored) <= `now_utc` (current UTC time)

This is important because:

- UTC comparisons are unambiguous.
- Daylight Saving Time changes are handled correctly because `Europe/Sofia` automatically switches between EET and EEST.

### Daylight Saving Time (DST)

Because the timezone is a real IANA timezone (`Europe/Sofia`), the conversion from local time to UTC automatically uses the correct offset for that date.

Example idea:

- In winter Sofia may be `+02:00`.
- In summer Sofia may be `+03:00`.

You still type “local clock time” in Excel, and the system calculates the correct UTC time for that date.

### If Your Computer Is in a Different Time Zone

This project does *not* rely on your computer’s local timezone setting for scheduling.

- It always interprets `send_at_local` as Europe/Sofia.
- That makes scheduling consistent across machines.


## Database: What Is Saved and Why

Queued and sent emails are stored in SQLite in `outbox.sqlite`.

The table is called `outbox`.

For each email, it stores (simplified):

- Who sends it: `mailbox_key`
- Who receives it: `to_email`
- What is sent: `subject`, `body_text`, and optional `body_html`
- When it should be sent: `send_at_utc` and `send_at_local` plus `tz_name`
- Delivery state: `status`, `attempts`, `last_error`, `sent_at_utc`

### Status Values

- `queued` — waiting for its scheduled send time.
- `sending` — claimed by the worker and currently being processed.
- `sent` — successfully sent.
- `failed` — permanently failed after too many retries.

### Duplicate Protection (Dedupe)

The system computes a `dedupe_key` for each email and stores it in the database with a UNIQUE index.

That means if you import the same Excel row again (same sender, recipient, subject, body, and scheduled local time), it will not create a duplicate queued email.


## Sending Logic (Worker)

The worker loop repeatedly:

1) Finds emails that are due
   - It selects rows with `status='queued'` and `send_at_utc <= now_utc`.

2) Claims them safely
   - It uses a transaction (`BEGIN IMMEDIATE`) and updates selected rows to `status='sending'` so the same email is not processed twice.

3) Sends via SMTP
   - Builds a standard email message with `From`, `To`, `Subject`.
   - Sends either:
     - text-only, or
     - text + HTML alternative.

4) Updates status
   - On success: sets `status='sent'` and saves `sent_at_utc`.
   - On failure: increments attempts and schedules a retry (see next section).

### Per-Mailbox Throttling

Each mailbox has `min_gap_seconds`.

- If the worker tries to send too quickly from the same mailbox, it re-queues the email and tries later.
- This helps avoid SMTP rate limits and keeps spacing between sends.


## Retries and Backoff

If sending fails, the worker:

- Increments `attempts`.
- Saves the error message in `last_error`.

If attempts are less than 5:

- It schedules a retry by updating `send_at_utc` to a future time.
- The delay grows exponentially (2^attempts minutes), capped at 60 minutes.

If attempts reach 5:

- It marks the email as `failed`.


## Mailboxes / SMTP Configuration (Important)

Mailboxes are currently defined in `main.ipynb` in the `MAILBOXES` list.

Each mailbox includes:

- `email`
- `password`
- `smtp_host`
- `smtp_port`
- `security` (`ssl` or `starttls`)
- `min_gap_seconds`

Security note:

- Do not commit real passwords to GitHub.
- Treat SMTP credentials like bank passwords.


## Common Customizations

Things you can change without touching the sending logic:

- Add more columns to Excel and reference them in templates.
- Add more templates in `templates/`.
- Create an HTML version of any template by adding `templates/<template_id>.html`.
- Change the scheduling timezone by changing `TZ_LOCAL`.


## Collaboration / Ideas

If you want to collaborate, request added functionality, or suggest improvements, you can reach me at:

- `christian.semenov@gmail.com`

I update this project when I have time and when there is a real need, so I am not heavily invested in active development at the moment.
That said, I am open to everything: ideas, PRs, feature requests, and collaborations.
