Before you write a feed, tick its type under **Write feed** on the **Feeds** tab of Settings. Each feed is written once for every type ticked, under the same name:

- FortiGate threat feeds go into the `fortigate/` folder inside the [export folder](#export-folder).
- ModSecurity IP lists go into its `modsecurity/` folder. They hold the same entries, and only the first line differs. The paths below name the `fortigate/` copy. If a FortiGate file can't be written, the ModSecurity copies after it aren't written either.

A type you untick keeps its files, but they stop updating. With no type ticked, writing a feed first offers **Open Settings**. If you choose **Close** instead, **Write feed** writes nothing, and **Export** writes only the ASN report.

A feed is plain text, with one network or address per line. The `#` lines at the top say what it holds, the address family, when it was written (UTC), the number of entries, what your exceptions changed and the IPinfo attribution (the AbuseIPDB feed has none). File names carry no date, so writing a feed again replaces its file.

When an address family has no entries, no new file is made for it. A file that already exists is rewritten with no entries, never deleted, so a server that reads it stops blocking what it held. But with IPv6 off in Settings, the IPv6 files of ASN and cloud feeds are left as they are and stop updating.

Each feed you write is saved, so **Refresh all** can write it again from the latest data (see [Keeping feeds current](Keeping-feeds-current)).

## From an ASN

Search for the AS on **IPInfo Lookup**, then choose **Export**. It writes every network for the AS, not only the rows on screen:

- `AS{number}.txt`: a report with a table of networks, country and domain, and the IPinfo attribution.
- `fortigate/AS{number}_ipv4.txt` and `fortigate/AS{number}_ipv6.txt`, or `fortigate/AS{number}.txt` when IPv4 and IPv6 are not split. These feeds are written while **Write the ticked feed types with each ASN export** is on, on the **Feeds** tab of Settings.

## How the cloud pages work

**Google Cloud Lookup**, **Azure Lookup** and **AWS Lookup** work the same way:

1. Choose what to block, then **Check ranges**. Each range is compared with the IPinfo dataset. It is confirmed when every network it overlaps belongs to the provider, by the AS domains named in each section below.
2. Review the ticks. Confirmed ranges start ticked; mixed ranges and ranges not in IPinfo start unticked. **Tick all** and **Untick all** change every range.
3. Choose **Write feed**. It asks about [large ranges](#large-ranges), then writes the files.

If you wrote the same feed before, the ticks you changed by hand are applied again after **Check ranges**. IPv6 ranges are left out when IPv6 is off on the **General** tab of Settings.

Right-click a range (on a Mac, click with two fingers) for **Copy network** or **Copy AS number**, which needs every network the range overlaps to have the same AS.

Azure Lookup and AWS Lookup show the copy of the provider's file saved last time, and look for a newer one the first time you open the page after the app starts. **Check for updates** looks again. If the provider can't be reached, the saved copy stays in use.

## From Google Cloud ranges

The ranges come from `https://www.gstatic.com/ipranges/cloud.json`, read the first time you open the page after the app starts. Choose a region. A range is confirmed when the AS domain is google.com. **Write feed** writes:

- `GoogleCloud_{region}_ipv4.txt` and `GoogleCloud_{region}_ipv6.txt`
- `GoogleCloud_{region}_global_ipv4.txt` and `GoogleCloud_{region}_global_ipv6.txt` when global ranges were added to a region

![Google Cloud Lookup for europe-west2 after Check ranges, with example rows Confirmed, Mixed and Not in IPinfo](images/google-cloud-lookup.png)

## From Azure service tags

The ranges come from Microsoft's service tags file, which Microsoft publishes weekly. See [How the cloud pages work](#how-the-cloud-pages-work) for the steps.

- Choose a **Service** (such as AzureCloud, Storage or Sql) and a **Region** (All regions covers the whole service).
- A range is confirmed when the AS domain is microsoft.com. Other Microsoft networks show as mixed.
- **Write feed** writes `fortigate/Azure_{tag}_ipv4.txt` and `fortigate/Azure_{tag}_ipv6.txt`. The dot in the tag name becomes an underscore, so `Storage.SoutheastAsia` is `Azure_Storage_SoutheastAsia_ipv4.txt`.

## From AWS ranges

The ranges come from `ip-ranges.json`, the file AWS publishes for its public address ranges. It needs no sign-in. See [How the cloud pages work](#how-the-cloud-pages-work) for the steps.

- Choose a **Service** (EC2 is selected to start with) and a **Region** (All regions covers the whole service). One region is one feed, so to block several countries, write one feed per region and add them all to your firewall.
- A range is confirmed when the AS domain is amazon.com, or one of the other operators of AWS regions: sinnet.com.cn (`cn-north-1`), westcloudvalley.com (`cn-northwest-1`) and aws.eu (`eusc-de-east-1`). Ranges that overlap other networks, such as China Telecom and China Mobile blocks, show as mixed.
- **Write feed** writes `fortigate/AWS_{service}_{region}_ipv4.txt` and `fortigate/AWS_{service}_{region}_ipv6.txt`, for example `AWS_EC2_cn-north-1_ipv4.txt`. For all regions the names are `AWS_{service}_all_ipv4.txt` and `_ipv6.txt`.

Two things to know before you block by region:

- **Regions are shown by their AWS id**, such as `ap-east-1`, not by country, because IPinfo may place a region's addresses elsewhere. It lists `me-west-1` in Saudi Arabia, not Israel, and `sa-west-1` in Chile. The results list shows IPinfo's country for each range, so check it before you write.
- **A region is where the data centre is, not who the customer is.** A feed of the China and Hong Kong regions blocks instances hosted there. It does not stop someone in a banned country from using EC2 in `us-east-1`, and AWS has no regions in most sanctioned countries.

## From the AbuseIPDB blacklist

**AbuseIPDB Blacklist** keeps a rolling list of the addresses AbuseIPDB's blacklist has named, and writes a feed from it. It uses the same API key as **Check AbuseIPDB**, and asks for one when it needs it.

![The AbuseIPDB Blacklist page with example data: the facts row, the buttons and the offending networks by AS](images/abuseipdb-blacklist.png)

1. **Download blacklist** adds the free blacklist (the 10,000 most reported addresses) to the list on this computer. The free plan allows 5 downloads a day, and the page shows how many are left. With IPv6 off on the **General** tab of Settings, all 10,000 are IPv4.
2. **Write feed** writes `fortigate/AbuseIPDB_rolling_ipv4.txt` and `fortigate/AbuseIPDB_rolling_ipv6.txt`. With IPv6 off, an existing IPv6 file is emptied.

The feed holds the addresses listed in the 30 days before the last download, less those your exceptions cover. Change the number in **Days of listings in the feed**, on the **Feeds** tab of Settings. Each file holds at most 131,072 addresses; the most recently listed are kept.

AbuseIPDB's terms don't allow its data to be republished, so serve the file only where your own firewalls read it.

Two reports help you review the list. Exceptions aren't applied to either:

- **Offending networks** groups the listed addresses by AS. The search button on a row looks the AS up on **IPInfo Lookup**, where **Export** writes its feed.
- **New addresses**, at the top right, lists what the last download added, with each address's score and last report. It shows at most 300 lines, and **Copy** takes all of them.

Right-click a row in either to open it on ipinfo.io or copy it; a new address also opens on AbuseIPDB's website.

To stop using the feed or empty the list:

- **Retire feed** rewrites the AbuseIPDB feed files with no addresses, in both `fortigate/` and `modsecurity/`, whatever is ticked. The list is kept. **Refresh all** leaves the feed alone until the next **Write feed** fills the files again. To retire the files of one type only, untick it, press **Retire feed**, then **Write feed**.
- **Clear list** removes every downloaded address from this computer. The download count, the API key and the feed files are kept.

## Large ranges

Before an export or a feed is written, networks broader than the thresholds are listed in a dialog. Each starts unticked and is left out unless you tick it, so a very broad range isn't blocked by accident.

The default thresholds are IPv4 `/16` and IPv6 `/32`. Only a shorter prefix counts as large: a `/16` is not large, and a `/15` is. Change them on the **General** tab of Settings.

## Exceptions

The **Exceptions** tab of Settings holds networks that no feed may block, such as your offices, payment providers, uptime monitors and partners. Type a network (`203.0.113.0/24`) or a single address (`203.0.113.7`) and a note on why, choose **Add**, then **Save**. A network typed with host bits set, such as `203.0.113.7/24`, is added as `203.0.113.0/24`.

![The Exceptions tab of Settings with the network and note boxes, four example exceptions, and Revert and Save at the foot](images/settings-exceptions.png)

- Exceptions are cut out of every feed, FortiGate and ModSecurity alike, when it is next written. They don't apply to reports: the ASN report and the AbuseIPDB offending networks still list everything.
- A range that holds an exception is replaced by the fewest networks that cover the rest of it (a `/16` less one address is 16 networks). A range that an exception covers is left out.
- A feed that exceptions changed says so in its header, for example `# Exceptions: 2 ranges cut, 1 removed`.
- The list holds up to 5,000 networks. Right-click one and choose **Copy network** to copy it.

## Export folder

Exports go to `Documents/PoorMansFeed` by default. You can choose another folder on the **General** tab of Settings. Feeds already written to the earlier folder stay there and aren't updated. **Open folder** opens the export folder.

ASN reports go into the folder itself, and feeds into its `fortigate` and `modsecurity` folders.

Keep the export folder one that only your account can write. The app won't write a feed through a link someone put in place of the file. But another account that can write the folder could replace the `fortigate` or `modsecurity` folder itself with a link and send every feed somewhere else.
