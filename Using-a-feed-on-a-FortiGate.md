FortiOS loads an IP address threat feed (called an external feed from FortiOS 8.0) over HTTP or HTTPS, from somewhere the FortiGate can reach. The app writes the files but doesn't serve them.

1. Write the feed, then put the file from the `fortigate/` folder on your web server, or let the app upload it (see [Publishing to Azure Blob Storage](Publishing-to-Azure-Blob-Storage)). The file name stays the same, so the FortiGate loads each new version at its next refresh.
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

   For a feed in Blob Storage, get each file's link with **Copy links** on **Saved feeds** and paste it in the web interface, not the CLI (see [Copying the links for a firewall](Publishing-to-Azure-Blob-Storage#copying-the-links-for-a-firewall)).
3. Use the feed as the source or destination of a firewall policy, or of a local-in policy, with the action set to deny.

One file can hold both IPv4 and IPv6, so an unsplit ASN feed needs only one connector.

FortiOS reads at most 10 MB or 131,072 entries per feed, whichever comes first, and leaves out the rest. From FortiOS 7.4.4, all IP address feeds on a FortiGate share one pool of entries (300,000 on entry-level models). Two full AbuseIPDB files, 262,144 addresses, take most of it. See Fortinet's [IP address external feed](https://docs.fortinet.com/document/fortigate/8.0.0/administration-guide/891236/ip-address-external-feed) guide for your version.
