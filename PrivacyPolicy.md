# Pixel Shooter Game — Policy (VtntGames)

**Publisher:** VtntGames
**Game:** *Pixel Shooter Game* (mobile / Android)
**Effective date:** 2025-10-27

---

## 1. Summary

This document describes the content, privacy, data, safety and moderation policies for *Pixel Shooter Game*, published by **VtntGames**, prepared for publication on Google Play. It covers what the game collects, how we use it, required disclosures for Google Play, and how we keep players safe.

---

## 2. Contact & publisher info

* **Publisher name:** VtntGames
* **Developer contact email:** ``
* **Privacy Policy URL:** [Privacy policy](https://github.com/VtntGaming/mobile-pixel-shooter-game/blob/main/PrivacyPolicy.md)

> Note: Google Play requires an active privacy policy URL on the store listing and inside the app.
---

## 3. Content & Rating

* **Game type:** Cartoon / pixel-style shooter (fictional combat).
* **Violence level:** Non-graphic, fictional cartoon violence (enemy sprites, health reduction, explosions).
* **Prohibited content:** No graphic gore, no sexual content, no hate speech, no promotion of real-world violent wrongdoing. Apps with gratuitous or graphic violence may be removed. Keep depictions non-graphic and contextualized as game mechanics.

---

## 4. Privacy & Data collection (high-level)

We are committed to user privacy and comply with Google Play data disclosure requirements.

**What we collect (examples — fill with exact items used by your app):**

* Device & diagnostics: device model, OS version, crash logs (for support & analytics).
* Identifiers: advertising ID (if used for personalized ads), installation ID.
* Optional social features: nickname, avatar (if user creates account).
* In-app payments: purchase transaction IDs (for receipts).
* No collection of sensitive personal data (e.g., precise location, contacts) unless explicitly listed and justified.

**How we use data:**

* Provide and maintain the game, leaderboards and multiplayer match-making.
* Analytics & crash reporting to improve stability.
* Fraud prevention and anti-cheat.
* Serve ads and personalization **only** if user consented (see Ads section).

**Data sharing & third parties:**

* We share analytics and ad-related data with service providers (e.g., analytics SDKs, ad networks). List third-party SDKs in your privacy policy and in Play Console data disclosures.

**Google Play Data safety:** complete the Data safety form in Play Console and ensure the privacy policy and in-app disclosures align with answers.

---

## 5. Permissions & sensitive APIs

Only request permissions necessary for features. Common examples for a mobile shooter:

* `INTERNET` — required for online features, ads.
* `BILLING` — for in-app purchases.
* `GET_ACCOUNTS` / `READ_CONTACTS` — **do not request** unless feature requires it; avoid for this genre.
* Location / Camera / Microphone — **do not request** unless the game actually uses them; if requested, declare purpose and justify in privacy policy.

Always declare any sensitive permission use inside the app and in the Play Console. If you request sensitive permissions, Google Play expects a clear explanation and privacy disclosure. ([Trợ Giúp Google][1])

---

## 6. Ads, Personalization & Monetization

* If using ads: disclose ad networks and whether ads use personal information or the Advertising ID. Provide an option to opt out of personalized ads when required by law or when offering a paid/no-ads upgrade.
* In-app purchases (IAP): use Google Play Billing for purchases of virtual currency, cosmetics, etc., and clearly label paid content. Provide restore-purchase functionality where relevant.
* No gambling mechanics or real-money gambling unless fully compliant with local laws and Google Play policies.

---

## 7. Children & Age-gating

* If your game is directed at children or likely to attract minors, follow Google Play Families policies and COPPA-related considerations. For kids-directed content you must have an appropriate privacy policy and only collect data allowed for children. If not targeted to children, still provide age gates for features that are restricted (e.g., chat, purchases).

---

## 8. Safety, moderation & player conduct

* **In-game chat / user content:** moderate or disable by default. Provide reporting tools and blocking. Keep a clear code of conduct: no harassment, hate speech, sexual content, threats.
* **Reporting:** provide an in-app "Report" function for abusive players and a direct support email (see §2).
* **Enforcement:** warn → temporary mute/ban → permanent ban for repeated violations.

---

## 9. Security & data retention

* Store only the data necessary and retain it no longer than needed (state retention periods in the privacy policy).
* Use transport security (HTTPS/TLS) for all network calls.
* Securely store any player authentication tokens; do not log secrets.
* Provide a way for users to request data deletion (contact support).

---

## 10. Intellectual property & DMCA

* Respect third-party IP. Do not include copyrighted music/assets without license.
* Provide DMCA takedown contact details in your privacy/legal page and respond promptly.

---

## 11. Compliance & legal

* Comply with applicable laws (consumer protection, taxes on purchases where applicable, data protection laws like GDPR where relevant).
* Include refund policy (Google Play handles billing refunds, but provide support info and guidance).

---

## 12. Transparency & change log

* Post privacy policy URL on store listing and inside app. Update the policy when practices change and update the effective date. ([Trợ Giúp Google][1])

---

## 13. Google Play submission checklist (quick)

* [X] Valid privacy policy URL on store listing and inside app. ([Trợ Giúp Google][1])
* [X] Complete **Data safety** form in Play Console, accurately listing all collected/shared data and security practices. ([Trợ Giúp Google][3])
* [X] Ensure content (icon, screenshots, description) does not show graphic violence. ([Trợ Giúp Google][2])
* [X] Use Google Play Billing for purchases and declare IAP in the store listing.
* [X] Provide contact email and support URL.
* [X] Target required SDK version and follow Play Console technical requirements (update as Google requires).
* [X] Test the release build for privacy, permissions and ad behavior.

---

## 14. Example short privacy snippet (for store listing)

> *Pixel Shooter Game* by VtntGames respects your privacy. We collect minimal device and gameplay data for analytics, crash reporting, and to enable online features. We do not collect sensitive personal data. For details and choices (including ad personalization and data deletion), see our privacy policy: `https://vtntgames.example/privacy`.

*(Replace URL and the text as required — the privacy policy must match the Data safety answers.)*

---

## 15. Where to put things in your repo/build

* `assets/legal/privacy.html` — embedded in-app privacy text.
* `res/xml/consent` — (if handling ad consent) store consent config.
* `docs/THIRD_PARTY_SDKS.md` — list SDKs, versions and privacy/data flows (useful for Data safety form).

---

## References (most relevant)

* [Google Play — Prepare your app for review / privacy policy requirement.](https://support.google.com/googleplay/android-developer/answer/9859455)
* [Google Play — Data safety documentation & how to fill the form.](https://support.google.com/googleplay/android-developer/answer/10787469)
* [Google Play — Violence / Inappropriate content guidance.](https://support.google.com/googleplay/android-developer/answer/9878810)
* [Guidance on SDK data disclosure for Play services.](https://developers.google.com/android/guides/play-data-disclosure)

---
