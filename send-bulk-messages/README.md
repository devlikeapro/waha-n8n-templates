[<- Back](/)

# Send Bulk Messages API

[**template.json**](./template.json)

![](workflow.png)

## How it works
Send bulk messages to the phone numbers and at the end send an email.

## Set up steps
- **Copy** template and **Paste** in n8n (Ctrl+V), or **Import From URL** 
- Configure **WAHA API** credentials and select it for all WAHA nodes
- Configure your **PostgresSQL** credentials and set it to all **PostgresSQL** nodes
- Configure your **SMTP** credentials and set it to the **Email** node
- **Run** once the migration
- Activate the workflow in n8n.
- Open the **POST :session/bulk** Webhook node and copy its **Production URL**. Replace `:session` in the URL with the name of your running WAHA session (for example, `default`).

Send the message list directly to that URL from your application or with curl.

```bash
BULK_URL='paste your production URL with the session name here'
curl -X POST -H "Content-Type: application/json" -d '[
    {
        "text": "Hi there!",
        "phone": "123123"
    },
        {
        "text": "Hi there!",
        "phone": "123123"
    },
        {
        "text": "Hi there!",
        "phone": "123123"
    },
    {
        "text": "Hi there!",
        "phone": "123123"
    }
]' "$BULK_URL"
```

It'll send the message to the phone numbers and at the end send an email, 
and you can check database for the status of the messages.
