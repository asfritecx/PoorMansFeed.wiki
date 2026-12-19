The app can upload the feeds you write to a private container in Azure Blob Storage, for your firewalls to fetch from there. Set it up under **Blob Storage**, on the **Publishing** tab of Settings. Nothing is uploaded until you save an upload link and a test finds the container private.

## What you need

- An Azure storage account that allows Shared Key access, because the links are signed with the account's key.
- A private container in that account. Use an account with blob versioning and blob soft delete turned off, or prune old versions with a lifecycle rule: otherwise every upload keeps a copy of the old file.
- Two links to the container, each with a shared access signature (SAS), which you make in Azure:
  - an **upload link**, for the whole container (`sr=c`), that can create and write but not read or list (`sp=cw`). Add delete (`sp=cwd`) if **Remove** should also delete a retired feed's files from the container.
  - a **read link**, for the same container, that can read, or read and list (`sp=r` or `sp=rl`). Your firewalls fetch the feeds with it. Anyone who has it can read every file in the container, so give it only to your firewalls.

Both are https links to `https://<account>.blob.core.windows.net/<container>`, with the SAS after the `?`. Each carries its expiry (`se`), unless a stored access policy holds it.

Making each link from its own stored access policy lets you revoke it without changing the account's keys. But the app can't see the rights or expiry a policy holds, so check them yourself. **Test** checks that the upload link can upload and cautions when it can read; nothing checks the read link's rights or either policy's expiry.

## Setting the upload link

![The Publishing tab of Settings with an upload link saved, the bar saying Container private, found private on an example date, and no read link saved](images/settings-blob-storage.png)

1. Open **Settings**, choose the **Publishing** tab and, under **Blob Storage**, choose **Set link…**.
2. Paste the upload link and choose **Save link**. It replaces any saved one and takes effect at once. It is kept in your operating system's key store and never shown again.
3. The container is then tested. The bar in the **Blob Storage** card says how both went, or why the link couldn't be saved.

From 14 days before the upload link expires, each upload's result gives the date. Once it has expired, nothing is uploaded until you set a new one.

**Remove link** removes the upload link from this computer and stops the uploads. The files in the container and the read link are kept.

## Testing the container

Saving the upload link runs a test. Press **Test** again whenever you change the container's access. It uploads a small file, `poormansfeed-test.txt`, and checks that the container can't be read without a link. The bar shows what it found:

- **Container private**: feeds are uploaded. The bar adds a caution when the upload link can also read, or expires within 14 days.
- **Container public**: nothing is uploaded. Make the container private in Azure, then press **Test** again.
- **Couldn't check access**: nothing is uploaded yet. Press **Test** again.
- **Test failed**: the bar says why.
- **Not tested**: nothing is uploaded until a test finds the container private.

AbuseIPDB's terms don't allow its data to be republished, so the app checks again after each upload of the AbuseIPDB feed. If a file there can be read without a link, the AbuseIPDB feed is emptied there, and every upload to the container stops until a test finds it private again. If the card says a container still has AbuseIPDB feeds to empty, they may still be readable: set that container's upload link again, and the test empties them.

## Saving the read link

Under **Blob Storage read link**, in the same card, choose **Set read link…**, paste the link and choose **Save link**. It is saved at once, in the settings file. To remove it, clear the box and save.

- The note under the read link says when it expires, and warns from 14 days before. Once it expires, the firewalls can't fetch the feeds.
- The upload link is refused as a read link. If a stored access policy holds the read link's rights and an upload link is saved, press **Test** first, so the app can tell the two apart.

## When feeds are uploaded

- **After a write.** **Write feed**, **Export** (while it writes feeds) and **Retire feed** upload the files they wrote.
- **In Refresh all.** Every saved feed's files are uploaded after the writes, retired feeds' empty files included. See [Refresh all](Keeping-feeds-current#refresh-all).
- **Which files.** A file is uploaded when it has changed since its last upload, or that upload is more than a day old. So a file deleted from the container comes back.
- **Their names.** Files keep their names and folders: `fortigate/AS64500_ipv4.txt` in the export folder becomes the blob `fortigate/AS64500_ipv4.txt`. The ASN report is never uploaded.
- **When an upload fails.** The result line says why, and whether it is tried again at the next write or **Refresh all** or needs you to do something first.
- **Closing the app.** Closing while an upload runs asks first. A file whose upload is stopped goes up the next time its feed is written or refreshed; a removed feed's file whose delete is stopped stays in the container.

## Copying the links for a firewall

1. On **Saved feeds**, choose **Copy links** on the feed's row. It lists the feed's FortiGate files.
2. Choose **Copy** beside a file. Its whole link, with the read link's SAS, goes on the clipboard: one link for one FortiGate external connector.
3. Paste it in the FortiGate's web interface, not its command line, which drops a pasted question mark (see [Using a feed on a FortiGate](Using-a-feed-on-a-FortiGate)).

The list adds a caution when:

- a link is longer than the 511 characters a FortiGate accepts;
- no upload link is saved, or it hasn't passed a test, so nothing is uploaded yet;
- the read link is for another container than the upload link's;
- a file hasn't been uploaded to that container yet.

Copy links needs a saved read link that still works. For ModSecurity, see [Using a list with ModSecurity](Using-a-list-with-ModSecurity).

## Retiring before you remove a feed

A firewall keeps the last list it fetched, even once the file is gone. So take a feed out of use in this order:

1. Choose **Retire feed**. It empties the feed's files and uploads the empty files, so a firewall that reads them matches nothing.
2. Take out any ModSecurity rule that reads one of its lists: a missing list stops the web server's next reload.
3. Wait until your firewalls have fetched the empty files.
4. Choose **Remove**. When the upload link can delete, this deletes the feed's empty files from the container, the FortiGate and ModSecurity copies alike. The files on this computer stay (see [Retire feed and Remove](Keeping-feeds-current#retire-feed-and-remove)).

- **What gets deleted.** Only a file the app can show to be empty in the container. Any other file stays, and the line under the list says so.
- **After a new upload link.** Once you use **Set link…** again, no file can be shown to be empty until **Refresh all** has uploaded the feed's files again, so run one before you remove the feed.
- **A live feed.** Removing a feed you haven't retired leaves its files in the container, and firewalls go on using the last list.
- **Files left behind.** Delete them in the Azure portal, or in Azure Storage Explorer with a link that can delete. A file kept by a lease, a legal hold or an immutability policy can't be deleted until that is lifted.
- **Before you delete one by hand.** Open it first. If it still lists addresses, take it out of every firewall and ModSecurity rule that reads it: a firewall that fetched it keeps blocking them after the delete.
