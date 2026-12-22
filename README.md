# InvestingFlows website

The public website at **https://investingflows.com**: an information and contact site for InvestingFlows' three advisory services (Financial Consulting, Business Development, M&A Consulting). Nothing is sold on the site; visitors send an enquiry.

## How it works

- The whole site is one file: `index.html` (HTML, CSS and JavaScript together, no build step).
- **Netlify** hosts the site. Every change saved to the `main` branch here goes live automatically within about a minute.
- The domain is registered at GoDaddy. The main domain (`@`) points to Netlify (A record `75.2.60.5`); `www` follows it.

## Making a change

1. Open `index.html` on GitHub and click the pencil icon (Edit), or ask Claude to make the change.
2. Edit the text you want.
3. Click **Commit changes**. The live site updates in about a minute.

If something goes wrong, the previous version can be restored from the file's History here, or with one click in Netlify (Deploys → pick an earlier deploy → Publish).

## Important rules

- **Do not change the email DNS records** at GoDaddy (MX, autodiscover, TXT/SPF, DKIM, DMARC). They run info@investingflows.com.
- **Do not change** the `ai`, `app`, `n8n` or `preview` DNS records. They run the InvestingFlows AI platform and related tools.
- Brand: navy `#0b1f3a` with gold `#c9a227`; headings in Sora, body in Inter.

## Contact details used on the site

- Email: info@investingflows.com
- Phone / WhatsApp: +30 694 340 0269
- Office: 78 Georgiou Papandreou, 54655 Thessaloniki, Greece

## Contact form

The form currently opens the visitor's email app with the enquiry ready to send. To have enquiries delivered straight to the inbox, create a form at formspree.io and paste its address into the `FORM_ENDPOINT` line near the bottom of `index.html`.
