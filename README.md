# Advance Google Tracking (npm)

**Advance Google Tracking** is an open-source library built to simplify integration between **Google Tag Manager (GTM)** and **Google Analytics 4 (GA4)** for **Next.js** and **React** developers.  
It automatically tracks key engagement events like **Page Views**, **Scroll Depth**, and **Custom User Events** — without needing to manually write tracking code across every page.

---

## 🚀 What It Does

This package:
- Injects Google Tag Manager automatically in your Next.js or React app.
- Pushes page view data to the GTM `dataLayer` on every route change.
- Tracks scroll milestones (50% and 90%) for user engagement analytics.
- Allows developers to fire custom events easily (e.g., AddToCart, Purchase, FormSubmit).
- Works seamlessly with your existing GTM and GA4 setup.

---

## 🧠 Why Developers Use It

Setting up event tracking manually in modern apps is repetitive and error-prone.  
This library gives you a single, unified interface to manage all front-end event triggers while keeping your analytics configuration clean and consistent inside GTM.

It’s especially useful for:
- Marketing and analytics teams who rely on Google Tag Manager events.
- Developers who use Next.js App Router and need accurate page change tracking.
- Projects requiring automatic scroll depth or engagement signals for GA4.

---

## ⚙️ Installation

Install the package from npm:

```bash
npm install gtm-advance-tracking
# or
yarn add gtm-advance-tracking
```

---

## 📘 Basic Setup Example (Next.js)

```tsx
"use client";
import { useEffect } from "react";
import { initGTM, usePageTracking, trackScrollDepth } from "gtm-advance-tracking";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  useEffect(() => {
    initGTM(process.env.NEXT_PUBLIC_GTM_ID!);
    trackScrollDepth();
  }, []);

  usePageTracking(); // automatically logs page views
  return <>{children}</>;
}
```

You can then log manual events like:

```tsx
import { trackEvent } from "gtm-advance-tracking";
trackEvent("AddToCart", { value: 1200, currency: "PKR" });
```

---

## 📈 Event Examples

| Event Name | Description | Trigger |
|-------------|-------------|----------|
| `page_view` | Sent automatically when a new route loads | Auto |
| `scroll_50_percent` | Fired when the user scrolls halfway down the page | Auto |
| `scroll_90_percent` | Fired near the bottom of the page | Auto |
| `AddToCart` | Example manual event | Manual |

---

## 🌐 Project Links

- **Public Repository:** [Advance-Google-Tracking-npm](https://github.com/sarmadgardezi/Advance-Google-Tracking-npm)
- **Documentation Page:** [sarmadgardezi.com/gtm-advance-tracking](https://sarmadgardezi.com/gtm-advance-tracking)
- **NPM Package:** [npmjs.com/package/gtm-advance-tracking](https://www.npmjs.com/package/gtm-advance-tracking)

---

## 🪪 License

MIT © [Sarmad Gardezi](https://sarmadgardezi.com)
