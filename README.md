# Gated webinar replay page

I built this page at LongHash Ventures to share a webinar replay in exchange for an email address. Visitors fill in a short form. The page sends the lead to HubSpot, logs the conversion in Google Analytics, and then plays the video on the same page.

It is one static HTML file with no framework and no build step, hosted on Vercel.

This is a portfolio copy. The HubSpot, YouTube and Analytics IDs are placeholders.

## How it works

1. The page reads UTM tags from the URL, so each channel (email, LinkedIn, X) shows up separately in reports.
2. The form asks for email and investor type. An accredited-investor question shows only when the visitor picks an investor type.
3. On submit, the page checks the email format and posts the lead to the HubSpot Forms API.
4. It fires a GA4 `webinar_form_submit` event with the source, medium, campaign and investor type.
5. The form hides and the YouTube replay loads and plays in place. There is no redirect, so fewer people drop off.

## Set it up

Edit the `CONFIG` block near the end of `index.html`:

```js
HS_PORTAL_ID: 'YOUR_HUBSPOT_PORTAL_ID',
HS_FORM_GUID: 'YOUR_HUBSPOT_FORM_GUID',
YT_VIDEO_ID:  'YOUR_YOUTUBE_VIDEO_ID',
GA_ID:        'G-XXXXXXXXXX',
```

Then deploy the folder to any static host. `vercel.json` sets clean URLs and security headers (`X-Frame-Options: DENY`, `nosniff`, a strict referrer policy).
