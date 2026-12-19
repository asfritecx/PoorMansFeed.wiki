ModSecurity v3 with nginx and ModSecurity v2.9 with Apache read a list through the `@ipMatchFromFile` operator, from a folder on the web server or from an https link. The app writes the lists and the rules that load them; you put both on the server.

1. On the **Feeds** tab of Settings, under **Write feed**, tick **ModSecurity IP lists, in the modsecurity folder**. Its options show under it.
2. In **Where your server reads the lists**, enter the folder on the web server that will hold the lists, starting with `/` (such as `/etc/modsecurity/lists`), or a link starting with `https://`. ModSecurity v2 refuses `http://`, and a Windows folder can't be used. A link may carry a read-only SAS for one Azure Blob Storage container or directory (`sp=r` or `rl`, `sr=c` or `d`), with its expiry (`se`) in the link. The note under the box says why a location can't be used, and warns from 14 days before the SAS expires.
3. Choose the **Rule action**: **Log only** (the default), **Deny with status 403** or **Close with no reply (444)**. Set the **First rule id for new lists** (10,000 by default, up to 99,999), then choose **Save**.
4. Write the feed, then choose **ModSecurity rules…** beside the results. It opens a dialog with one rule per list, and **Copy** puts them on the clipboard. You can try another location or action there; nothing in the dialog is saved.

   ![The ModSecurity rules dialog with two example lists, rule ids 10000 and 10001, the location, action and rules](images/modsecurity-rules.png)

5. Copy the lists from the `modsecurity/` folder to the folder on the server, or publish them at the link. If the app [uploads your feeds to Azure Blob Storage](Publishing-to-Azure-Blob-Storage), the lists are already there. The location is then the read link with `/modsecurity` after the container's name: `https://<account>.blob.core.windows.net/<container>/modsecurity?` followed by its SAS. The link itself must carry its rights and expiry, not only a stored access policy.
6. Put the rules in a file and load it once, with `modsecurity_rules_file` on nginx or `Include` on Apache. Never paste them inline into the server configuration: the quotes in each rule end nginx's `modsecurity_rules '...'` string.
7. Reload the server: `nginx -s reload`, or `apachectl graceful` on Apache. It reads the lists only when it starts or reloads, so reload it after each write. If a list fails to load, the reload is refused and the old lists stay in use.

A rule that denies looks like this (with **Log only**, `deny,status:403` is `pass`, and with **Close with no reply (444)** it is `drop,status:444`):

```
SecRule REMOTE_ADDR "@ipMatchFromFile /etc/modsecurity/lists/AS64500_ipv4.txt" "id:10000,phase:1,deny,status:403,log,t:none,msg:'PoorMansFeed (AS64500_ipv4.txt)'"
```

Things to know:

- **Rule ids.** Each list keeps the rule id it was first given, and a new list takes the next id above every one kept. When you copy the rules again, replace a list's earlier rule rather than adding a second one: ModSecurity won't load two rules with the same id, nor one rules file included twice in nginx. Leave the OWASP CRS ranges alone.
- **After Start fresh,** the app no longer knows the ids it gave, so raise **First rule id for new lists** above every rule id already in your server's configuration.
- **An https link** ties the server's start to that host and to the SAS expiry: if the list can't be fetched, the server won't start, and a reload is refused. The whole link, SAS included, ends up in the server's configuration and can appear in its logs, so never use the SAS that publishes the lists.
- **Behind a reverse proxy, load balancer or CDN,** ModSecurity sees the proxy's address, so the rules match nothing until the web server takes the visitor's address from the proxy's header. Use `mod_remoteip` on Apache, or the realip module (`set_real_ip_from` and `real_ip_header` in the `http` or `server` block) on nginx, and trust only your proxy's addresses.
- **On nginx, keep the two lines** `listen 80;` and `listen [::]:80;`. With a single `listen [::]:80 ipv6only=off;` instead, ModSecurity v3 sees every IPv4 visitor as `::ffff:a.b.c.d`, and the IPv4 lists match nothing.
- **Where matches are logged.** On nginx, a log-only match goes to the `error_log` at `info`, so an `error_log` at `notice` or above hides it; the audit log has it too while `SecAuditEngine` is `On`. On Apache every match is logged at `error`.
- **When a list fails to load,** ModSecurity v3 names only the rules file and line: the rule on that line names the list.
- **Close with no reply (444)** sends nothing back. nginx logs the request as 444; Apache logs it as 403, and its error log says the connection was closed. Behind a proxy, it is the proxy's connection that closes: the proxy answers the visitor with its own error, and may first try another server.
- **Don't edit the lists by hand.** One line ModSecurity can't read can fail the whole list, and by default a server won't start with a list that fails.
- **The AbuseIPDB list** holds at most 131,072 addresses a family, as its FortiGate twin does.

**How to use PoorMansFeed**, the help button at the top of the window, has these notes too.
