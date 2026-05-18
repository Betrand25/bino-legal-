# BINO Legal Documents

This folder contains the legal documents required for App Store and Google Play submission.

## Files

| File | Purpose | Where to Show |
|---|---|---|
| [privacy-policy.md](./privacy-policy.md) | How user data is handled | App Store Connect "Privacy Policy URL" + Play Console "Privacy Policy" + In-app Settings |
| [terms-of-service.md](./terms-of-service.md) | Legal agreement with user | In-app Settings + App Store description + paywall screen |
| [subscription-disclosure.md](./subscription-disclosure.md) | Subscription terms disclosure | **Inside paywall screen** (Apple/Google requirement) |

---

## How to Host These Documents

### Option 1 — GitHub Pages (Free, Recommended)

1. Create a new public repo `bino-legal` on GitHub.
2. Copy the three `.md` files into it.
3. Add a `_config.yml`:
   ```yaml
   theme: jekyll-theme-minimal
   title: BINO Legal
   ```
4. Enable GitHub Pages: **Settings → Pages → Source: main branch**.
5. Your URLs will be:
   - `https://<username>.github.io/bino-legal/privacy-policy`
   - `https://<username>.github.io/bino-legal/terms-of-service`
   - `https://<username>.github.io/bino-legal/subscription-disclosure`

### Option 2 — Notion Public Pages

1. Create a Notion page for each file.
2. Paste markdown content.
3. Share → **Share to web**.
4. Copy the public URLs.

### Option 3 — Custom Domain (Best for Professional Look)

If you own a domain (e.g., `bino.app`), point to GitHub Pages or Vercel:
- `https://bino.app/privacy`
- `https://bino.app/terms`
- `https://bino.app/subscription`

---

## Where to Use These URLs

### App Store Connect (iOS)
- **App Privacy Policy URL** — required field
- **EULA** — optional (Apple has default EULA; we recommend submitting our own ToS link)
- **App Description** — link to ToS at bottom

### Google Play Console (Android)
- **Privacy Policy URL** — required, must be live before submission
- **App Content → Data Safety form** — based on our Privacy Policy section 3

### Inside the App
- Settings → Privacy Policy (open WebView with privacy-policy URL)
- Settings → Terms of Service (open WebView with terms URL)
- Paywall screen → "By subscribing, you agree to our Terms of Service and Privacy Policy" with both URLs as taps

---

## Before You Publish — Customize These Fields

Search and replace any placeholder if you want to:
- Change developer name from "Leonard Betrand" if you register as a company/UMKM with different name
- Update contact email if you use a domain email (e.g., `support@bino.app`)
- Update dates when republishing after edits
- Add your company registration number (NPWP / NIB) when you have UMKM

---

## Apple's AI-Specific Requirements (2024-2025 Updates)

Our Privacy Policy already covers Apple's new AI-related disclosure requirements:

- ✅ Sub-processor list with each AI provider (Section 5)
- ✅ Statement that we don't train AI on user data
- ✅ Voice recording handling disclosure
- ✅ Cross-border data transfer notice (Section 6)
- ✅ AI accuracy disclaimer (Section 12)
- ✅ Crisis hotline references for mental-health-related AI use (in ToS Section 8)

## Google Play's Data Safety Form

When you fill the Data Safety form in Play Console, refer to **Section 3** of the Privacy Policy. We collect:

- **Personal info**: email, name
- **Photos and videos**: only if user uploads (chat attachment)
- **Audio**: voice recordings (user-initiated)
- **Messages**: chat conversations (user-initiated)
- **App activity**: features used, reading activity
- **App info & performance**: crash logs, diagnostics
- **Device or other IDs**: device identifier for Firebase

Mark all as:
- Collected: Yes
- Shared: Yes (with AI sub-processors)
- Required vs optional: depends on feature
- Encrypted in transit: Yes
- User can request deletion: Yes

---

## Renewal Reminders

- Privacy Policy and ToS should be reviewed **every 6 months** for accuracy.
- Update them if:
  - You add a new AI provider
  - You change subscription pricing
  - You add new data collection
  - Indonesia's PDP Law or relevant regulations change
- After each material update, set a new "Last Updated" date and notify users via in-app banner.
