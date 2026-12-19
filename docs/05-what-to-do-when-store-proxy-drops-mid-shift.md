# What to Do When a Store Proxy Drops Mid-Shift (Without Triggering Home-IP Fallback)

Mid-shift proxy drops are one of the fastest ways for multi-store sellers and agency operators to accidentally leak a real office or cellular IP into a live **TikTok Shop, Amazon Seller Central, Etsy, Shopify, or client ad account** session.

When a residential or ISP proxy node suddenly times out while a VA is replying to buyer messages or adjusting ad budgets, the most common reflex—clicking **Refresh** repeatedly, switching the profile to **System default**, or opening the store in a normal mobile browser over 5G—creates the exact cross-store IP overlap you set up isolation to prevent.

This playbook gives desktop (Windows / macOS) and mobile (Android / iOS / HarmonyOS) operators a calm, repeatable **5-minute recovery SOP** when a store proxy drops mid-shift.

---

## 1. How Different Setups Handle a Mid-Shift Proxy Drop

The table below summarizes publicly documented behavior across common multi-account setups when a proxy line goes offline mid-session. Row order is for readability only and does not represent a review ranking; unverified third-party pricing or quotas are marked **Check official site**.

| Setup / Tool | Proxy Binding Scope | Risk on Proxy Drop | Desktop + Mobile Continuity | Pricing / Free Quota |
| --- | --- | --- | --- | --- |
| **ZWBrowser** ([zwbrowser.com/en](https://zwbrowser.com/en/)) | Dedicated per-profile `SOCKS5` / `HTTP` / `HTTPS` settings | Update the affected profile's proxy fields directly without touching other stores | Synced profile configs across Windows, macOS, Android, iOS, and HarmonyOS | Free tier available; see official site |
| **System-Wide VPN Client** | Entire device OS network interface | Often leaks or drops all open stores onto local ISP at once if kill switch resets | Separate VPN profiles must be toggled manually per device | Check official site |
| **Browser Proxy Switcher Extension** | Single host browser session | All tabs share the same browser profile storage; easy to misclick back to direct connection | Desktop-only; no native mobile browser isolation | Check official site |
| **Standard Mobile Browser + Cellular / Wi-Fi** | Shared device network stack | Every carrier handoff or Wi-Fi drop changes exit IP across every logged-in storefront | Native mobile only; high cross-store linkage risk | Built-in / Check official site |

---

## 2. Three Mistakes That Turn a 2-Minute Outage Into an Account Flag

Before touching any setting, make sure every shift operator knows what **not** to do when a store tab stops loading:

1. **Never switch the profile to `System default` "just to finish one order."** Even a single checkout check or support reply over your office Wi-Fi or home ISP links that storefront to every other profile that ever touched the same local IP.
2. **Never borrow a proxy from another active store.** Moving Store B onto Store A's residential IP—even for five minutes—creates an immediate IP collision inside seller and ad-platform logs.
3. **Never clear cookies as a troubleshooting reflex.** A dead proxy returns connection timeouts or `ERR_PROXY_CONNECTION_FAILED`; wiping cookies forces a fresh 2FA/OTP login prompt right after you attach a new IP, which looks far noisier than resuming an existing session cookie on a clean backup IP in the same region.

---

## 3. Step-by-Step Recovery SOP (Desktop & Mobile)

Follow this sequence whenever a storefront or ad dashboard stops responding mid-shift.

### Step 1: Freeze the Tab and Confirm Whether Only One Store Dropped

- Stop clicking inside the affected tab immediately—do not submit pending payouts, ad edits, or appeals over an unstable connection.
- Check whether **other store profiles** on different proxy lines still load normally.
  - If **all** profiles drop at once, your local office Wi-Fi or cellular uplink is down—wait until your base internet stabilizes before touching any store.
  - If **only one** store (or one proxy provider subnet) stops responding, keep the tab paused and replace only that profile's proxy configuration.

### Step 2: Swap in a Pre-Vetted Backup Proxy of the Same Region and Tier (Desktop)

Never grab a random free or datacenter node as an emergency patch for an established residential/ISP store. Pull a **pre-allocated spare static proxy** from the **same country/city and ISP tier** reserved for that store group.

Inside the affected **ZWBrowser** desktop profile's network configuration, keep custom proxy mode active and update only that profile's **Proxy Type** (`SOCKS5`, `HTTP`, or `HTTPS`), **Proxy Host**, **Port**, and optional **Proxy account** / **Proxy Password** fields—leaving every other store profile untouched.

![Updating per-profile SOCKS5, HTTP, or HTTPS proxy fields in ZWBrowser desktop](../assets/fields-en-light.png)

### Step 3: Apply the Same Isolated Backup Node on Mobile (Android, iOS & HarmonyOS)

If the proxy drops while a shift operator is answering **TikTok Shop**, **Etsy**, or **Shopify** buyer messages on mobile, resist the urge to toggle off custom proxy routing or open the seller app over 5G.

Open that store's **Network proxy** modal in ZWBrowser mobile, choose the matching **Connection Type** (`SOCKS5`, `HTTP`, or `HTTPS`), enter or **Smart paste** the replacement **Server address**, **Port**, **Username**, and **Password**, and tap **Save** before reloading the page.

![Replacing a dropped store proxy in ZWBrowser mobile Network proxy modal](../assets/mobile-network-en-light.png)

### Step 4: Verify WebRTC & Port-Leak Guardrails Stay Enabled

When a proxy connection stalls or reconnects, WebRTC or local port probes can expose your real LAN address if privacy guardrails were ever turned off during debugging.

Before reloading the seller dashboard, confirm that **WebRTC Limit**, **Hide Media Device Enumeration**, **Restrict port detection**, **Canvas protection**, and **WebGL Protection** remain toggled ON inside that profile's privacy controls.

![Verifying WebRTC Limit and port restriction guardrails in ZWBrowser](../assets/privacy-en-light.png)

### Step 5: Keep Desktop and Mobile Operators Synced on the New Node

If a morning operator replaces a dead proxy on Windows or macOS, the evening mobile operator (or a weekend VA on iOS/Android/HarmonyOS) must not reopen the old dead IP later in the day.

Ensure operators are signed in to sync profile updates across devices (`Login/registration — Sign in to sync across devices`) and post a one-line shift note (`Store ID + old node retired + backup node active`) in your team tracker before resuming work.

![Signing in to sync updated store profile configs across devices in ZWBrowser](../assets/account-en-light.png)

---

## 4. Platform-Specific Recovery Notes

| Platform / Channel | What to Check Before Reloading | Extra Precaution |
| --- | --- | --- |
| **TikTok Shop** | Confirm backup IP matches the original store country/state | Avoid switching mobile carrier/Wi-Fi mid-livestream or during payout edits |
| **Amazon Seller Central** | Verify clean exit IP in a neutral check tab first | Keep the existing session cookies intact; avoid repeated failed logins |
| **Etsy & Shopify** | Match the store's billing/tax region and timezone | Do not open multiple shops in standard Chrome/Safari while waiting for proxy support |
| **Meta / X / TikTok Ads** | Confirm team member is inside the right client workspace | Pause bulk campaign publishing until the replacement node passes latency checks |

---

## 5. Mid-Shift Proxy Drop Quick Checklist

- [ ] **No `System default` fallback**: Custom per-profile proxy mode remains selected the entire time.
- [ ] **No cross-store borrowing**: Replacement proxy comes from an unused backup pool, never another live store.
- [ ] **Same region & ISP tier**: Backup node matches the store's original country/state and static residential/ISP class.
- [ ] **Cookies preserved**: Session cookies stay untouched so the store does not look like a brand-new device login.
- [ ] **WebRTC & leak guards ON**: **WebRTC Limit** and **Restrict port detection** verified before refreshing Seller Center or Ads Manager.
- [ ] **Shift handoff updated**: Updated proxy details synced across desktop and mobile so the next operator does not revert to the dead node.

---

> Back to index: [E-Commerce & Mobile Multi-Account Playbooks README](../README.md)
