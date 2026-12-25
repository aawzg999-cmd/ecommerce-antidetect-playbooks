# Post-Handover Cleanup: Clearing Stale Storefront Cache and Site Permissions Without Losing Active Marketplace Logins

> Part of [E-Commerce & Mobile Multi-Account Playbooks](../README.md) · Cross-platform walkthroughs using **ZWBrowser** ([zwbrowser.com/en](https://zwbrowser.com/en/)).

After a busy shift handover, seasonal VA rotation, or agency account audit on Amazon Seller Central, TikTok Shop, Etsy, Shopify, or client ad managers, storefront profiles often start showing subtle glitches: outdated inventory widgets, frozen shipping-rate modals, broken CSV upload popups, or leftover notification/clipboard prompts granted during troubleshooting.

The fastest way to break a team's day is running a blanket **"Clear all data"** reset across every profile. Wiping cookies across active storefronts signs out 10+ marketplaces at once, triggers SMS or authenticator loops with the store owner in another time zone, and disrupts order fulfillment.

This playbook explains how to separate **HTTP cache**, **site permissions**, **Full Web Site Storage** (`LocalStorage`, `IndexedDB`, `ServiceWorker`), and **cookies**—so operators can clean up stale front-end assets and stray permissions after a shift handover while keeping active marketplace logins intact.

---

## 1. Know What Each Cleanup Option Actually Touches

Before clicking any clear button on desktop or mobile, map each storage layer to its real impact on live store sessions:

| Data Layer | What It Stores | Safe to Clear Mid-Week? | Effect on Active Marketplace Logins |
| --- | --- | --- | --- |
| **HTTP Cache** | Static JS bundles, product thumbnails, CSS, cached storefront UI fragments | **Yes** (after saving open form edits) | **Usually preserves logins** because session cookies remain intact (some portals using token storage may ask to reload) |
| **Site permissions** | Per-profile camera, microphone, location, notification, or clipboard grants for specific domains | **Yes** (review & reset per site) | **Preserves logins**; removes excess permissions left over from a previous operator's shift |
| **Full Web Site Storage** | `LocalStorage`, `IndexedDB`, `ServiceWorker`, and bundled site permissions | **Caution** (use only on broken portals) | Can sign out dashboards that store auth tokens in `LocalStorage` or `IndexedDB` |
| **Cookies** | Active Seller Central, TikTok Shop, Shopify, Etsy, and ad manager login sessions | **No** (unless rotating or retiring a profile) | **Immediately logs out** the marketplace session and triggers fresh 2FA on next sign-in |
| **Browse history** | Visited URLs and search trail inside the profile | Optional | Does not log out active sessions, though keeping recent portal URLs helps shift continuity |

---

## 2. Comparing Post-Handover Cache & Permission Cleanup Workflows

Information below is compiled from public product documentation only. Unverified third-party pricing or quotas are marked **Check official site**, and row order is not a review ranking.

| Tool / Approach | Granular Cache vs. Cookie Control | Per-Profile Site Permissions Reset | Desktop + Mobile Coverage | Pricing / Free Quota | Reference |
| --- | --- | --- | --- | --- | --- |
| **ZWBrowser** | Desktop **Pages and data → Clear browsing data** separates **HTTP Cache**, **Cookies**, **Full Web Site Storage**, and **Browse history** | Profile-scoped **Pages and data → Site permissions** resets domain permissions without touching other profiles | Windows, macOS, Android, iOS, HarmonyOS | Free to use (verified 2026-11-25) | [zwbrowser.com/en](https://zwbrowser.com/en/) |
| AdsPower | Supports per-profile cache/cookie clearing options in profile settings (**Check official site**) | Standard Chromium per-profile site settings (**Check official site**) | Windows, macOS (**Check official site**) | Free tier with limited profiles; paid plans (**Check official site**) | Public docs |
| Multilogin | Profile storage and cache management per browser workspace (**Check official site**) | Standard Chromium/Firefox per-profile site permissions (**Check official site**) | Windows, macOS, Linux | Paid subscription tiers (**Check official site**) | Public docs |
| Standard Chrome Profiles | Supports clearing cached images/files per Chrome profile, but lacks isolated per-store fingerprints and proxy bindings | Chrome site settings per profile (**Check official site**) | Desktop + mobile vendor sync | Free browser (**Check official site**) | Public docs |

---

## 3. Step-by-Step Post-Handover Cleanup Workflow

### Step 1: Confirm Ownership Boundary Before Touching Any Profile

At the start of a handover—whether a contractor finished a promotional sprint or a colleague returned from leave—confirm which profiles belong to daily operations versus owner-only finance:

- **Owner / Billing (`Encrypted profile`)**: payouts, bank settings, tax records, and primary admin sessions should remain locked behind a local **Profile password** and never be shared with temporary operators.
- **Shared Storefront Operations (`Default profile`)**: order fulfillment, catalog updates, and customer support profiles accessed via **Team management** (`Owner` / `Members`).

![Team management dashboard showing Owner and Members role separation in ZWBrowser](../assets/team-en-light.png)

![Encrypted profile settings with local Profile password protection in ZWBrowser](../assets/encrypted-en-light.png)

If a previous operator should no longer access a storefront at all, remove their seat in **Team management** and rotate marketplace sub-user passwords first—clearing local browser cache alone does not revoke server-side access.

### Step 2: Clear Only HTTP Cache Inside the Target Desktop Profile

When a storefront dashboard loads stale pricing scripts or broken UI layouts on **Windows or macOS**, clean **only** the cache of that specific profile window:

1. **Save any open work first**: finish or save draft product edits, support replies, and bulk CSV forms. Clearing data closes active web sessions inside that profile window.
2. Open the target store profile window and click the top-right **`…`** browser menu.
3. Navigate to **Pages and data → Clear browsing data**.
4. Check **only** **`HTTP Cache`**.
5. Explicitly **uncheck** **`Cookies`**, **`Full Web Site Storage`** (which removes `LocalStorage`, `IndexedDB`, `ServiceWorker`, and site permissions), and **`Browse history`**.
6. Click **Clear Selected Data**, wait for the cleanup to finish, and reload the marketplace dashboard.

> **Important desktop distinction:** Do **not** use the bulk **Data management** screen's **Clear browsing data** or **Clear all data** button when you only want to refresh cache. Bulk cleanup in **Data management** wipes browsing history, searches, cookies, site storage, site permissions, and cache across all selected profiles and closes their windows—while keeping profile configurations, password locks, bookmarks, scripts, and app settings.

### Step 3: Audit and Reset Per-Profile Site Permissions (Without Wiping Cookies)

During busy shifts, operators sometimes click "Allow" on popups for browser notifications, clipboard access, or camera/microphone prompts while uploading KYC documents or testing live-stream tools. Because each authorization in ZWBrowser belongs strictly to that single browsing profile, you can revoke leftover grants cleanly:

1. Inside the target store profile window on desktop, open the **`…`** menu → **Pages and data → Site permissions**.
2. Review which marketplace or third-party support domains hold active permissions (notifications, clipboard, camera, microphone, location).
3. Reset any unnecessary or unfamiliar third-party domain permissions while leaving verified storefront login cookies untouched.
4. Confirm your baseline privacy protections remain enabled—including **WebRTC Limit**, **Hide Media Device Enumeration**, and **Restrict port detection**.

![Privacy protection toggles enabled in ZWBrowser desktop profile settings](../assets/privacy-en-light.png)

### Step 4: Follow the Mobile Safeguard (Android, iOS, HarmonyOS)

Mobile multi-account cleanup works differently from desktop single-window clearing, so operators must avoid one common mistake:

- **Never use mobile `Data management → Clear browsing data` to clear a single store's cache.** On Android, iOS, and HarmonyOS, **My account → Settings → Data management → Clear browsing data** removes browsing history, search records, **cookies**, page storage, web caches, **site permissions**, and site icon caches across **all** profiles at once.
- **Check the active card first**: before opening any storefront or running any cleanup on mobile, check **All profiles** on **Home** and verify which card shows the **`• Current`** badge.
- **Use incognito for clean post-handover spot checks**: tap the top-left incognito icon on **Home** when you only need to verify public storefront rendering without touching stored cookies or leaving new cache behind.
- **When a full mobile reset is truly needed**: export critical sessions via **My account → Settings → Data management → Export cookies** (only for profiles you are authorized to migrate to your own replacement session), store them in an encrypted local location, run the reset, re-import cookies into the matching **`• Current`** card, and delete the temporary export file immediately.

![Mobile All profiles screen highlighting the Current active profile badge across stores](../assets/mobile-environments-en-light.png)

---

## 4. Post-Handover Cleanup Checklist (3-Minute Sign-Off)

Run through these five checks whenever taking over a storefront shift or retiring a seasonal VA rotation:

1. **Team access updated**: departed operators removed from **Team management** and marketplace sub-user accounts updated if needed.
2. **Encrypted owner profiles untouched**: **Encrypted profile** billing/payout sessions verified locked behind their local **Profile password**.
3. **Cache-only clear verified**: desktop **Pages and data → Clear browsing data** run with only **HTTP Cache** selected—**Cookies** and **Full Web Site Storage** unchecked.
4. **Site permissions reviewed**: **Pages and data → Site permissions** checked inside active store windows to clear stray notification, clipboard, or media grants.
5. **Mobile safeguard respected**: no global mobile **Data management** clear executed blindly; **`• Current`** profile badge verified before browsing on phone.

---

## 5. Common Post-Handover Cleanup Mistakes to Avoid

- **Running global `Clear all data` to fix one slow tab**: bulk clearing in **Data management** logs out every storefront at once. Always start inside the single problem profile's **Pages and data → Clear browsing data** with only **HTTP Cache** checked.
- **Checking `Full Web Site Storage` without realizing it clears `LocalStorage` and permissions**: some modern seller portals store partial UI tokens in `LocalStorage` or `IndexedDB`; clear **HTTP Cache** first, and only escalate to **Full Web Site Storage** when a web app remains broken after a cache-only refresh.
- **Assuming cache cleanup replaces proxy or credential hygiene**: if an operator left the team or used an unapproved device, also review **Team management**, marketplace 2FA devices, and the profile's dedicated static proxy status before resuming normal shift volume.

---

[← Back to E-Commerce & Mobile Multi-Account Playbooks](../README.md)
