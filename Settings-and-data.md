## Settings

**Settings** is at the foot of the list on the left. On macOS, **Settings…** in the app menu opens it too. The page has five tabs: **General**, **Feeds**, **Publishing**, **API keys** and **Exceptions**.

![The Settings page's Feeds tab with both feed types ticked, an example location, Deny with status 403 and the first rule id 10000, and Revert and Save at the foot](images/settings-write-feed.png)

### Saving your changes

**Save**, at the foot of the page, saves your changes on every tab together. **Revert** goes back to what is saved. The line beside them names anything that needs correcting first, and its tab.

- A network left typed in the **Exceptions** tab's box is added when you save. If it can't be added, nothing is saved.
- The buttons that set, test or remove a link, token or key act at once and need no **Save**.
- Until you save, feeds use the saved settings, and the Settings item in the list says **Not saved**.
- Closing the app asks before it discards unsaved changes. Logging out, signing out or shutting down the computer doesn't ask, and the changes are lost.

### General

- **Export folder**: **Choose folder**, or **Use default** (see [Export folder](Building-feeds#export-folder)).
- **Include IPv6 networks** (on by default): when off, IPv6 is left out of the dataset, searches, exports and the AbuseIPDB blacklist download. Turning it back on needs a dataset update, which the app offers.
- **Ask before exporting large ranges** (on by default), with the IPv4 and IPv6 prefix thresholds, `/16` and `/32` by default (see [Large ranges](Building-feeds#large-ranges)).

### Feeds

- **Write feed**: the feed types to write, **Fortigate threat feeds, in the fortigate folder** and **ModSecurity IP lists, in the modsecurity folder**. A new install starts with neither ticked.
- The ModSecurity options show while its lists are ticked (see [Using a list with ModSecurity](Using-a-list-with-ModSecurity)):
  - **Where your server reads the lists**: a folder on the web server or an https link. It is kept and shown as plain text, so a link must carry a read-only SAS, never the one that publishes the lists. The app warns from 14 days before the SAS expires.
  - **Rule action**: **Log only** (the default), **Deny with status 403** or **Close with no reply (444)**.
  - **First rule id for new lists**: 10,000 by default, 1 to 99,999.
- **ASN export**: whether **Export** writes the ticked feed types as well as the report, whether IPv4 and IPv6 are included, and whether they go to separate files (all on by default).
- **Days of listings in the feed**: how many days of AbuseIPDB listings go into its feed, 30 by default, 1 to 365. Each address is kept for 365 days after it was last listed, so raising the number brings back addresses it had left out.

### Publishing

- **Blob Storage**: the upload link, its test and the read link, for uploading your feeds to a container your firewalls fetch them from (see [Publishing to Azure Blob Storage](Publishing-to-Azure-Blob-Storage)).
- **Refresh all while the app is open** (off by default) and **Hours between refreshes** (1 to 24, 6 by default): see [Refreshing while the app is open](Keeping-feeds-current#refreshing-while-the-app-is-open).

### API keys

**Reset token** removes the saved IPinfo token and asks for a new one. **Set key** saves an AbuseIPDB key and **Remove key** removes it. Both are kept in your operating system's key store.

### Exceptions

The networks no feed may block (see [Exceptions](Building-feeds#exceptions)).

## Where data is stored

Nothing is written to the program folder. Exports and feeds go to the [export folder](Building-feeds#export-folder), `Documents/PoorMansFeed` by default. Everything else is in your per-user app data folder: `%LOCALAPPDATA%\PoorMansFeed` on Windows, and `~/Library/Application Support/PoorMansFeed` on macOS.

| File in the app data folder | What it holds |
|------|-------|
| `ipinfo.db` | The IPinfo dataset |
| `config.db` | The settings file, encrypted: your settings, exceptions and saved feeds, the AbuseIPDB and IPinfo download counts, the ModSecurity rule id given to each list, and a record of what each Blob Storage file last received |
| `abuseipdb.db` | The AbuseIPDB rolling list. Only **Clear list** removes it. |
| `history.db` | The change history: 365 days of changes and at most 256 MB. Only **Clear history** removes it. |
| `google_cloud_ranges.json`, `azure_service_tags.json`, `aws_ip_ranges.json` | The saved cloud ranges, each with a `.source.json` file beside it |

Your token, keys and upload link are protected by the operating system. On Windows, each is a file in the app data folder, protected with DPAPI for your Windows account. On macOS, each is an item named `PoorMansFeed` in your login keychain, and the file is empty: it only marks that the item is saved.

| Secret | File | Keychain account on macOS |
|------|-------|-------|
| IPinfo API token | `ipinfo_token` | `ipinfo-api-token` |
| AbuseIPDB API key | `abuseipdb_key` | `abuseipdb-api-key` |
| Blob Storage upload link | `blob_upload_link` | `blob-upload-link` |
| Key to the settings file | `config_key` | `config-key` |

After an update from 1.0.0, `settings.json.migrated` is your old settings file. The app doesn't read it again.

### If the settings file can't be opened

If `config.db` can't be used when the app starts, the app shows what is wrong in place of its pages. What you can do depends on the cause:

- **It was made by a newer version, is damaged, was changed outside the app, or can't be opened with the key saved on this computer.** Choose **Start fresh**. The old file is kept as `config.unreadable.db`.
- **It is missing, although the app has run before.** If you have a copy, put it back in the app data folder first, and **Start fresh** opens it as it is. Otherwise **Start fresh** makes a new one.
- **It is in use, can't be written, or its key can't be read now**, for example after you denied a keychain prompt. Nothing is changed. Fix the cause and open the app again.
- **An old `exceptions.json` can't be read.** Fix the file and open the app again, or choose **Start without exceptions**: the app starts with an empty list and keeps the file as `exceptions.unreadable.json`, so you can copy its networks back by hand.

A new settings file has the default settings, no exceptions and no saved feeds, and the AbuseIPDB download count starts again. The dataset, the AbuseIPDB list, the change history and your API keys are kept.
