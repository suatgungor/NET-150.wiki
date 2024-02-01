What is the message sent in the ARP Request?  What is the message sent in the ARP Reply?
 the message sent is "who has" and the message reply is "is at"

Deliverable 6.  This is important.  What do you see in the ARP request and reply? Can you discern the MAC address for the google DNS server or not?  Can you explain what happened?
The reply for the arp request is shown as a mac address. I can't see the mac address since it is filled with a bunch of ff.ff.ff.ff It is hiding the mac address for security purposes.

Clear the arp cache command “arp -d” if arp -d does not work try: ip -s -s neigh flush all