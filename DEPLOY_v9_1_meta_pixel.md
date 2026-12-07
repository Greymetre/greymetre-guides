# Site v9.1: Meta Pixel on the meeting pages (07-Dec-2026)

For Vaibhav. Deploy `Greymetre_Guides_Site_v9_1.zip` exactly like v9 (`npx vercel@latest --prod` from the site folder). It is v9 plus the Meta Pixel on three pages. Nothing else changes.

## What is new
| Page | Change |
|---|---|
| `inventory/index.html` (go.greymetre.com/inventory) | Meta Pixel base code in `<head>` (PageView) and a `Lead` event after a successful form submit |
| `demo/index.html` (go.greymetre.com/demo) | Same |
| `replay/index.html` (go.greymetre.com/replay) | Same |

- Pixel ID: **1026378669871480** (already created in our ad account).
- `Lead` fires only when `/api/meeting` accepts the form. It does not fire on a validation error, a network failure or the spam trap. It carries `content_name` = consult / demo / replay and the `utm_source` from the URL.
- The guide pages, brief pages, PDFs and all `api/` files are unchanged.

## Environment
Nothing new. Do NOT change `GUIDE_LINK_SECRET` or any other variable.

## After deploying, test (10 minutes)
1. Open Events Manager: https://business.facebook.com/events_manager2/list/pixel/1026378669871480/test_events (Anadi can share access, or do this step with you on a call).
2. In **Test events**, enter `https://go.greymetre.com/inventory?utm_source=TEST-pixel` and click **Open website**.
3. Check that a **PageView** shows up in Test events within a minute.
4. Submit the form with your own details. Check that a **Lead** event shows up, with `content_name: consult`.
5. Repeat steps 2–4 on `https://go.greymetre.com/demo?utm_source=TEST-pixel`. The Lead should show `content_name: demo`.
6. Check that the alert email still arrives and the thank-you panel still shows. Nothing about the form itself should change.

Optional: the **Meta Pixel Helper** Chrome extension shows the same events on the page.

## If a browser ad blocker is on
Ad blockers stop the Pixel. Test in a normal Chrome window with extensions off, or on a phone.
