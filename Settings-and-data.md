## Settings

**Settings** is at the foot of the list on the left, with the gear icon. On macOS, **Settings…** in the app menu opens it too. The page has five tabs across the top: **General**, **Feeds**, **Publishing**, **API keys** and **Exceptions**.

![The Settings page's Feeds tab with both feed types ticked, an example location, Deny with status 403 and the first rule id 10000, and Revert and Save at the foot](images/settings-write-feed.png)

### Saving your changes

A bar at the foot of the page, on every tab, holds **Revert** and **Save**. **Save** saves everything you changed on every tab, the options and the exceptions together. **Revert** goes back to what is saved. The line beside them says **Changes not saved**, what was saved, or what went wrong, naming the part that couldn't be saved.

- An option that can't be saved, such as a ModSecurity location that can't be used, is named on that line with its tab, for example "Correct the ModSecurity location or clear it on the Feeds tab.", and **Save** stays off until you correct it.
- A network left typed in the **Exceptions** tab's box is added when you save. If it can't be added, nothing is saved, the **Exceptions** tab opens and the line says so.
- The buttons that set or remove a link or key (**Set link…**, **Remove link**, **Test**, **Set read link…**, **Reset token**, **Set key** and **Remove key**) act at once and need no **Save**.

Changes stay on the page until you save or revert them, also while you use the other pages. While something isn't saved, the Settings item in the list says **Not saved**, and closing the app asks before it discards the changes. Logging out, signing out or shutting down the computer closes the app without asking, and the changes are lost. A feed written while changes aren't saved uses the saved settings, and its result line says so.

### General

- **Export folder**: **Choose folder**, or **Use default** (see [Export folder](Building-feeds#export-folder)).
- **Include IPv6 networks** (on by default). When off, IPv6 networks are left out of the dataset, searches and exports, an IPv6 address search says so, and the AbuseIPDB blacklist download asks for IPv4 addresses only. Turning it back on needs a dataset update, which the app offers.
- **Ask before exporting large ranges**, and the IPv4 and IPv6 prefix thresholds (whole numbers only).

### Feeds

- **Write feed**: the feed types that **Write feed**, **Export** and **Refresh all** write, **Fortigate threat feeds, in the fortigate folder** and **ModSecurity IP lists, in the modsecurity folder**. Each feed is written once for every type ticked. A new install starts with neither ticked, and an update from an earlier version keeps FortiGate ticked. While ModSecurity is ticked, its options show under it (see [Using a list with ModSecurity](Using-a-list-with-ModSecurity)):
  - **Where your server reads the lists**: a folder on the web server or an https link. The note under it says why a location can't be used, or when a link's SAS expires, with a warning from 14 days before; hold the pointer over the note to read all of it. The line under the note reminds you that the location is kept and shown as plain text, so a link must carry a read-only SAS, never the one that publishes the lists. While ModSecurity is ticked, a location that can't be used stops **Save** until you correct it or clear it.
  - **Rule action**: **Log only** (the default), **Deny with status 403** or **Close with no reply (444)**.
  - **First rule id for new lists** (10,000 by default, 1 to 99,999). A list keeps the id it was first given; a new list takes this id, or the next one above every id kept.
- **ASN export**: whether **Export** writes the ticked feed types as well as the report, whether IPv4 and IPv6 are included, and whether they are written to separate files (all on by default).
- **AbuseIPDB**: **Days of listings in the feed**, how many days of AbuseIPDB listings go into its feed. An address is in the feed while it was listed within this many days of the last download (30 by default, 1 to 365). Each address is kept in the list for 365 days after it was last listed, so raising the number brings back addresses it had left out (see [From the AbuseIPDB blacklist](Building-feeds#from-the-abuseipdb-blacklist)).

### Publishing

- **Blob Storage**: uploads the feeds you write to an Azure Blob Storage container, for the firewalls to fetch. **Set link…** saves the upload link, which is kept in your operating system's key store like the API keys and never shown again, and tests the container. **Remove link**, after a confirmation, removes it; the files already in the container and the read link are kept. **Test** uploads a test file and checks that the container can't be read without a link. A bar under them shows what the last test found. **Set read link…** saves the **Blob Storage read link**, a container link that can only read, which the firewalls fetch the uploaded feeds with. See [Publishing to Azure Blob Storage](Publishing-to-Azure-Blob-Storage).
- **Refresh all**: **Refresh all while the app is open** (off by default) and **Hours between refreshes** (1 to 24, 6 by default), which can be changed only while it is ticked: runs **Refresh all** on its own while the app is open. A refresh comes one interval after the app opens, this setting is saved or the last refresh ends (see [Refreshing while the app is open](Keeping-feeds-current#refreshing-while-the-app-is-open)).

### API keys

**Reset token** removes the saved IPinfo token and asks for a new one. **Set key** saves an AbuseIPDB key and **Remove key** removes it. Both are kept in your operating system's key store, never in the app's files.

### Exceptions

The networks no feed may block (see [Exceptions](Building-feeds#exceptions)), saved with the rest by **Save**.

## Where data is stored

Nothing is written to the program folder.

| What | Where |
|------|-------|
| Dataset database, the settings file `config.db` (your settings, your exceptions, the AbuseIPDB and IPinfo download counts, the ModSecurity rule id given to each list, your saved feeds and a record of what each Blob Storage file last received, encrypted), the AbuseIPDB rolling list `abuseipdb.db`, the change history `history.db`, the saved Google Cloud ranges file (`google_cloud_ranges.json`, with `google_cloud_ranges.source.json`), Azure service tags file and AWS ranges file | Your per-user app data folder: `%LOCALAPPDATA%\PoorMansFeed` on Windows, and `~/Library/Application Support/PoorMansFeed` on macOS |
| API token | Windows: `ipinfo_token` in the app data folder, protected with DPAPI for your Windows account. macOS: the `PoorMansFeed` item in your login keychain (Keychain Access lists it); the empty `ipinfo_token` file in the app data folder only marks that a token is saved. |
| AbuseIPDB API key | Windows: `abuseipdb_key` in the app data folder, protected with DPAPI for your Windows account. macOS: a second item in your login keychain under `PoorMansFeed` (account `abuseipdb-api-key`); the empty `abuseipdb_key` file in the app data folder only marks that a key is saved. |
| Blob Storage upload link | Windows: `blob_upload_link` in the app data folder, protected with DPAPI for your Windows account. macOS: an item in your login keychain under `PoorMansFeed` (account `blob-upload-link`); the empty `blob_upload_link` file in the app data folder only marks that a link is saved. |
| Settings file key | Windows: `config_key` in the app data folder, protected with DPAPI for your Windows account. macOS: another item in your login keychain under `PoorMansFeed` (account `config-key`); the empty `config_key` file in the app data folder only marks that the key is saved. |
| Exports and feeds | The export folder (default `Documents/PoorMansFeed`): the ASN reports in the folder itself, FortiGate threat feeds in its `fortigate` subfolder and ModSecurity IP lists in its `modsecurity` subfolder |

The AbuseIPDB list and the change history are your data, not a cache. Only **Clear list** removes `abuseipdb.db`, and only **Clear history** removes `history.db`. The change history keeps 365 days of changes and at most 256 MB (see [Change history](Keeping-feeds-current#change-history)).

After an update from 1.0.0, `settings.json.migrated` in the app data folder is your old settings file. It is kept as it was, and the app doesn't read it again.

### If the settings file can't be opened

If `config.db` can't be used when the app starts, the app shows what is wrong in place of its pages and does nothing else:

- If the file was made by a newer version, is damaged, can't be opened with the key saved on this computer (or was changed outside the app), or is missing although the app has run before, **Start fresh**, after a confirmation, keeps the old file as `config.unreadable.db` and makes a new one with the default settings, no exceptions and no saved feeds, and the AbuseIPDB download count starts again. The dataset, the AbuseIPDB list, the change history and your API keys are kept. If you have a copy of a missing file, put it back in the app data folder first, and Start fresh opens it as it is.
- If the file is in use by another program, can't be written, or its key can't be read now (for example after you denied a keychain prompt), the app says so and changes nothing. Fix the cause and open the app again.
- If an `exceptions.json` was put in the app data folder before the app first made `config.db`, and it can't be read, the app offers **Start without exceptions**. Only if you choose it, the file is kept as `exceptions.unreadable.json`, so the networks it held can be copied back by hand, and the app starts with an empty list. Or fix `exceptions.json`, then close the app and open it again.
