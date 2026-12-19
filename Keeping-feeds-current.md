Every feed you write is saved, so the app can write it again from the latest data. **Saved feeds**, in the list on the left, lists them, and its **Refresh all** brings them all up to date. **Change history**, under it, lists every address or network each write added or removed.

![The Saved feeds page after Refresh all, with five example feeds, one of each kind, one of them retired, and the next refresh named under Feeds](images/saved-feeds.png)

## Saved feeds

A feed is saved each time you write it from its page: an ASN feed by **Export** on **IPInfo Lookup** (while **Write the ticked feed types with each ASN export** is on), any other by **Write feed**. Writing the same feed again replaces its saved feed.

- **What is kept.** What you chose (the AS number, region, service or service tag), the ranges you ticked or unticked by hand, and your answers about large ranges.
- **What isn't.** The feed types and the IPv4, IPv6 and split switches. Every write and refresh takes them from the **Feeds** tab of Settings.
- **On a cloud page,** **Check ranges** applies the ticks you made by hand in the saved feed of the same name. **Tick all** and **Untick all** override them.
- **Copy links**, on each row, gives you the links to the feed's files in Azure Blob Storage (see [Copying the links for a firewall](Publishing-to-Azure-Blob-Storage#copying-the-links-for-a-firewall)).

### Retire feed and Remove

Retire a feed before you remove it, so that your firewalls stop matching its addresses.

- **Retire feed** rewrites the feed's files in `fortigate/` and `modsecurity/` with no addresses, whatever is ticked, so a FortiGate or ModSecurity server matches none of them once it reads the files again. They stay empty until you write the feed again from its page; **Refresh all** leaves them alone. Only files in the export folder set now are changed. **AbuseIPDB Blacklist** has the same button for its feed.
- **Remove** forgets the saved feed, so **Refresh all** no longer updates it. Its files on this computer stay as they are. Writing the feed again from its page saves it again.

Both keep the feed's change history. If you publish to Azure Blob Storage, they can also change the files in the container: see [Retiring before you remove a feed](Publishing-to-Azure-Blob-Storage#retiring-before-you-remove-a-feed).

## Refresh all

**Refresh all**, at the top of **Saved feeds**, works in this order:

1. It updates the IPinfo dataset, when a new one is out and an ASN or cloud feed is saved. IPinfo allows 10 downloads a day, and Refresh all keeps the last 3 for **Update dataset…**.
2. It checks the Google Cloud, Azure and AWS files that the saved cloud feeds use.
3. It downloads the AbuseIPDB blacklist, when that feed and an AbuseIPDB key are saved, the last download is at least 6 hours old, and you would still have at least one download left that day.
4. It writes each saved feed whose entries changed, or whose files were removed or changed by hand.
5. It uploads the files to Blob Storage, if you set that up (see [When feeds are uploaded](Publishing-to-Azure-Blob-Storage#when-feeds-are-uploaded)).

When a download is held back or fails, the feeds use the data already there. Refresh all writes no ASN report.

**What goes into a cloud feed.** Confirmed ranges go in. A mixed range, or one not in IPinfo, goes in only if you ticked it by hand, and a large range keeps your answer. New mixed, not-in-IPinfo and large ranges are left out, and the feed's result says how many: to add them, tick them on the feed's page and write it. A range gone from the source drops out.

**While it runs,** the other pages can't write or check their sources. **Stop refresh** stops it and keeps the feeds already refreshed. Closing the app asks first, then stops it the same way; no file is left half written.

**When it ends,** the line under the list sums it up and each row shows its own result. Hold the pointer over a result to see why a feed was skipped or couldn't be refreshed, or how its upload went.

### Refreshing while the app is open

On the **Publishing** tab of Settings, tick **Refresh all while the app is open**, set **Hours between refreshes** (1 to 24, 6 by default) and choose **Save**. It is off by default.

- A refresh comes one interval after the app opens, this setting is saved or the last refresh ends. The line under **Feeds** on **Saved feeds** names the next one, in UTC.
- It runs only while the app is open, and the count starts again each time you open it.
- It waits for other work to finish. While a cloud page holds checked ranges you haven't written, it waits up to an hour past its time.
- On a Mac, after a new version, the keychain can ask once for access to your IPinfo token or AbuseIPDB key. Choose **Always Allow**; until you answer, the refresh waits.

## Change history

**Change history** shows each entry a feed write added or removed, when, in which feed, and what caused it.

- **Searching.** Type an address (`203.0.113.7`) or a network (`203.0.113.0/24`) and choose **Search** to find every change whose entry holds it or lies inside it. You can also narrow the list to one feed and a period.
- **Reason** says why an entry was removed, where the write can tell. **Left out at the write** means it was unticked, a large range you didn't choose, or past the AbuseIPDB feed's limit.
- **Limits.** The list shows at most 300 changes. The history keeps 365 days, and at most 256 MB: past that the oldest changes are trimmed.
- **Clear history** deletes every recorded change and can't be undone. The saved feeds and their files are kept.
