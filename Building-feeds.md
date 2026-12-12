Each feed is written once for every feed type ticked under **Write feed** on the **Feeds** tab of Settings, under the same name: FortiGate threat feeds into the `fortigate/` folder inside the export folder, and ModSecurity IP lists into its `modsecurity/` folder. The FortiGate files are written first. The two copies of a feed hold the same entries and differ only in their first line, which says which kind of file it is. The paths below name the `fortigate/` copy; the `modsecurity/` copy has the same name.

A feed is plain text: a few `#` comment lines saying what it holds, the address family, when it was written (UTC), the number of entries, what your exceptions changed (only when they changed something) and the IPinfo attribution (the AbuseIPDB feed has none), then one network or address per line. File names carry no date, so writing a feed again replaces the file at the same path. When a file can't be written, the result line names it and any written before it. If a FortiGate file can't be written, the ModSecurity copies after it aren't written either.

Each feed you write is saved with what you chose for it, so **Refresh all** can write it again from the latest data, and every write's added and removed entries go into the change history (see [Keeping feeds current](Keeping-feeds-current)).

If no feed type is ticked, **Write feed**, and **Export** while **Write the ticked feed types with each ASN export** is on, first show a dialog saying so, with **Open Settings**, which takes you to the feed types, and **Close**. After **Close**, **Write feed** writes nothing, and **Export** writes only the ASN report. A type you untick keeps its files as they were: they are no longer written or deleted, so they stop updating.

## From an ASN

Search for the AS, then choose **Export**. Export writes every network for the AS, not only the rows on screen:

- `AS{number}.txt`: a report with a table of networks, country and domain, and the IPinfo attribution at the foot.
- `fortigate/AS{number}_ipv4.txt` and `fortigate/AS{number}_ipv6.txt`, or `fortigate/AS{number}.txt` when IPv4 and IPv6 are not split, and the same names in `modsecurity/`. The feed is written while **Write the ticked feed types with each ASN export** is on, on the **Feeds** tab of Settings, once for each ticked feed type: **Fortigate threat feeds, in the fortigate folder** and **ModSecurity IP lists, in the modsecurity folder**.

## From Google Cloud ranges

The list on the left of the window switches between **IPInfo Lookup**, **Google Cloud Lookup**, **Azure Lookup**, **AWS Lookup**, **Cloud Address Lookup**, **AbuseIPDB Blacklist**, **Saved feeds** and **Change history**. The window can be resized, and the results lists grow with it.

Google Cloud Lookup reads the ranges from `https://www.gstatic.com/ipranges/cloud.json` the first time you open it after the app starts. It saves a copy in the app's data folder when the file is new, for [Cloud Address Lookup](Finding-an-address-in-cloud-ranges) to search. Choose a region, then **Check ranges**. A prefix is confirmed when every overlapping network's AS domain is google.com. Confirmed rows start ticked. **Write feed** asks about large ranges, then writes into the folder of each ticked feed type, `fortigate/` or `modsecurity/`:

- `GoogleCloud_{region}_ipv4.txt` and `GoogleCloud_{region}_ipv6.txt`
- `GoogleCloud_{region}_global_ipv4.txt` and `GoogleCloud_{region}_global_ipv6.txt` when global ranges were added to a region

A family with no ranges writes no file. IPv6 ranges are left out when IPv6 is off on the **General** tab of Settings.

**Tick all** and **Untick all**, on each cloud page, tick or untick every range in it. A large range ticked this way is still asked about when you write. After **Check ranges**, if the feed is saved, the ranges you ticked or unticked by hand when you last wrote it are ticked or unticked again, and the line under the list says how many (see [Saved feeds](Keeping-feeds-current#saved-feeds)).

On **Google Cloud Lookup**, **Azure Lookup** and **AWS Lookup**, right-click a range (on a Mac, click with two fingers) to copy it: **Copy network** copies its network, and **Copy AS number** its AS number, which can be chosen only when every network the range overlaps has the same AS. Nothing is shown when a copy works; if it fails, the line under the list says so. The menu has no keyboard route.

![Google Cloud Lookup for europe-west2 after Check ranges, with example rows Confirmed, Mixed and Not in IPinfo](images/google-cloud-lookup.png)

## From Azure service tags

Azure Lookup builds the same kind of feed from Microsoft's service tags file, which Microsoft publishes weekly.

- When Azure Lookup opens, the app shows the copy it saved last time, then reads the download page. If the page names a newer file, the app downloads it and replaces the saved copy. **Check for updates** does the same on request. If the page can't be read, the saved copy stays in use and the status line says so.
- The status line names the file's date, its change number and when it was last checked.
- Choose a **Service** (such as AzureCloud, Storage or Sql) and a **Region** (All regions covers the whole service), then **Check ranges**. A prefix is confirmed when every overlapping network's AS domain is microsoft.com. Confirmed rows start ticked. Other Microsoft networks show as mixed and start unticked.
- **Write feed** asks about large ranges, then writes `fortigate/Azure_{tag}_ipv4.txt` and `fortigate/Azure_{tag}_ipv6.txt`. The dot in the tag name becomes an underscore, so `Storage.SoutheastAsia` is `Azure_Storage_SoutheastAsia_ipv4.txt`.

## From AWS ranges

AWS Lookup builds the same kind of feed from AWS's `ip-ranges.json`, the file AWS publishes for its public address ranges. It needs no sign-in.

- When AWS Lookup opens, the app shows the copy it saved last time, then asks AWS whether the file changed. If it did, the app downloads it and replaces the saved copy. If not, nothing is downloaded. **Check for updates** does the same on request. If AWS can't be reached, the saved copy stays in use and the status line says so.
- The status line names the file's creation time (UTC) and when it was last checked.
- Choose a **Service** (EC2 is selected to start with) and a **Region** (All regions covers the whole service), then **Check ranges**. One region is one feed, so to block several countries, write one feed per region and add them all to your firewall. Regions are shown by their AWS id, such as `cn-north-1` or `ap-east-1`, not by a country name: where AWS puts a region is not always where IPinfo places its addresses (IPinfo lists `me-west-1` in Saudi Arabia, not Israel, and `sa-west-1` in Chile). The results list shows IPinfo's country for each range, so check it before you write.
- A prefix is confirmed when every overlapping network's AS domain is amazon.com, or one of the other operators of AWS regions: sinnet.com.cn (`cn-north-1`), westcloudvalley.com (`cn-northwest-1`) and aws.eu (`eusc-de-east-1`). Confirmed rows start ticked. Ranges that overlap other networks (China Telecom and China Mobile blocks, for example) show as mixed and start unticked; tick them by hand if you want them.
- **Write feed** asks about large ranges, then writes `fortigate/AWS_{service}_{region}_ipv4.txt` and `fortigate/AWS_{service}_{region}_ipv6.txt`, or `AWS_{service}_all_ipv4.txt` and `_ipv6.txt` for all regions, for example `AWS_EC2_cn-north-1_ipv4.txt`.
- A region is where the data centre is, not who the customer is. A feed of the China and Hong Kong regions blocks instances hosted there. It does not stop someone in a banned country from using EC2 in `us-east-1`, and AWS has no regions in most sanctioned countries.

## From the AbuseIPDB blacklist

**AbuseIPDB Blacklist** keeps a rolling list of the addresses AbuseIPDB's blacklist has named, and writes a feed from it. It uses the same API key as **Check AbuseIPDB**, and asks for one when none is saved or AbuseIPDB doesn't accept it.

![The AbuseIPDB Blacklist page with example data: the facts row, the buttons and the offending networks by AS](images/abuseipdb-blacklist.png)

- **Download blacklist** downloads the free blacklist (the 10,000 most reported addresses) and adds it to the list on this computer, without duplicates. With **Include IPv6 networks** off on the **General** tab of Settings, it asks for IPv4 addresses only, so all 10,000 are IPv4. The free plan allows 5 downloads a day. The page shows how many are left; when none are, it says when the next can be sent, and pressing the button sends nothing.
- **Write feed** writes `fortigate/AbuseIPDB_rolling_ipv4.txt` and `fortigate/AbuseIPDB_rolling_ipv6.txt`: the addresses listed in the days before the last download, as many days as **Days of listings in the feed** sets on the **Feeds** tab of Settings (30 by default), less every address your exceptions cover, and at most 131,072 a file (the most recently listed are kept). When a family has no addresses and its file exists, the file is rewritten with none, so a FortiGate or ModSecurity that reads it follows the list down to empty. With IPv6 off, an existing IPv6 file is emptied.
- **Retire feed**, after a confirmation, rewrites each AbuseIPDB feed file that exists with no addresses, in both `fortigate/` and `modsecurity/`, whatever is ticked, so a FortiGate or ModSecurity server matches none of them once it reads the file again. The list and the change history are kept, and the saved feed is marked retired, so **Refresh all** leaves it alone; the next **Write feed** fills the files again. To retire the list of a type you unticked, press **Retire feed** and then **Write feed**, which fills the ticked type's files again. **Clear list**, after a confirmation, removes every downloaded address from this computer; the download count, the API key and the feed files are kept.
- **Offending networks** groups the listed addresses by AS using the IPinfo dataset, with each network's name, domain, address count and countries. It is a report, like the ASN report, so exceptions aren't applied. The search button on a row looks the AS up on **IPInfo Lookup**, where **Export** writes its feed. Right-click a row to open its AS on ipinfo.io, or choose **Copy AS number** to copy it.
- The feed header names AbuseIPDB as the source and says the data is for your own firewalls only. AbuseIPDB's terms don't allow it to be republished, so serve the file only where your own firewalls read it.
- **New addresses**, at the top right of the page, lists the addresses the last download added to the list: each address, its AbuseIPDB score and the day of its last report, at most 300 lines shown, with **Copy** for all of them. Right-click an address to open it on ipinfo.io or AbuseIPDB's website, or choose **Copy address** to copy that one address. It is a report, so exceptions aren't applied.
- Closing the app while the page is downloading, clearing the list, or writing or retiring the feed asks first.

## Large ranges

Before an export or a feed is written, networks broader than the thresholds are listed in a dialog. The defaults are IPv4 `/16` and IPv6 `/32`, and a network counts as large only when its prefix is shorter, so a `/16` is not large and a `/15` is. Every one starts unticked, so it is left out unless you tick it. This stops a very broad range from being added to a block list by accident.

## Exceptions

The **Exceptions** tab of Settings holds networks that no feed may block, such as your offices, payment providers, uptime monitors and partners. Type a network (`203.0.113.0/24`) or a single address (`203.0.113.7`) and a note on why, choose **Add**, then **Save**. A network typed with host bits set, such as `203.0.113.7/24`, is added as `203.0.113.0/24`, and the page says so.

![The Exceptions tab of Settings with the network and note boxes, four example exceptions, and Revert and Save at the foot](images/settings-exceptions.png)

- Every feed, FortiGate or ModSecurity, from an ASN, a cloud provider or the AbuseIPDB blacklist, has the exceptions cut out before it is written (the AbuseIPDB feed leaves out each address an exception covers). A range that holds an exception is replaced, in its place in the feed, by the fewest networks that cover the rest of it (a `/16` less one address is 16 networks). A range that an exception covers is left out. The ASN report and the AbuseIPDB offending networks still list everything.
- A feed that exceptions changed says so in its header, for example `# Exceptions: 2 ranges cut, 1 removed`, and the line under the results says how many were cut or removed. A feed that no exception touched is written exactly as it would be without them.
- When exceptions remove every range of one address family and that family's file exists from an earlier write, the file is rewritten with no entries, in every feed, FortiGate and ModSecurity copies alike, so a server that reads it stops blocking what the exception covers. The result line names it as emptied. A family that never had a file gets none, and no feed file is ever deleted.
- Right-click an exception (on a Mac, click with two fingers) and choose **Copy network** to copy its network. If the copy fails, the page says so.
- The list holds up to 5,000 networks and is kept with your settings in the app's settings file (see [Where data is stored](Settings-and-data#where-data-is-stored)).

## Export folder

Exports go to `Documents/PoorMansFeed` by default. You can choose another folder on the **General** tab of Settings. Feeds already written to the earlier folder stay there and aren't updated, and the Settings page says so when you save. **Open folder** opens the export folder.

Inside it, FortiGate threat feeds go into the `fortigate` folder and ModSecurity IP lists into the `modsecurity` folder. Each folder is made by the first feed written into it, and the folder of a type that isn't ticked is left alone, except by **Retire feed**, on **Saved feeds** or **AbuseIPDB Blacklist**.

Keep the export folder one that only your account can write. The app won't write a feed through a link someone put in place of the file, but another account that can write the folder could replace the `fortigate` or `modsecurity` folder itself with a link and send every feed somewhere else.
