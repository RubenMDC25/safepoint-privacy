---

# SafePoint Privacy Policy

---

**Effective date:** April 2025
**Last updated:** April 2025

---

## The Short Version

SafePoint is built on one principle: your email content never leaves your device. All AI processing happens locally on your hardware using WebGPU. We collect no personal data, operate no servers, and have no access to anything you type.

---

## 1. Who We Are

SafePoint is a Chrome browser extension that detects Personally Identifiable Information (PII) in Gmail compose windows before an email is sent. The extension is operated by [Your Name / Company Name]. If you have questions about this policy, contact us at [your email address].

---

## 2. What SafePoint Does

When you type in a Gmail compose window, SafePoint reads that text locally on your device and runs it through two detection systems:

1. A quantized AI language model (distilbert NER) running on your device's GPU via WebGPU
2. Regular expression pattern matching running in your browser

These systems flag content that appears to be sensitive — names, organizations, locations, Social Security Numbers, credit card numbers, IBANs, phone numbers, email addresses, and IP addresses — and blur it in the compose window so you can review it before sending.

None of this text is ever sent anywhere. Everything happens inside your browser.

---

## 3. What Data We Store Locally

SafePoint stores the following data in `chrome.storage.local` — your browser's local storage, which exists only on your device and is never transmitted to us or anyone else.

**User preferences**
- Your selected scan mode (Aggressive, Balanced, or Conservative)
- Whether SafePoint scanning is enabled or disabled

**Usage counters**
- The total number of scans performed
- The total number of entities flagged

These are plain numbers. No email content is associated with them.

**Recent detections list**
- The type and text of the last 20 entities that were flagged — for example, "John Smith (PER)" or "415-555-0100 (PHONE)"
- This list is displayed in the extension popup so you can see what was recently detected
- It is capped at 20 entries
- It never leaves your device

To clear this data at any time, remove the extension from Chrome. All locally stored data is deleted.

---

## 4. What Data We Do Not Collect

SafePoint does not collect, transmit, store remotely, or have any access to:

- The full text of any email draft, compose window, or message body
- Email recipient addresses, subject lines, or any message metadata
- Emails you have received or previously sent
- Your Google account information, credentials, or profile
- Browsing history or any activity outside of Gmail compose windows
- Keystrokes, mouse clicks, scroll position, or any other input
- Your device's IP address, hardware identifiers, or location
- Anything at all once you close the compose window

---

## 5. Network Requests

SafePoint makes exactly one type of outbound network request: a one-time download of AI model weight files (~50 MB total) from Hugging Face (huggingface.co) on first use. These are binary model files — the same type of file as downloading a software update. They contain no user data.

After this initial download, the model is cached permanently in your browser's IndexedDB. No further network requests are made during normal use.

The Transformers.js library, ONNX Runtime, and all other JavaScript are bundled inside the extension package itself. Nothing is loaded from a CDN or external server at runtime.

**To be completely explicit:** your email text is never included in any network request, ever.

---

## 6. Permissions and Why We Need Them

**`storage`**
To save your preferences (scan mode, enabled/disabled) and the recent detections list locally on your device.

**`offscreen`**
To run the AI model in an isolated browser context that has access to WebGPU. Chrome's background service workers cannot access the GPU — the offscreen document provides that environment without any visible UI.

**`tabs`**
Used only to broadcast your enabled/disabled toggle to all open Gmail tabs simultaneously. When you turn scanning off in the popup, this ensures blur highlights are cleared in every open Gmail window right away. We query tab URLs to identify Gmail tabs only. We do not read tab content, titles, or any other tab data.

**`activeTab`**
Allows the content script to read the text of the Gmail compose window you are actively typing in.

**Host permission: mail.google.com**
Allows SafePoint to inject its content script into Gmail pages. SafePoint does not inject into or access any other website.

---

## 7. Third Parties

SafePoint does not share data with, sell data to, or integrate with any third-party analytics, advertising, tracking, or data services. The extension has no backend infrastructure of any kind.

The only third-party component involved is the Hugging Face model repository (huggingface.co), which hosts the AI model weight files downloaded on first run. This download request contains no user data.

---

## 8. GDPR, HIPAA, and CCPA

Because SafePoint does not transmit, collect, or store any personal data on external servers, it does not act as a data processor or controller under GDPR. No data subject rights requests are applicable — there is no data held about you anywhere outside your own device.

SafePoint's local-only architecture is designed to support compliance workflows in legal, medical, and financial environments. However, SafePoint is a tool to assist human review — it does not constitute a complete compliance program and should be used as part of broader data handling policies at your organization.

---

## 9. Children's Privacy

SafePoint does not knowingly collect personal information from anyone, including children under the age of 13.

---

## 10. Changes to This Policy

If this privacy policy changes, the "Last updated" date at the top of this page will be updated and the extension version will be incremented. We will not introduce data collection practices without updating this policy first. Continued use of SafePoint after a policy update constitutes acceptance of the revised policy.

---

## 11. Contact

Questions about this privacy policy or SafePoint's data practices:

- **Email:** [your contact email]
- **GitHub:** [your repository URL]
- **Chrome Web Store listing:** [your listing URL]

---

*SafePoint processes your data locally so we never have to see it. That's the point.*
