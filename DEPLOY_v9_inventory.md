# Site v9: inventory call page for the AV09 Meta ad (04-Dec-2026)

For Vaibhav. Deploy `Greymetre_Guides_Site_v9.zip` exactly like v8.1 (`npx vercel@latest --prod` from the site folder). It is v8.1 plus one page and a small change to the meeting handler.

## What is new
| Path | What it is |
|---|---|
| `inventory/index.html` | Landing page for the AV09 inventory ad, served at `https://go.greymetre.com/inventory`. Offer: free 30-minute consulting call. |
| `api/meeting.js` | Accepts a third request type, `consult`, next to `demo` and `replay`. The confirmation email now uses one line per request type. Demo and replay behave exactly as before. |

## Environment
Nothing new. Same `RESEND_API_KEY`. Do NOT change `GUIDE_LINK_SECRET`.

## After deploying, check (5 minutes)
1. On a phone, open `https://go.greymetre.com/inventory?utm_source=TEST-av09` and submit with your own email and mobile.
2. The thank-you panel shows, and the calendar button opens Calendly.
3. The prospect email arrives with subject **"Your free 30-minute consulting call: next step"**.
4. anadi@greymetre.com gets **"Meeting request: <name>, <company> (consult)"** with the mobile number at the top.
5. `https://go.greymetre.com/demo` and `/replay` still submit as before.

## Tracking
No script change. `guide_downloads_sync.py` already reads every `MEETING_REQUEST_JSON` line, so these requests land in `Code/data/meeting_requests.csv` with `offer = consult` and `utm_source = meta-av09-talk`.
