The app can upload the feeds you write to a container in Azure Blob Storage, and your firewalls fetch them from there, so you no longer copy each file to a web server by hand. **Blob Storage**, on the **Publishing** tab of Settings, sets it up. Until you save an upload link there and a test finds the container private, nothing is uploaded and the pages work as before.

## What you need

- An Azure storage account that allows Shared Key access, because the links are signed with the account's key. A storage account with Shared Key access turned off isn't supported: an upload there says "The storage account doesn't allow Shared Key access, which an upload link needs, so nothing was uploaded."
- A private container in that account. Use a storage account with blob versioning and blob soft delete turned off, or prune old versions with a lifecycle rule: otherwise every upload keeps a copy of the old file.
- Two links to the container, each with a shared access signature (SAS), which you make in Azure:
  - an **upload link**, for the whole container (`sr=c`), that can create and write but not read or list (`sp=cw`). The app keeps it and uses it to upload.
  - a **read link**, for the same container, that can read, or read and list (`sp=r` or `sp=rl`). Your firewalls fetch the feeds with it. Anyone who has it can read every file in the container, so give it only to your firewalls.

Both are https links to `https://<account>.blob.core.windows.net/<container>`, with the SAS after the `?`, and each carries its expiry (`se`) unless a stored access policy holds it. A link that names a stored access policy can be revoked without changing the account's keys, so making each link from its own policy is a good idea. The app can't see the rights or expiry a policy holds: **Test** checks that the upload link can upload and cautions when it can read, but nothing checks the read link's rights or either policy's expiry.

## Setting the upload link

![The Publishing tab of Settings with an upload link saved, the bar saying Container private, found private on an example date, and no read link saved](images/settings-blob-storage.png)

1. Open **Settings**, choose the **Publishing** tab and, under **Blob Storage**, choose **Set link…**.
2. Paste the upload link in **Enter upload link** and choose **Save link**. It replaces any saved one, is kept in your operating system's key store for your account, as the API keys are, and is never shown again. It takes effect at once, with no **Save**.
3. Once it's saved, the container is tested (see [Testing the container](#testing-the-container)), and the bar in the **Blob Storage** card says both, for example **Upload link saved** over "It expires on 2027-03-01. The container is private. Feeds are uploaded to it."

A link the app can't use isn't saved, and the bar says why: for example it doesn't use https, isn't a Blob Storage link, isn't for a whole container, doesn't allow uploads, also allows reading the container, or has expired.

**Remove link**, after a confirmation, removes the saved upload link from this computer, and feeds are no longer uploaded. The files already in the container and the read link are kept.

From 14 days before the upload link expires, each upload's line ends with "The upload link expires on" and the date. Once it has expired, nothing is uploaded until you set a new one.

## Testing the container

**Test** uploads a test file and checks that the container can't be read without a link. While it runs, the button reads **Testing…**. Press it after setting the upload link, and again whenever you change the container's access. It first empties any AbuseIPDB files still waiting to be emptied, uploads a small test file, `poormansfeed-test.txt`, twice, reads it back with the upload link, with a caution when that link can read, and checks that it can't be read without a link.

The bar in the **Blob Storage** card shows what the test found, green, yellow or red:

- **Container private**: "Feeds are uploaded to it." Uploads can start.
- **Container public**: "The container can be read without a link: nothing is uploaded until it's private and tested again." Make the container private in Azure, then press **Test** again.
- **Couldn't check access**: "Whether the container is private couldn't be checked, so nothing is uploaded yet. Please test again."
- **Test failed**, with the reason.

A test that found the container private adds a caution when the upload link can also read, or expires within 14 days. When you come back to the page, the bar shows the state that lasts: **Container private** with the date and time the container was found private, **Not tested** until a test finds it private, or **Container public**. A test that failed or added a caution stays on the bar when you leave the page and come back, so you can still read it.

Saving the upload link forgets what was uploaded to its container, and feeds are uploaded only to a container a test has found private.

AbuseIPDB's terms don't allow its data to be republished. So after each upload of the AbuseIPDB feed, the app checks again that the file can't be read without a link. If a file there can be read without a link, the AbuseIPDB feed is emptied there and every upload to the container stops until a test finds it private again. If they couldn't all be emptied, the line says "The container's AbuseIPDB feeds couldn't all be emptied, so they may still be read without a link." If you have since set the upload link of another container, the **Blob Storage** card says "Another container still has AbuseIPDB feeds to empty. Set its upload link again to empty them."

## Saving the read link

**Blob Storage read link**, under the bar in the **Blob Storage** card, shows the saved read link, or **No read link is saved**. To set it, choose **Set read link…**, paste the link in the box (it opens holding the saved link) and choose **Save link**. It is checked and saved at once, with no **Save**, and kept in the settings file with your other settings. Clear the box to remove the read link.

- The line under the read link says how the save went, for example "Read link saved. Copy links on Saved feeds gives it to your firewalls."
- The note under the read link says why it can't be used, or when it expires, and warns from 14 days before it does: once it expires, the firewalls can't fetch the feeds.
- A link that can't be used isn't saved, and the line says why. The upload link is refused. A read link whose rights are in a stored access policy shows no rights, so while an upload link is saved, it is also refused until **Test** has run on that upload link: then the two can be told apart.

## When feeds are uploaded

- **After a write.** After **Write feed** on **Google Cloud Lookup**, **Azure Lookup**, **AWS Lookup** or **AbuseIPDB Blacklist**, after **Export** on **IPInfo Lookup** while it writes feeds, and after **Retire feed**, the files just written are uploaded. The line under the results says **Uploading to Blob Storage…**, then adds how it went to the write's line, for example "Uploaded 2 files to Blob Storage." or "2 files were already up to date in Blob Storage."
- **In Refresh all.** After its writes, **Refresh all** shows **Uploading the saved feeds to Blob Storage…** and uploads every saved feed's files the same way, retired feeds' empty files included. Each row's result adds **Uploaded**, **Already uploaded**, **Upload failed** or **Upload stopped**; hold the pointer over it to see why. See [Refresh all](Keeping-feeds-current#refresh-all).
- A file is uploaded when it has changed since its last upload, or that upload is more than a day old. So an upload that failed is tried again at the next write or **Refresh all**, and a file deleted from the container comes back.
- Only feed files are uploaded, under the same names as in the export folder: `fortigate/AS64500_ipv4.txt` in the export folder becomes the blob `fortigate/AS64500_ipv4.txt` in the container. The ASN report is never uploaded.
- When an upload fails, the line says why, and says "It's tried again at the next write or Refresh all." when it clears by itself. Otherwise it says what to do, such as setting a new upload link or pressing **Test** on the **Publishing** tab of Settings.
- Closing the app while an upload runs asks first (**Stop the Blob Storage work?**). **Stop and close** stops it: a file whose upload didn't finish is uploaded again the next time its feed is written or refreshed.

## Copying the links for a firewall

**Copy links**, on each row of **Saved feeds**, puts the links to that feed's FortiGate files on the clipboard, one per line: the read link's container, the file's path and the read link's SAS. It is the only place the app shows those links, and it refuses the upload link. The line under the list says how many it copied, for example "Copied 2 links for AS64500", with a caution when:

- a link is longer than the 511 characters a FortiGate accepts;
- no upload link is saved, or the upload link hasn't passed a test, so nothing is uploaded yet;
- the read link is for another container than the upload link's;
- a file hasn't been uploaded to that container yet.

It copies nothing when no read link is saved, the read link can't be used or is the upload link, the two can't be told apart until **Test** runs, or the feed has no FortiGate file.

Paste each link into a FortiGate external connector in its web interface, because its command line drops a pasted question mark (see [Using a feed on a FortiGate](Using-a-feed-on-a-FortiGate)). For ModSecurity, see [Using a list with ModSecurity](Using-a-list-with-ModSecurity).

## Retiring before you remove a feed

Retire a feed before you remove it. **Retire feed** empties its files and uploads the empty files, so a firewall that reads them matches nothing. **Remove** leaves its files in the container, as it leaves them in the export folder, and a firewall keeps using the last list it fetched. See [Retire feed and Remove](Keeping-feeds-current#retire-feed-and-remove).
