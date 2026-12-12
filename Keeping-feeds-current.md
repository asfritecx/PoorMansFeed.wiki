Every feed you write is saved, so the app can write it again from the latest data. **Saved feeds**, in the list on the left, lists them, with **Refresh all**, which brings every saved feed up to date. **Change history**, under it, lists every address or network each write added or removed.

![The Saved feeds page after Refresh all, with five example feeds, one of each kind, one of them retired, and the next refresh named under Feeds](images/saved-feeds.png)

## Saved feeds

A feed is saved each time it is written from its page: an ASN feed by **Export** on **IPInfo Lookup** (while **Write the ticked feed types with each ASN export** is on), a cloud feed by **Write feed** on **Google Cloud Lookup**, **Azure Lookup** or **AWS Lookup**, and the AbuseIPDB feed by **Write feed** on **AbuseIPDB Blacklist**. There is one saved feed for each feed file name, so writing the same feed again replaces its saved feed.

- A saved ASN feed keeps its AS number and your answers about its large ranges. A saved cloud feed keeps the provider and what you chose (the region, service tag, or service and region), the ranges you ticked or unticked by hand, and your answers about large ranges. A hand tick is one that differs from the default, in which only confirmed ranges start ticked.
- The feed types and the IPv4, IPv6 and split switches aren't saved: every write, and every refresh, takes them from the **Feeds** tab of Settings.
- Each row shows the feed's name (for an ASN feed, with the AS's name from the IPinfo dataset beside its number), its kind, **Retired** when it is retired, when it was last written, and when it was last refreshed (**Not refreshed yet** until then), or the result of the last **Refresh all**.
- After **Check ranges** on a cloud page, the ticks you made by hand in the saved feed of the same name are applied to the list, and the line under it says so, for example "The saved feed's ticks were applied — 2 ranges ticked by hand". **Tick all** and **Untick all** put every range back the way you want it.
- If a saved feed couldn't be updated, or a write couldn't be recorded in the change history, the write's result line starts by saying so. The feed files are written either way.
- **Copy links**, on each row, puts the links to the feed's FortiGate files in your Azure Blob Storage container on the clipboard, for a FortiGate external connector (see [Copying the links for a firewall](Publishing-to-Azure-Blob-Storage#copying-the-links-for-a-firewall)).

### Retire feed and Remove

- **Retire feed**, after a confirmation, rewrites each of the feed's files in the export folder's `fortigate/` and `modsecurity/` folders, whatever is ticked, with no addresses, so a FortiGate or ModSecurity server matches none of them once it reads the file again. The files stay so until the feed is written again from its page; **Refresh all** leaves a retired feed alone. Its change history is kept. On **AbuseIPDB Blacklist**, **Retire feed** does the same for the AbuseIPDB feed. While an upload link is saved, the emptied files are uploaded to Blob Storage too.
- **Remove**, after a confirmation, forgets the saved feed. Its files stay as they are and its change history is kept, but **Refresh all** no longer updates them. Writing the feed again from its page saves it again. Its files in a Blob Storage container stay too, and a firewall keeps using the last list it fetched, so retire a feed before you remove it.
- **Retire feed** works in the export folder set now. Files a feed wrote to an earlier export folder aren't changed.

## Refresh all

**Refresh all**, at the top of **Saved feeds**, brings every saved feed up to date, in this order:

1. It updates the IPinfo dataset when a new one is out and an ASN or cloud feed is saved. IPinfo allows 10 dataset downloads a day, and Refresh all keeps the last 3 for **Update dataset…**: past that it doesn't download, and the feeds use the dataset already there.
2. It checks the Google Cloud, Azure and AWS files of the cloud feeds saved, as their pages do.
3. It downloads the AbuseIPDB blacklist when the AbuseIPDB feed is saved and an AbuseIPDB key is saved, but only while that leaves you at least one download of the day and the last download is at least 6 hours old. Otherwise the feed uses the list already there.
4. It writes each saved feed whose entries changed, in its own turn.
5. While a Blob Storage upload link is saved, it uploads every saved feed's files whose bytes changed since their last upload, or whose last upload is more than a day old, so an upload that failed is tried again (see [When feeds are uploaded](Publishing-to-Azure-Blob-Storage#when-feeds-are-uploaded)).

A refresh writes a cloud feed under the rules you wrote it with: confirmed ranges go in, a mixed range or one not in IPinfo goes in only if you ticked it by hand, and a large range keeps your answer. A new mixed, not-in-IPinfo or large range is left out, and the feed's result says how many new ranges it left out; tick them on the feed's page and write it to add them. A range gone from the source drops out. Refresh all writes no ASN report.

A feed whose entries didn't change isn't written again, and its files keep the header of their last change. A file removed or changed by hand is written again.

- While it runs, the line under the list shows each step, and **Refresh all** becomes **Stop refresh**, which stops it and keeps the feeds already refreshed. The other pages don't write or check their sources meanwhile, the [dataset status](Searching#keeping-the-dataset-up-to-date) drop-down says **Refresh all is running** with its buttons off, and a cloud page waits for it to finish. A cloud page whose file the refresh updated checks its ranges again, and keeps your changes to ranges whose status didn't change.
- When it ends, the line sums it up, for example `Refreshed 5 saved feeds: 2 changed, 2 unchanged, 1 skipped`, and adds what went wrong, such as a dataset that couldn't be updated. Each row shows its own result: **Changed** with the entries added and removed, **Unchanged**, **Skipped** or **Couldn't be refreshed**. Hold the pointer over the result to see why a feed was skipped or couldn't be refreshed. After an upload, the result adds **Uploaded**, **Already uploaded**, **Upload failed** or **Upload stopped**, and the pointer shows how the upload went.
- Closing the app while Refresh all runs asks first. Closing stops it: a dataset update or a download under way is cancelled, no feed file is left half written, and the feeds already refreshed are saved.

### Refreshing while the app is open

On the **Publishing** tab of Settings, tick **Refresh all while the app is open**, set **Hours between refreshes** (1 to 24, 6 by default) and choose **Save**. It is off by default.

- A refresh comes one interval after the app opens, after this setting is saved, or after the last refresh ends, pressed or not. It runs only while the app is open, and the count starts again each time you open it.
- The line under **Feeds** on **Saved feeds** names the next refresh in UTC, for example "next refresh 15:00 UTC", or says "refresh waiting for other work".
- A refresh waits for other work to finish and for a moment after the computer wakes. While a cloud page holds checked ranges you haven't written, it waits too, but no more than an hour past its time.
- The summary of a refresh that started on its own begins with "On schedule: ".
- On a Mac, after a new version, the keychain can ask once for access when a refresh reads your IPinfo token or AbuseIPDB key. Choose **Always Allow**; until you answer, the refresh waits.

## Change history

**Change history** lists every address or network each feed write added or removed: its **Entry**, **Change** (**Added** or **Removed**) and **Time**, over the **Feed**, the **Cause** and the **Reason**.

- **Cause** is what made the change: **Written from its page**, **Refresh all** or **Retired**.
- **Reason** says why an entry was removed, where the write can tell: **Exception**, **No longer in the source**, **No longer in the list** (the AbuseIPDB feed), **Left out at the write** (unticked, a large range not chosen, or past the AbuseIPDB feed's limit) or **Its family is switched off**.
- Type an address (`203.0.113.7`) or a network (`203.0.113.0/24`) and choose **Search** (or press Enter) to find every change whose entry holds it or lies inside it. Narrow the list to one feed (**All feeds** shows every one) and a period: **Any time**, **Last 24 hours**, **Last 7 days** or **Last 30 days**.
- The list shows at most 300 changes, and its summary says how many there are.
- The history keeps changes for 365 days, and at most 256 MB of them: past that the oldest changes are trimmed, and the summary says up to which day.
- **Clear history**, after a confirmation, deletes every recorded change. The saved feeds and their files are kept. It can't be undone.
- The history is a record only: no write or refresh reads it to decide anything, and a history that can't be read or written never stops a feed write.
