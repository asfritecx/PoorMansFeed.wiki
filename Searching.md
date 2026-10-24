Type into the search box and press Enter or choose **Search**:

- `AS15169` or `15169` lists every network for that AS
- `8.8.8.8` lists the networks that contain that IPv4 address
- An IPv6 address works the same way

Addresses are read only in their plain form. A legacy form such as `010.0.0.1` or `192.168.1` is rejected rather than searched as a different address.

The list shows up to 300 networks. The summary above it gives the full count.

![IPInfo Lookup after a search for AS64496, with its example networks, results buttons and summary](images/searching-asn.png)

Right-click a result (on a Mac, click with two fingers) to open the searched address or AS on ipinfo.io, or the address on AbuseIPDB's website, in your browser. Both websites are free to use. The address items can be chosen only for a public address, and nothing leaves the app until you pick one.

## Checking an address with AbuseIPDB

After an address search, **Check AbuseIPDB** in the results header sends that address to AbuseIPDB and shows its abuse confidence score for the last 30 days, with the number of reports, how many users made them and the date of the last one (UTC). Nothing is sent until you press it, and a private, reserved or documentation address is never sent.

The first time, the app asks for your AbuseIPDB API key (you'll find it in your AbuseIPDB account under API) and keeps it like the IPinfo token. If AbuseIPDB doesn't accept the saved key, the app asks for a new one. The free tier allows 1,000 checks a day; when the limit is reached, the app says when it lifts. With IPv6 turned off in Settings, IPv6 addresses aren't searched, so they can't be checked either.
