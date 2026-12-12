Type into the search box and press Enter or choose **Search**:

- `AS15169` or `15169` lists every network for that AS
- `8.8.8.8` lists the networks that contain that IPv4 address
- An IPv6 address works the same way

Addresses are read only in their plain form. A legacy form such as `010.0.0.1` or `192.168.1` is rejected rather than searched as a different address.

The list shows up to 300 networks. The summary above it gives the full count.

![IPInfo Lookup after a search for AS64496, with its example networks, results buttons and summary](images/searching-asn.png)

Right-click a result (on a Mac, click with two fingers) to open the searched address or AS on ipinfo.io, or the address on AbuseIPDB's website, in your browser. Both websites are free to use. The address items can be chosen only for a public address, and nothing leaves the app until you pick one.

The same menu copies from the row you clicked: **Copy network** copies its network, and **Copy AS number** its AS number (such as `AS64496`), which can't be chosen for a row with no AS. Nothing is shown when a copy works; if it fails, the app says so. The menu has no keyboard route.

To find which cloud service and region an address belongs to, use [Cloud Address Lookup](Finding-an-address-in-cloud-ranges).

## Checking an address with AbuseIPDB

After an address search, **Check AbuseIPDB** in the results header sends that address to AbuseIPDB and shows its abuse confidence score for the last 30 days, with the number of reports, how many users made them and the date of the last one (UTC). Nothing is sent until you press it, and a private, reserved or documentation address is never sent.

The first time, the app asks for your AbuseIPDB API key (you'll find it in your AbuseIPDB account under API) and keeps it like the IPinfo token. If AbuseIPDB doesn't accept the saved key, the app asks for a new one. The free tier allows 1,000 checks a day; when the limit is reached, the app says when it lifts. With IPv6 turned off on the **General** tab of Settings, IPv6 addresses aren't searched, so they can't be checked either.

## Keeping the dataset up to date

Searches read a copy of the IPinfo Lite dataset kept on your computer. Each time the app opens, it checks whether a newer dataset is available, and the dataset status at the top right of the window shows the answer:

- **Dataset up to date**, with a green dot: no newer dataset is available.
- **Update available**, **Update check failed**, **No dataset** or **Update failed**, in yellow: the dataset needs your attention.
- **Checking for updates…**, or an update's progress such as `Updating 42%`, while a check or an update runs.

Choose the status to open its drop-down. It shows the status, a line on what it means, and the day the dataset was downloaded with its number of ranges, above two buttons:

- **Check for updates** checks again. It downloads nothing.
- **Update dataset…**, offered only while the dataset isn't up to date, opens the **Dataset update** window and starts the download. Closing that window keeps the update running: choose **Show progress** in the drop-down to bring it back. **Cancel update** is in the window. A cancelled or failed update leaves the existing dataset in use.

![The dataset status drop-down open over IPInfo Lookup, with the example dataset up to date](images/dataset-status.png)

You can search while a check runs, but not while an update is running. IPinfo allows 10 dataset downloads a day. While [Refresh all](Keeping-feeds-current#refresh-all) runs, the drop-down says **Refresh all is running** and its buttons are off.
