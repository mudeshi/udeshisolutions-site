# Udeshi Solutions Main Site

Modern static website for Udeshi Solutions.

## Open Locally

Open `index.html` in a browser.

## Contact Form

The contact form submits to a Vercel serverless function at `/api/contact`.

Set these environment variables in Vercel:

```text
RESEND_API_KEY
CONTACT_TO_EMAIL
CONTACT_FROM_EMAIL
```

`CONTACT_FROM_EMAIL` should be a verified sender address for your email provider.

## Booking Link

The site points visitors to the booking app at:

```text
https://booking.udeshisolutions.com
```
