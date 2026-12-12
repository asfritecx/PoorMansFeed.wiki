FortiOS loads an IP address threat feed (called an external feed from FortiOS 8.0) from a web server, so the feed files need to be served over HTTP or HTTPS from somewhere the FortiGate can reach. The app writes the files; it does not serve them, but it can upload them to an Azure Blob Storage container the FortiGate reads from.

1. Write the feed, then publish the file from the `fortigate/` folder on your web server, or let the app upload it to a private Blob Storage container (see [Publishing to Azure Blob Storage](Publishing-to-Azure-Blob-Storage)). Because the file name stays the same, rewriting the feed and copying it again, or the app's next upload, updates what the FortiGate loads, at its next refresh.
2. Add the feed in **Security Fabric > External Connectors > Create New > IP Address**, or in the CLI:

   ```
   config system external-resource
       edit "AWS_EC2_cn-north-1_ipv4"
           set type address
           set resource "https://feeds.example.com/fortigate/AWS_EC2_cn-north-1_ipv4.txt"
           set refresh-rate 60
       next
   end
   ```

   `refresh-rate` is in minutes (1 to 43200, default 5). Edit the connector and choose **View Entries** to check what it loaded.

   For a feed in Blob Storage, **Copy links** on **Saved feeds** copies the link to each of the feed's FortiGate files, with the read link's SAS. Paste a link in the FortiGate's web interface, not its command line, which drops a pasted question mark. A FortiGate accepts a link of at most 511 characters, and the app cautions when one is longer.
3. Use the feed as the source or destination of a firewall policy, or of a local-in policy, with the action set to deny.

A feed can hold IPv4 and IPv6 in one file, so the unsplit ASN feed works as one connector. FortiOS reads at most 10 MB or 131,072 entries per feed, whichever comes first, and leaves out anything beyond that. From FortiOS 7.4.4, every IP address feed on a FortiGate shares one pool of entries (300,000 on entry-level models), so two full AbuseIPDB files, 262,144 addresses, take most of it. See Fortinet's [IP address external feed](https://docs.fortinet.com/document/fortigate/8.0.0/administration-guide/891236/ip-address-external-feed) guide for the details for your version.
