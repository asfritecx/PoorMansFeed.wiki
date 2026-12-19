Type into the search box and press Enter or choose **Search**:

- `AS15169` or `15169` lists every network for that AS
- `8.8.8.8`, or an IPv6 address, lists the networks that contain it

Type addresses in their plain form. A legacy form such as `010.0.0.1` or `192.168.1` is rejected rather than searched as a different address.

The list shows up to 300 networks. The summary above it gives the full count.

![IPInfo Lookup after a search for AS64496, with its example networks, results buttons and summary](images/searching-asn.png)

Right-click a result (on a Mac, click with two fingers) to copy its network or AS number, or to open the searched address or AS on ipinfo.io, or a public address on AbuseIPDB's website, in your browser. Nothing leaves the app until you pick a website.

To find which cloud service and region an address belongs to, use [Cloud Address Lookup](Finding-an-address-in-cloud-ranges).

## Checking an address with AbuseIPDB

After an address search, **Check AbuseIPDB** sends that address to AbuseIPDB and shows its abuse confidence score for the last 30 days, with the number of reports, how many users made them and the date of the last one (UTC). Nothing is sent until you press it, and a private, reserved or documentation address is never sent.

The first time, the app asks for your AbuseIPDB API key, which you'll find in your AbuseIPDB account under API. The free tier allows 1,000 checks a day.

## Keeping the dataset up to date

Searches read a copy of the IPinfo Lite dataset kept on your computer. Each time the app opens, it checks whether a newer one is available. The dataset status at the top right of the window shows the answer: a green dot when the dataset is up to date, yellow when it needs your attention.

Choose the status to open its drop-down:

- **Check for updates** checks again. It downloads nothing.
- **Update dataset…**, offered only while the dataset isn't up to date, opens the **Dataset update** window and starts the download. Closing that window keeps the update running, and **Show progress** in the drop-down brings it back. After **Cancel update**, or a failed update, the existing dataset stays in use.

![The dataset status drop-down open over IPInfo Lookup, with the example dataset up to date](images/dataset-status.png)

You can't search while an update is running. IPinfo allows 10 dataset downloads a day. The drop-down's buttons are off while [Refresh all](Keeping-feeds-current#refresh-all) runs.
