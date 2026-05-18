# Privacy Policy — BINO

**Effective Date:** May 18, 2026
**Last Updated:** May 18, 2026

This Privacy Policy describes how **BINO** ("we", "our", "us", or "the App") — operated by **Leonard Betrand** ("the Developer") — collects, uses, stores, and protects your information when you use the BINO mobile application, an AI-assisted Bible study and journaling tool.

By using BINO, you agree to the practices described in this Policy. If you do not agree, please discontinue use of the App.

---

## 1. Contact Information

- **Developer:** Leonard Betrand
- **App:** BINO (Bible study & AI journaling)
- **Email:** leonard.betrand@gmail.com
- **Country:** Indonesia
- **Data Region:** Asia (Southeast 2 — Jakarta)

For any privacy questions, data requests, or complaints, contact us at the email above. We will respond within **7 business days**.

---

## 2. Summary — What You Need to Know

| What | Yes / No |
|---|---|
| We sell your data | **No, never.** |
| We train AI models on your data | **No.** Your conversations are not used to train Anthropic, OpenAI, or Google models. |
| Your voice recordings are kept | **Only if you choose to save them.** Otherwise, they are deleted after transcription. |
| You can delete your account & data | **Yes**, anytime, in-app or by emailing us. |
| Bible reading is tracked | Only locally and in your private cloud account, never shared. |
| Children under 13 can use the App | **No.** BINO is intended for users **13 years and older**. |
| Data leaves Indonesia | **Yes** — AI processing happens on US-based servers (Anthropic, OpenAI, Google). See Section 6. |

---

## 3. Information We Collect

### 3.1 Information You Provide

| Category | Examples |
|---|---|
| **Account information** | Email address, display name, profile photo (optional), language preference |
| **Authentication data** | Sign-in tokens via Firebase Authentication (Google Sign-In, Apple Sign-In, or email) |
| **User-generated content** | Bible notes, highlights, tags, folder structures, custom verse marks |
| **Chat messages** | Text you send to the in-app AI assistant |
| **Voice recordings** | Audio you record using the AI Recording feature, transcripts generated from those recordings |
| **Subscription information** | Purchase status, tier (Free/BINO+/BINO Pro), trial status — via RevenueCat |
| **Community content** | Posts, comments, shared verses, friend connections (if you opt in to community features) |
| **Support communications** | Messages you send us by email |

### 3.2 Information Collected Automatically

| Category | Examples |
|---|---|
| **Device information** | Device model, OS version, app version, language, time zone |
| **Usage data** | Features accessed, screens viewed, AI requests count, tokens consumed |
| **Bible reading activity** | Books opened, chapters read, reading time, reading streaks (stored in your private account) |
| **Diagnostic data** | Crash logs, performance metrics (via Firebase Crashlytics) |
| **Token usage** | AI request counts, voice character counts (for fair-usage tier limits) |

### 3.3 Information We Do **Not** Collect

- We do **not** collect precise GPS location.
- We do **not** access your contacts.
- We do **not** access your photos beyond what you explicitly attach (camera/gallery picker per request).
- We do **not** use third-party advertising trackers.
- We do **not** sell personal data to data brokers.

---

## 4. How We Use Your Information

We use your information only for the following purposes:

1. **Provide core functionality** — display Bible text, save your notes/highlights, sync across devices.
2. **AI-powered features** — process your chat messages, voice recordings, and notes through AI providers (see Section 5).
3. **Account management** — authenticate you, manage subscriptions, recover lost accounts.
4. **Improve the App** — analyze crash logs and aggregated usage to fix bugs (anonymized).
5. **Enforce usage limits** — track AI token consumption per fair-usage policy.
6. **Communicate with you** — send transactional emails (purchase receipts, password resets). We do **not** send marketing emails without explicit opt-in.
7. **Legal compliance** — comply with applicable laws and respond to lawful requests.

We do **not** use your information for:
- Selling, renting, or trading to third parties.
- Training, fine-tuning, or improving any AI model.
- Advertising or ad personalization.
- Building profiles for behavioral targeting.

---

## 5. Third-Party Service Providers (Sub-processors)

BINO relies on the following third-party services. Each is bound by data-processing agreements and industry-standard security obligations.

| Provider | Purpose | Data Processed | Location |
|---|---|---|---|
| **Google Firebase** (Authentication, Firestore, Cloud Storage, Cloud Functions, Crashlytics) | Account, sync, storage, backend | All user data | asia-southeast2 (Jakarta), with some metadata in US |
| **Anthropic (Claude API)** | AI chat (non-Quick modes), note AI | Chat text + system prompts | US |
| **Google Gemini API** | AI chat (Quick mode), auto-verse, summarization | Chat text | US / regional |
| **OpenAI (Whisper API)** | Voice recording transcription | Audio file (transient) | US |
| **Google Cloud Text-to-Speech** | Voice Mode synthesis | Generated speech text | US / regional |
| **RevenueCat** | Subscription management, receipt validation | Purchase data, anonymized user ID | US |
| **Apple App Store** | Payment processing (iOS) | Payment + subscription data | Apple's region |
| **Google Play Billing** | Payment processing (Android) | Payment + subscription data | Google's region |
| **Firebase Cloud Messaging** | Push notifications (optional) | Device token | Global |

**Important AI Disclosure:**

When you use AI features, the following happens:

- **Chat messages** are sent to Anthropic or Google AI servers via Firebase Cloud Functions. Anthropic's policy states they do **not** train on API data. Google's Gemini API similarly does not train on paid API requests.
- **Voice recordings** are uploaded to Firebase Storage temporarily, then sent to OpenAI Whisper for transcription. OpenAI states API audio is **not used to train models**.
- **AI responses are generated automatically and may contain errors.** AI is not a substitute for theological, medical, legal, or emergency guidance. See our Terms of Service.

Each provider's privacy policy:
- Anthropic: https://www.anthropic.com/legal/privacy
- OpenAI: https://openai.com/policies/privacy-policy
- Google Cloud: https://cloud.google.com/terms/cloud-privacy-notice
- Firebase: https://firebase.google.com/support/privacy
- RevenueCat: https://www.revenuecat.com/privacy

---

## 6. International Data Transfers

Although BINO's primary data region is Indonesia (asia-southeast2), AI processing requires sending data to providers in the United States and other regions.

We rely on the following safeguards for international transfers:
- **Standard Contractual Clauses (SCCs)** with each sub-processor.
- **End-to-end TLS encryption** for all data in transit.
- **Encryption at rest** for all stored data.
- **Data minimization** — we send only what is necessary to fulfill your request.

By using AI features, you consent to this cross-border transfer.

---

## 7. Data Retention

| Data Type | Retention |
|---|---|
| Account information | Until account deletion |
| Notes, highlights, journal entries | Until you delete them or close account |
| Chat history | Stored in your account; deletable per conversation, all-at-once, or by closing account |
| Voice recordings | **Deleted immediately after transcription unless you explicitly choose "Save audio"** |
| Saved voice recordings | Until you delete them |
| Crash logs | 90 days |
| Subscription records | Required by Apple/Google for at least 7 years (legal/tax compliance) |
| Anonymized usage analytics | Indefinite (no personal identifiers) |

Upon account deletion, all personal data is removed from our active systems within **30 days**, except records required for legal, tax, or fraud-prevention purposes.

---

## 8. Your Rights

Depending on your jurisdiction (GDPR, CCPA, Indonesian PDP Law), you may have the following rights:

| Right | How to Exercise |
|---|---|
| **Access** your data | Email us — we provide a JSON export within 14 days |
| **Correct** inaccurate data | Edit in-app (Profile, Notes, etc.) |
| **Delete** your data | In-app: Settings → Account → Delete Account. Or email us. |
| **Export** your data | In-app: Settings → Export Data (notes, highlights, chat history) |
| **Withdraw consent** | Disable AI features in Settings; cancel subscription via App Store/Play Store |
| **Object to processing** | Email us with specifics |
| **Lodge a complaint** | With your local data protection authority |

**Account Deletion** (Apple-required since 2022): You can delete your account and all associated data from **Settings → Account → Delete Account**. Deletion is permanent and cannot be undone.

---

## 9. Children's Privacy

BINO is **not directed to children under 13**. We do not knowingly collect personal information from children under 13.

For users between 13–17, we recommend parental supervision when using AI features. AI-generated content is not curated for minors and may include theological discussion that requires mature understanding.

If we learn that a child under 13 has provided personal information, we will delete it promptly. Parents may contact us at leonard.betrand@gmail.com.

---

## 10. Security

We implement industry-standard security measures:

- **Encryption in transit:** TLS 1.2+ for all network traffic.
- **Encryption at rest:** AES-256 via Firebase / Google Cloud.
- **Authentication:** Firebase Auth with optional MFA.
- **Access control:** Strict Firestore security rules limit data access per user.
- **Backend isolation:** All AI API calls proxied through Firebase Cloud Functions — your device never holds raw API keys.
- **Code review & static analysis:** Regular audits.

However, **no system is 100% secure**. If a breach occurs that materially affects your data, we will notify affected users within **72 hours** as required by applicable law.

---

## 11. Bible Content & Licensing

Bible translations available in BINO include:

- **Terjemahan Baru (TB)** — licensed from **Lembaga Alkitab Indonesia (LAI)**. Per the terms of our license with LAI, **TB is provided to all users free of charge**, regardless of subscription tier. TB will never be locked behind any paid feature in BINO. Use of LAI content is for personal, non-commercial Bible study only — you may not export, redistribute, or republish TB text outside BINO.
- **Public-domain translations** (KJV, ASV, WEB, BBE, YLT, and others) — available free to all users.

**Free Bible Access Commitment:** Reading Bible text in any translation, in any language available within BINO, is and will always be **free**. Only AI-powered services that operate on top of Bible content (chat, summarization, voice synthesis, transcription) are subject to subscription tiers.

Bible text itself is not personal data; however, the verses you read, mark, or highlight constitute your personal usage record and are treated under this Policy.

---

## 12. AI Content Notice

AI-generated content in BINO (chat responses, summaries, transcriptions, auto-verse suggestions) is produced by third-party machine-learning models and:

- **May be inaccurate, incomplete, or misleading.**
- Does **not** represent the views of BINO, the Developer, or any church.
- Is **not** a substitute for pastoral counseling, theological authority, medical advice, legal advice, or emergency services.
- Should **always** be verified against Scripture itself and trusted human sources.

You are solely responsible for how you act on AI-generated content.

---

## 13. Cookies & Local Storage

BINO is a mobile app and does **not** use web cookies. However, we use:

- **SharedPreferences / NSUserDefaults** — for local app settings (theme, voice preset, etc.).
- **Hive local database** — for offline caching of notes and Bible content.
- **Firebase local cache** — for offline-first user experience.

These are stored on your device only and not transmitted unless required for sync.

---

## 14. Changes to This Policy

We may update this Privacy Policy from time to time. When we do:

- We update the "Last Updated" date at the top.
- For material changes, we notify you via in-app banner or email.
- Continued use of BINO after changes constitutes acceptance.

---

## 15. Governing Law

This Privacy Policy is governed by:
- **Republic of Indonesia** law (UU No. 27/2022 — Personal Data Protection Law),
- and applicable international frameworks (GDPR for EU users, CCPA for California users).

Any disputes shall be resolved in the courts of **Indonesia**, unless local law mandates otherwise.

---

## 16. Contact Us

For privacy inquiries, data requests, or complaints:

**Email:** leonard.betrand@gmail.com
**Subject line:** "BINO Privacy Request"

We respond to all verified requests within **7 business days**.

---

*This Privacy Policy was last revised on May 18, 2026.*