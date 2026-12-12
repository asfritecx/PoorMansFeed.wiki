ModSecurity v3 with nginx and ModSecurity v2.9 with Apache read a list through the `@ipMatchFromFile` operator, from a folder on the web server or from an https link. The app writes the lists and gives you the rules that load them; it doesn't copy the lists to the server or change the server's configuration.

1. On the **Feeds** tab of Settings, under **Write feed**, tick **ModSecurity IP lists, in the modsecurity folder**. The ModSecurity options show under it while it is ticked.
2. In **Where your server reads the lists**, enter the folder on the web server that will hold the lists, starting with `/` (such as `/etc/modsecurity/lists`), or a link starting with `https://`. A link may carry a read-only SAS for one Azure Blob Storage container or directory (`sp=r` or `rl`, `sr=c` or `d`), with its expiry (`se`) in the link. The note under the box says why a location can't be used, or when the link's SAS expires, and warns from 14 days before it does; hold the pointer over the note to read all of it.
3. Choose the **Rule action**, **Log only** (the default), **Deny with status 403** or **Close with no reply (444)**, and the **First rule id for new lists** (10,000 by default, up to 99,999), then choose **Save** at the foot of the page.
4. Write the feed. Once a write has made ModSecurity lists, **ModSecurity rules…** shows beside the results: on **IPInfo Lookup** after **Export**, and on the cloud pages and **AbuseIPDB Blacklist** after **Write feed**. It opens a dialog with one rule per list, built from the saved location and action, and **Copy** puts them on the clipboard. You can try another location or action in the dialog; nothing there is saved.

   ![The ModSecurity rules dialog with two example lists, rule ids 10000 and 10001, the location, action and rules](images/modsecurity-rules.png)

5. Copy the lists from the `modsecurity/` folder to that folder on the server, or publish them at the link. If the app uploads your feeds to Azure Blob Storage (see [Publishing to Azure Blob Storage](Publishing-to-Azure-Blob-Storage)), the lists are already there, as `modsecurity/` files in the container: use the read link with `/modsecurity` after the container's name as the location, `https://<account>.blob.core.windows.net/<container>/modsecurity?` followed by the read link's SAS. That location must carry its rights and expiry in the link itself, not only in a stored access policy.
6. Put the rules in a file and load it once, with `modsecurity_rules_file` on nginx or `Include` on Apache. Never paste them inline into the server configuration: each rule's message is quoted, and inside nginx's `modsecurity_rules '...'` the quote ends the string.
7. Reload the server: `nginx -s reload`, or `apachectl graceful` on Apache. The server reads the lists only when it starts and when it reloads, so reload it after each write. A reload that a list fails is refused, and the old lists stay in use.

A rule that denies looks like this (with **Log only**, `deny,status:403` is `pass`, and with **Close with no reply (444)** it is `drop,status:444`):

```
SecRule REMOTE_ADDR "@ipMatchFromFile /etc/modsecurity/lists/AS64500_ipv4.txt" "id:10000,phase:1,deny,status:403,log,t:none,msg:'PoorMansFeed (AS64500_ipv4.txt)'"
```

Things to know:

- **Rule ids.** Each list keeps the rule id it was first given, and a new list takes the next id above every one kept. When you copy the rules again, replace a list's earlier rule rather than adding a second one: ModSecurity won't load two rules with the same id, and including one rules file twice in nginx repeats every id. Leave the OWASP CRS ranges alone.
- **After Start fresh,** the app no longer knows the ids it gave, so raise **First rule id for new lists** above every rule id already in your server's configuration.
- **An https link** ties the server's start to that host and to the SAS expiry: if the list can't be fetched, the server won't start, and a reload is refused, keeping the lists it had. The whole link, SAS included, ends up in the server's configuration and can appear in its logs, so use a read-only SAS, never the one that publishes the lists. ModSecurity v2 refuses `http://`. A Windows folder can't be used as the location.
- **Behind a reverse proxy, load balancer or CDN,** ModSecurity sees the proxy's address, not the visitor's, so the rules match nothing until the web server takes the visitor's address from the proxy's header: `mod_remoteip` on Apache, or the realip module (`set_real_ip_from` and `real_ip_header` in the `http` or `server` block) on nginx, trusting only your proxy's addresses.
- **On nginx, keep the two lines** `listen 80;` and `listen [::]:80;`. With a single `listen [::]:80 ipv6only=off;` instead, ModSecurity v3 sees every IPv4 visitor as `::ffff:a.b.c.d`, and the IPv4 lists match nothing.
- **Where matches are logged.** On nginx, ModSecurity writes a log-only match to the `error_log` at `info`, so an `error_log` at `notice` or above hides it; the audit log has it too while `SecAuditEngine` is `On`. On Apache it writes log-only, deny and close matches at `error`. When a list fails to load, ModSecurity v3 names only the rules file and line: the rule on that line names the list.
- **Close with no reply (444)** sends nothing back, so the server spends no response on a listed address. nginx logs the request as 444; Apache logs it as 403, and its error log says the connection was closed. Behind a reverse proxy, load balancer or CDN, it is the proxy's connection that closes: the proxy answers the visitor with its own error, and may first try another server.
- **Don't edit the lists by hand.** One line ModSecurity can't read can fail the whole list, and by default a server won't start with a list that fails.
- The AbuseIPDB list keeps FortiOS's cap of 131,072 addresses a family, as its FortiGate twin does.

The help button in the bar at the top of the window (**How to use PoorMansFeed**) has these notes too, and the rules dialog repeats the ones about the rules.
