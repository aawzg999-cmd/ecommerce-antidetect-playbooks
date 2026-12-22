# Preparing Backup Store Profiles & Cookie Exports Before a Laptop Upgrade or Mobile Device Swap

> Part of [E-Commerce & Mobile Multi-Account Playbooks](../README.md) · Cross-platform walkthroughs using **ZWBrowser** ([zwbrowser.com/en](https://zwbrowser.com/en/)).

Upgrading an operator's laptop (Windows or macOS) or swapping a work phone (Android, iOS, or HarmonyOS) mid-quarter is one of the fastest ways to trigger marketplace 2FA loops, "unrecognized device" holds, or accidental cross-store cookie mix-ups. Most teams assume cloud account sync moves everything automatically—or copy raw browser folders across machines and accidentally bring stale cache or mixed sessions along with them.

This playbook covers how to separate **profile configurations** (device identity, proxy settings, bookmarks) from **local website cookies** and **encrypted profile passwords** when migrating store operations to a new desktop or mobile device.

---

## 1. Where Device Swaps Usually Break Down

| Common Device-Swap Mistake | Storefront & Security Risk | Reliable Migration Rule |
| --- | --- | --- |
| Assuming **Cloud sync** carries active seller cookies to the new laptop or phone | Operators wipe the old device too early, then hit SMS/authenticator re-verification on 10+ storefronts at once | Sync profile configs via **Cloud sync**, and explicitly export/import cookies only for sessions that must stay signed in |
| Copying an entire raw browser profile directory from Windows to macOS (or vice versa) | Path mismatches, broken lock files, or mixed caches can corrupt local storage across storefronts | Use structured **Export profile** / **Cloud sync** + clean per-profile **Import cookies** instead of raw folder copies |
| Opening a store portal on the new machine before verifying proxy bindings | A single `System default` request reveals the new office/home IP during login | Confirm the dedicated static `SOCKS5` / `HTTP` / `HTTPS` proxy on the new device **before** importing cookies or opening any seller URL |
| Importing an exported cookie file into the wrong profile card on mobile | Store 1's session token lands inside Store 2's fingerprint and proxy environment | Always verify the **`• Current`** profile badge on **All profiles** before running **Import cookies** |
| Losing the password of an **Encrypted profile** before trading in the old computer | Owner payout/tax profiles remain locked even after configuration sync | Record **Profile password** credentials in your offline vault before decommissioning the old hardware |

---

## 2. Comparing Profile & Session Migration Approaches

Information below is compiled from public product documentation only. Unverified third-party pricing or quotas are marked **Check official site**, and row order is not a review ranking.

| Tool / Approach | Profile & Fingerprint Sync | Cookie vs. Config Boundary | Desktop + Mobile Migration | Pricing / Free Quota | Reference |
| --- | --- | --- | --- | --- | --- |
| **ZWBrowser** | **Cloud sync** (`Sync now`) + **Export profile** / **Import profile** in **Data management** | Cloud sync transfers profile configs & bookmarks while cookies stay local; **Export cookies** / **Import cookies** migrates selected sessions explicitly | Windows, macOS, Android, iOS, HarmonyOS | Free to use (verified 2026-11-25) | [zwbrowser.com/en](https://zwbrowser.com/en/) |
| AdsPower | Cloud profile sync & team workspace sync (**Check official site**) | Supports profile export/import & cookie transfer (**Check official site**) | Windows, macOS (**Check official site**) | Free tier with limited profiles; paid plans (**Check official site**) | Public docs |
| Multilogin | Cloud-stored browser profiles (**Check official site**) | Cloud profile storage syncs session state per workspace (**Check official site**) | Windows, macOS, Linux | Paid subscription tiers (**Check official site**) | Public docs |
| Standard Chrome / Safari Sync | Syncs bookmarks, history, and passwords to one vendor account | No per-store fingerprint isolation or per-profile proxy binding | Desktop + mobile vendor sync only | Free with OS/browser account (**Check official site**) | Public docs |

---

## 3. Step-by-Step Device-Swap Migration Workflow

### Step 1: Run Cloud Sync & Back Up Profile Configs on the Old Device

Before shutting down the old laptop or resetting the old phone, sign in to your ZWBrowser account via **Login/registration** (`Sign in to sync across devices`) on desktop—or **My account** on mobile—so your latest profile configurations and bookmarks are uploaded.

![Login and registration entry in ZWBrowser to sign in and sync across devices](../assets/account-en-light.png)

On desktop, open **Data management** from the sidebar account area and click **Sync now** under **Cloud sync**. On mobile (Android, iOS, or HarmonyOS), go to **My account → Settings → Data management**, check the last sync timestamp, and tap **Sync now**.

If you also want an offline configuration archive before wiping hardware, run **Export profile** inside **Data management**:
- **Profile config & lock structure are preserved**: exported profiles retain their fingerprint settings and **Encrypted profile** password lock, while raw website cookies are excluded by design so sensitive session tokens are not bundled into general config backups.
- **Record Encrypted profile passwords first**: if your owner billing or tax profiles use **Encrypted profile**, verify you have the local **Profile password** stored safely in your password manager before wiping the old computer.

![Encrypted profile settings with local Profile password protection in ZWBrowser](../assets/encrypted-en-light.png)

### Step 2: Export Cookies Only for Store Sessions That Must Stay Signed In

Because **Cloud sync** moves profile configs and bookmarks rather than active website login cookies, decide which storefronts need seamless session continuity on day one (for example, storefronts whose 2FA phone stays with the owner in another time zone).

- **On desktop (Windows / macOS)**: open the target store window, open the top-right menu, go to **Pages and data → Export cookies**, and save the file to an encrypted local drive or password-protected transfer folder.
- **On mobile (Android / iOS / HarmonyOS)**: switch to the target profile card first, then open **My account → Settings → Data management → Export cookies**.

**Security boundary for exported cookie files:**
- Treat a cookie export file like an active password + 2FA session: never send it through unencrypted chat apps, public cloud links, or email attachments.
- Never transfer an owner billing profile's cookies to a VA or contractor device—keep owner billing inside an **Encrypted profile** and sign in directly on the owner's own replacement hardware.
- Delete temporary cookie export files from both devices as soon as migration verification finishes.

### Step 3: Sign In on the New Device, Confirm Proxy & Identity, Then Import Cookies

On the new laptop or phone, install ZWBrowser from the official site ([zwbrowser.com/en](https://zwbrowser.com/en/)) and sign in to the same account via **Login/registration** (or **My account** on mobile). Wait for **Cloud sync** to pull down all profile cards and bookmarks.

Before opening any marketplace login page or importing cookies, verify two things on the new device:
1. **Browser Identity & Screen Parameters**: confirm each profile retained its original OS, User Agent, and screen settings (matching the configuration recorded during creation).
2. **Dedicated Proxy Binding**: confirm the profile is bound to its static `SOCKS5` / `HTTP` / `HTTPS` proxy and **not** falling back to `System default` on the new machine.

![Confirm creation summary showing Browser Identity and Screen & Rendering parameters in ZWBrowser](../assets/confirm-en-light.png)

![Mobile Network proxy configuration screen showing SOCKS5, HTTP, and HTTPS fields in ZWBrowser](../assets/mobile-network-en-light.png)

If you are migrating onto a new mobile phone, open **All profiles** on the home screen and check which card carries the **`• Current`** badge before importing any cookies—so Store 1's session is never loaded into Store 2's environment.

![Mobile All profiles screen highlighting the Current active profile badge across stores](../assets/mobile-environments-en-light.png)

Once the active profile and exit IP are confirmed:
- **On desktop**: open that profile's window → **Pages and data → Import cookies**, select the store's cookie file, and reload the seller portal.
- **On mobile**: confirm the matching card is **`• Current`**, open **My account → Settings → Data management → Import cookies**, then return to **Home** and reload the storefront tab.

---

## 4. Pre-Wipe Sign-Off Checklist (Keep Old Hardware for 24 Hours)

Do not factory-reset or trade in the old laptop or phone until every item below passes on the new device:

1. **Cloud sync completed**: all store profiles and bookmarks appear on the new device with matching profile names.
2. **Proxy exit IP verified**: each active store profile passes an IP/timezone check through its assigned static proxy—not the new office/home IP.
3. **Encrypted profiles unlocked**: every **Encrypted profile** opens cleanly on the new device with its **Profile password**.
4. **Key storefronts tested**: Amazon Seller Central, TikTok Shop, Etsy, Shopify, or client ad managers load without unexpected session loops.
5. **Temporary export files purged**: exported profile/cookie files are permanently deleted from Downloads, desktop folders, and USB drives.
6. **Old device signed out**: once the new device completes a full shift cleanly, sign out of ZWBrowser and revoke old OS sessions before wiping.

---

## 5. Common Migration Mistakes to Avoid

- **Wiping the old phone before checking authenticator & backup codes**: browser cookie migration does not replace marketplace 2FA apps; always migrate authenticator tokens or hardware keys in parallel.
- **Running Clear browsing data with Cookies checked after importing**: on desktop **Pages and data → Clear browsing data** (or mobile **Data management**), leave Cookies unchecked when clearing stale page cache so you do not wipe the session you just migrated.
- **Importing cookies from one region's storefront into another store's profile**: keep a 1:1 naming convention (`[Platform]-[Region]-[Store]`) on exported files and delete them right after import.

---

[← Back to E-Commerce & Mobile Multi-Account Playbooks](../README.md)
