![PoorMansFeed: build your own IP threat feeds from freely available data, beside IPInfo Lookup with example data](https://raw.githubusercontent.com/wiki/asfritecx/PoorMansFeed/images/banner.png)

How to use PoorMansFeed, the desktop app that builds IP threat feeds for FortiGate and ModSecurity from freely available data. These pages describe the latest [release](https://github.com/asfritecx/PoorMansFeed/releases/latest).

What the app is, what it needs, how to install it, how to open it the first time and the code signing policy are in the [README](https://github.com/asfritecx/PoorMansFeed#readme).

- [Searching](Searching): lookups by ASN or address, checking an address with AbuseIPDB, and keeping the dataset up to date
- [Finding an address in cloud ranges](Finding-an-address-in-cloud-ranges): which saved Google Cloud, Azure or AWS range holds an address
- [Building feeds](Building-feeds): feeds from an ASN, Google Cloud, Azure, AWS and the AbuseIPDB blacklist, large ranges, exceptions and the export folder
- [Keeping feeds current](Keeping-feeds-current): saved feeds, retiring a feed, Refresh all and its timer, and the change history
- [Publishing to Azure Blob Storage](Publishing-to-Azure-Blob-Storage): uploading feeds to a private container, its upload and read links, Test, and copying the links for a firewall
- [Using a feed on a FortiGate](Using-a-feed-on-a-FortiGate): serving a feed and adding it as an external connector
- [Using a list with ModSecurity](Using-a-list-with-ModSecurity): the lists, the rules that load them, and what to know on nginx and Apache
- [Settings and data](Settings-and-data): every setting, where the app keeps its data, and what to do if the settings file can't be opened

How to build the app from its source is in [BUILDING.md](https://github.com/asfritecx/PoorMansFeed/blob/main/BUILDING.md) in the repository, which goes out with each release's source.

![PoorMansFeed, built by a poor man for anyone who guards a network on a budget: from IPinfo Lite, Google Cloud, Azure, AWS and AbuseIPDB to FortiGate feeds and ModSecurity lists](https://raw.githubusercontent.com/wiki/asfritecx/PoorMansFeed/images/footer.png)
