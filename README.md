# n8n workflow pack

Three generic n8n workflows you can import and adapt. They use placeholder credentials and example.com addresses only. Nothing here is connected to a live service.

The workflows are inactive when you import them. Add your own credentials, update the example addresses, then turn them on when you are ready.

## What's in the pack

| File | What it does |
|---|---|
| `workflows/enquiry-form-to-email.json` | Accepts a website enquiry through a webhook and emails you the details |
| `workflows/booking-reminder.json` | Accepts a new booking, waits until 24 hours before the appointment, then emails the customer a reminder |
| `workflows/ai-content-draft.json` | Accepts a topic, asks an AI model for a draft, and emails that draft to you for review |

## How to import

1. Open your n8n instance.
2. Go to **Workflows**, then the menu in the top right, and choose **Import from File**.
3. Select one of the JSON files in `workflows/`.
4. n8n will warn that the credential IDs are placeholders. That is expected. Create or pick your own credentials for email (and for the AI workflow, your API key).
5. Replace `hello@example.com`, `notify@example.com` and `editor@example.com` with your addresses.
6. Save the workflow. Test it with a sample payload before you activate it.

## 1. Website enquiry form to email

Webhook path: `enquiry-form` (POST).

Send a JSON body such as:

```json
{
  "name": "Jordan Lee",
  "email": "jordan@example.com",
  "phone": "(02) 5550 1234",
  "message": "I would like to book a 60 minute session next week."
}
```

The workflow emails `hello@example.com` from `notify@example.com` with the enquiry, then replies to the webhook with a short thank-you.

Point the contact form on your site at the production webhook URL n8n gives you after import. The [small-business-site-template](https://github.com/twistyworksandservices-stack/small-business-site-template) is a simple static form you can hook up the same way.

## 2. Booking reminder

Webhook path: `new-booking` (POST).

Send a JSON body such as:

```json
{
  "name": "Jordan Lee",
  "email": "jordan@example.com",
  "service": "60 minute remedial massage",
  "appointmentAt": "2026-12-15T10:00:00+11:00"
}
```

`appointmentAt` should be a full timestamp, including the time zone. The workflow stores a reminder time 24 hours earlier, waits until then, and emails the customer. If you book something less than 24 hours away, check the Wait node settings so it still behaves the way you want.

You can replace the webhook later with your booking tool's own trigger.

## 3. AI content-draft pipeline

Webhook path: `content-draft` (POST).

Send a JSON body such as:

```json
{
  "topic": "Five stretches for tight shoulders after desk work",
  "audience": "busy adults who sit a lot",
  "tone": "plain and practical",
  "format": "short blog post"
}
```

The workflow posts that brief to `https://api.example.com/v1/chat/completions`. That host is a placeholder. After import, change the URL to your real provider (for example an OpenAI-compatible endpoint) and attach an API key credential. The draft is then emailed to `editor@example.com` so a person can review it. It does not publish anything on its own.

The example request body follows a common chat-completions shape:

```json
{
  "model": "replace-with-your-model",
  "messages": [
    { "role": "system", "content": "You write clear drafts in Australian English." },
    { "role": "user", "content": "the brief" }
  ]
}
```

Adjust the body if your provider uses a different API.

## Credentials

Every credential in these files is named as a placeholder, with the id `REPLACE_ME`. n8n will not find a matching credential on your instance. Create your own SMTP (or email) account, and an HTTP header or API credential for the AI workflow, then select them on the nodes.

Do not put real API keys, passwords or webhook URLs into the JSON files.

## Licence

MIT. See [LICENSE](LICENSE).
