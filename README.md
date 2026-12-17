# Website Performance and Accessibility Audit — Report Starter Kit

This folder helps you complete the Task 5 audit of your own Task 1 portfolio website.

**Important:** This is a report template and practical checklist, not a completed audit. Lighthouse scores, findings, screenshots, and fixes must come from testing your own published portfolio. Do not invent scores or claim a fix unless you have tested it.

## Files

- `audit-report-template.md` — copy this and fill it with your real results.
- `audit-checklist.md` — step-by-step instructions and a before/after checklist.

## 1. Run Lighthouse in mobile mode

1. Open your Task 1 portfolio website in Google Chrome.
2. Press `F12` or right-click and choose **Inspect**.
3. Open the **Lighthouse** tab. If it is not visible, use the `>>` tab menu.
4. Choose **Mobile** as the device.
5. Select Performance, Accessibility, Best Practices, and SEO.
6. Click **Analyze page load** (or **Generate report**).
7. Record all four scores in the report template.
8. Save screenshots of the report and keep them for your submission.

Use the same page, device mode, and Lighthouse categories for the after test.

## 2. Check accessibility with WAVE

1. Open https://wave.webaim.org/
2. Enter your published portfolio URL.
3. Review errors, contrast errors, alerts, and structural information.
4. Record the issues that actually appear on your page.
5. Fix what you can and record anything you could not fix.

## 3. Common improvements to investigate

Only apply a fix if it is relevant to an issue found on your own site:

- Resize large images to the dimensions they are displayed at.
- Compress images and use WebP where suitable.
- Add explicit `width` and `height` to images.
- Add `loading="lazy"` to below-the-fold images (not the main hero/LCP image).
- Improve text/background contrast.
- Add a meaningful page `<title>`.
- Add a concise meta description.
- Give links and form controls meaningful accessible names.
- Ensure keyboard focus is visible and the tab order is logical.

## 4. Compare results honestly

Run Lighthouse again using the same mobile setting and record the new scores. A score may change between runs; record what Chrome reports rather than adjusting the numbers. Explain any issue that remains.

## 5. Submit

You can submit either:
- A Google Docs report set to **Anyone with the link can view**, with before/after screenshots and your GitHub portfolio link; or
- A public GitHub repository containing the completed audit report and screenshots.

This ZIP cannot create your Google Doc or run Lighthouse on your portfolio automatically. You must complete those steps and add your real evidence.
