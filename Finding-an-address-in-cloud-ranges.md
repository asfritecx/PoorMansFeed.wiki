**Cloud Address Lookup**, in the list on the left between **AWS Lookup** and **AbuseIPDB Blacklist**, finds one IP address in the Google Cloud, Azure and AWS ranges the app has saved. Use it to see which cloud service and region an address from your logs belongs to.

## Searching an address

Type one IPv4 or IPv6 address into the box and press Enter or choose **Search**. A network, a range or other text can't be searched, and an AS number is searched on **IPInfo Lookup** instead.

The list under **Saved ranges** shows each saved range that holds the address, with its **Network**, **Provider**, **Service**, **Region** and **Scope**, the narrowest first. AzureCloud and AMAZON are umbrella ranges that span many services, so they come after the rest. The summary above the list gives the count, and the list shows up to 300 rows.

![Cloud Address Lookup after a search for 203.0.113.37, found in an example AWS EC2 range and then the wider AMAZON range](images/cloud-address-lookup.png)

When the last search looked in the saved ranges, coming back to the page searches its address again, so ranges a page saved in the meantime show. After a search of something that isn't an address, or one that couldn't be done, it searches nothing.

Right-click a row (on a Mac, click with two fingers) and choose **Copy network** to copy its network. Nothing is shown when the copy works; if it fails, the line under the list says so. The menu has no keyboard route.

When the window is small, a long value is cut short; point at it to see it whole.

## Where the ranges come from

The page downloads nothing itself. It searches the files that **Google Cloud Lookup**, **Azure Lookup** and **AWS Lookup** saved in the app's data folder (see [Where data is stored](Settings-and-data#where-data-is-stored)):

- Each of those pages downloads its ranges the first time you open it after the app starts, and **Check for updates** on **Azure Lookup** and **AWS Lookup** looks for newer ones.
- A page saves ranges only when they are new. So the three lines under the search box say, for each provider, when its saved ranges were downloaded, not when a page last checked them. They show as soon as you open the page, before a search.
- A line says when a provider has no ranges saved yet (open its page to download them), or when its saved ranges couldn't be read (search again, or restart the app and open that page).

## What the answer covers

The answer covers only the saved files:

- Google's file lists the ranges Google Cloud customers use, not Google's own services such as its public DNS.
- Azure's file covers Azure, not every Microsoft network.

So an address that no saved range holds may still belong to one of these companies. **IPInfo Lookup** shows who holds its network (see [Searching](Searching)).
