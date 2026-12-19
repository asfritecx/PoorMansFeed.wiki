**Cloud Address Lookup** finds an IP address in the Google Cloud, Azure and AWS ranges the app has saved. Use it to see which cloud service and region an address from your logs belongs to.

## Searching an address

Type one IPv4 or IPv6 address into the box and press Enter or choose **Search**. Networks and ranges can't be searched; search an AS number on **IPInfo Lookup** instead.

**Saved ranges** lists each saved range that holds the address, with its **Network**, **Provider**, **Service**, **Region** and **Scope**, the narrowest first. AzureCloud and AMAZON are umbrella ranges that span many services, so they come last. The list shows up to 300 rows, and the summary above it gives the count.

![Cloud Address Lookup after a search for 203.0.113.37, found in an example AWS EC2 range and then the wider AMAZON range](images/cloud-address-lookup.png)

Right-click a row (on a Mac, click with two fingers) and choose **Copy network** to copy its network. Point at a value that is cut short to see it whole.

## Where the ranges come from

The page downloads nothing itself. It searches the files that **Google Cloud Lookup**, **Azure Lookup** and **AWS Lookup** saved on your computer (see [Where data is stored](Settings-and-data#where-data-is-stored)).

- If a provider has no ranges saved yet, open its page to download them.
- For newer ranges, open the provider's page. It looks for them the first time you open it after the app starts, and **Check for updates** on **Azure Lookup** and **AWS Lookup** looks again.
- The lines under the search box say when each provider's saved ranges were downloaded, not when a page last checked them.

## What the answer covers

The answer covers only the saved files:

- Google's file lists the ranges Google Cloud customers use, not Google's own services such as its public DNS.
- Azure's file covers Azure, not every Microsoft network.

So an address that no saved range holds may still belong to one of these companies. **IPInfo Lookup** shows who holds its network (see [Searching](Searching)).
