
Task 7 — Identify and Remove Suspicious Browser Extensions
=========================================================

Objective
---------
Review, audit, and remove any suspicious or unnecessary browser extensions to reduce
security, privacy, and performance risks. Produce a clear audit log of actions taken.

Before You Begin (Quick Prep)
-----------------------------
1) Ensure your browser account is syncing (so legitimate extensions/bookmarks are not lost):
   • Chrome/Edge: Settings → “You and Google” / “Profiles” → Sync.
   • Firefox: Settings → Firefox Account → Sync.
2) Update your browser to the latest version.
3) Close sensitive apps and save work. You may restart the browser later.
4) Optional backup:
   • Chrome/Edge (Windows): Copy the profile folder:
     %LOCALAPPDATA%\Google\Chrome\User Data\Default\  (Chrome)
     %LOCALAPPDATA%\Microsoft\Edge\User Data\Default\  (Edge)
   • Firefox: Copy your profile folder. Find via: about:support → “Profile Folder” → Open Folder.

Step 1 — Open the Extensions / Add‑ons Manager
----------------------------------------------
• Google Chrome: Menu (⋮) → More tools → Extensions, or go to chrome://extensions/
• Microsoft Edge: Menu (…) → Extensions → Manage extensions, or go to edge://extensions/
• Mozilla Firefox: Menu (☰) → Add‑ons and themes → Extensions, or about:addons
• Safari (macOS): Safari → Settings → Extensions

Step 2 — Inventory Everything You Have
--------------------------------------
• In the extensions manager, list every extension: name, ID, version, install date, permissions, publisher.
• Recommended: Create a simple audit table (see CSV template provided as Task7_Extension_Audit.csv).

(Optional) Quick local inventory from disk
• Windows PowerShell — Chrome (change “Default” if you use another profile name):
    Get-ChildItem "$env:LOCALAPPDATA\Google\Chrome\User Data\Default\Extensions" |
      Select-Object Name, FullName
  Edge:
    Get-ChildItem "$env:LOCALAPPDATA\Microsoft\Edge\User Data\Default\Extensions" |
      Select-Object Name, FullName
• Firefox (Windows):
    Get-Content "$env:APPDATA\Mozilla\Firefox\profiles.ini"
  Then open the profile folder → file “extensions.json” lists installed add-ons.

Step 3 — Review Permissions, Publisher, and Reputation
------------------------------------------------------
For each extension:
• Permissions:
  - “Read and change all your data on all websites” (very broad — high risk if not absolutely needed)
  - “Read your browsing history” / “Manage downloads” / “Clipboard” / “Proxy” / “WebRequest (blocking)”
  - “Native Messaging” (can communicate with local apps) — powerful and risky if misused
  - “File system” access, “Tabs”, “Cookies”, “Scripting” — review necessity
• Source & publisher:
  - Is the developer verified and well known?
  - Is there a clear privacy policy? Support site? Contact details?
• Store reputation signals:
  - Ratings trend and recent reviews (watch for recent spikes in complaints)
  - Last updated date (long‑abandoned or very recently transferred ownership can be risky)
  - Number of users (very low + aggressive permissions = suspicious)

Step 4 — Identify Red Flags (Suspicious Indicators)
---------------------------------------------------
Mark any extension that shows one or more of the following:
• You don’t remember installing it / it came bundled with other software.
• Requests excessive or unrelated permissions.
• Poor or recently tanking reviews; reports of ad injection, redirects, pop‑ups, or data theft.
• Unknown publisher, copycat name or icon mimicking a popular tool.
• Sudden appearance around the same time issues began (pop‑ups, CPU spikes, new default search).
• Installed by policy (shows “Managed by your organization”) when you’re not in an org.
• High CPU/RAM usage shown in the browser task manager.
• Blocks removal or re‑installs itself after removal (could be policy, sync, or malware helper process).

Step 5 — Deep‑Dive Auditing (Power‑User / Forensic)
----------------------------------------------------
A) Locate the extension’s folder:
   • Chrome/Edge (Windows): %LOCALAPPDATA%\(Google\Chrome|Microsoft\Edge)\User Data\<Profile>\Extensions\<ExtensionID>\<Version>
   • Linux: ~/.config/(google-chrome|microsoft-edge)/Default/Extensions/<ExtensionID>/<Version>
   • macOS: ~/Library/Application Support/Google/Chrome/Default/Extensions/<ExtensionID>/<Version>
   • Firefox: Profile folder → “extensions” dir and “extensions.json” for metadata.

B) Inspect manifest.json
   • Check:
     - "permissions" and "host_permissions"
     - "content_scripts" (which sites they inject into; look for “<all_urls>” and sensitive targets)
     - "background" / "service_worker" scripts
     - "externally_connectable" (who can talk to it)
     - "update_url" (where updates come from)
   • Search source for suspicious patterns: eval(), atob(), obfuscated variable names, hard‑coded trackers,
     credential fields, crypto‑mining code, or unusual network endpoints.

C) Monitor behavior
   • Chrome Task Manager: Shift+Esc → check extension processes for CPU/Memory spikes.
   • DevTools (on a tab where content scripts run): F12 → Network → watch for unexpected outbound requests.
   • Chrome/Edge: chrome://extensions/ → enable “Developer mode” → click “Service worker” link to inspect logs.
   • Chrome net‑export: chrome://net-export → capture a trace while reproducing symptoms; analyze with netlog viewer.

D) Check enterprise/policy status
   • Chrome/Edge: visit chrome://policy and edge://policy. Remove unknown policies.
   • Windows Registry locations (advanced; back up first):
     HKCU\Software\Policies\Google\Chrome\ExtensionInstallForcelist
     HKLM\Software\Policies\Google\Chrome\ExtensionInstallForcelist
     (Edge uses …\Policies\Microsoft\Edge\…)
   • If entries exist that force‑install an extension, delete the policy (or contact your admin).

Step 6 — Disable / Remove Safely
--------------------------------
• Prefer “Remove” over “Disable” if you determined it is not needed or is suspicious.
• Per browser:
  - Chrome/Edge: chrome://extensions or edge://extensions → Remove.
  - Firefox: about:addons → Extensions → ••• → Remove.
  - Safari: Safari → Settings → Extensions → Uninstall.
• If “Managed by your organization” prevents removal:
  - Remove the offending policy (see Step 5D), then relaunch the browser.
• If the extension keeps coming back:
  - Turn off Sync for Extensions temporarily, remove it, then re‑enable Sync.
  - Check other devices signed into the same account; remove from there too.

Step 7 — Restart & Verify Improvements
--------------------------------------
• Fully close and relaunch the browser.
• Verify:
  - Default search engine and homepage are correct.
  - No forced redirects, pop‑ups, or injected ads on common sites.
  - Performance: open browser task manager (Shift+Esc in Chromium) and confirm CPU/memory normalized.

Step 8 — Research: How Malicious Extensions Harm Users
------------------------------------------------------
• Data theft: read cookies, harvest form inputs, capture tokens, scrape pages after you sign in.
• Phishing & redirection: inject fake login prompts, modify links, or alter search results.
• Ad fraud & tracking: insert ads, track activity across sites, fingerprint the browser.
• Account compromise: exfiltrate session tokens → hijack sessions even without passwords.
• Cryptojacking: mine cryptocurrency in the background using your CPU/GPU.
• Proxy abuse: route traffic via your system, potentially implicating you.
• Update‑channel hijack: a legit extension sold to a bad actor later pushes malicious updates.

Step 9 — If You Suspect You Were Compromised
---------------------------------------------
1) Remove the extension and clear site data: Settings → Privacy → Clear browsing data (cookies/cache).
2) Change passwords for critical accounts; prefer a password manager and enable MFA.
3) Revoke active sessions and tokens:
   • Sign out of all sessions for Google, Microsoft, GitHub, banking, etc.
   • Review app authorizations / connected apps; revoke anything you don’t recognize.
4) Run a reputable anti‑malware scan on the OS.
5) Review browser Sync data and disable/re‑enable if necessary to “flush” bad items.
6) Monitor accounts for unusual activity and set up alerts where available.

Step 10 — Documentation (What to Record)
----------------------------------------
Keep an audit log for each extension reviewed:
• Name, ID, Version, Publisher
• Install date / source (store link if available)
• Permissions (exact list)
• Notes from manifest review (content_scripts, host_permissions, update_url)
• Behaviors observed (network calls, CPU usage, redirects)
• Verdict (Keep / Remove) and rationale
• Action taken (Removed/Disabled), Date/Time, Performed by
• Post‑action result (performance improved, issues resolved, none)

Example (filled):
• Name: “Free Coupon Finder” — ID: abcdefghijklmnop — Ver: 3.1.2 — Publisher: Unknown
  Permissions: <all_urls>, webRequestBlocking, cookies, downloads
  Notes: Obfuscated code in background worker; hits unknown domain api-cpn[.]xyz
  Verdict: REMOVE — Reason: excessive perms + suspicious traffic
  Action: Removed 2025‑08‑14 19:xx IST; Sync disabled during removal
  Result: Pop‑ups ceased; CPU idle returns to normal

Post‑Hardening Tips (Hygiene)
-----------------------------
• Install only what you truly need; prefer open‑source or well‑reviewed publishers.
• Review extensions monthly; least‑privilege principle (look for site‑specific permissions).
• Lock down installation: disable “Allow extensions from other stores” (Edge), avoid sideloading.
• Keep the browser auto‑updating; update extensions promptly.
• Consider isolating risky browsing in a separate profile or a different browser.
• Use built‑in protections (Enhanced Safe Browsing in Chrome; Firefox Enhanced Tracking Protection).

Appendix — Handy Locations & Shortcuts
--------------------------------------
• Chrome: chrome://extensions  |  chrome://policy  |  chrome://version  |  Shift+Esc (Task Manager)
• Edge:   edge://extensions    |  edge://policy    |  edge://version
• Firefox: about:addons | about:support | about:policies
• Windows registry policies (advanced, back up first):
    HKCU\Software\Policies\(Google\Chrome|Microsoft\Edge)
    HKLM\Software\Policies\(Google\Chrome|Microsoft\Edge)

Done — Keep your audit log (CSV) with your project repo for future reference.
-------------------------------------------------------
