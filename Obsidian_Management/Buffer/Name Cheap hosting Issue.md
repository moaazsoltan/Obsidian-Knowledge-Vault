---
tags: 
aliases: 22ac7639-e00a-4d15-bb23-07e49c4a0e2c
created: 2025-07-25 16:32:28
modified: 2025-07-25 16:32:28
visit-later: true
updated: 2025-11-24T21:41
---

According to my check, the domain deep-fuse.com is not configured to use the cPanel email service, and infact, the domain is not pointed to hosting.

Please change the nameservers of the domain to the Namecheap WebHostingDNS ones.

You need to access your Namecheap account > Domain List > click on the Manage button next to your domain > In the Nameservers section, select Namecheap Web Hosting DNS from the drop-down menu and click on the green checkmark to save the changes.

Here is a guide for your reference: https://www.namecheap.com/support/knowledgebase/article.aspx/767/10/how-to-change-dns-for-a-domain/


Show All

25 Jul 2025, 16:27

By changing the nameservers to our hosting nameservers, the DNS records for the domain including the mail service is already created in the cPanel >> zone editor menu.

Here is a guide for your future reference.
https://www.namecheap.com/support/knowledgebase/article.aspx/9256/29/how-to-edit-dns-zone-in-cpanel/

When switching from Namecheap BasicDNS to Web Hosting DNS nameservers, the DNS changes come into effect within one hour (24+ hours in rare cases).  https://www.namecheap.com/support/knowledgebase/article.aspx/9622/10/dns-propagation-explained/


Show All


The email routing for your domain is currently set to "Automatically Detect Configuration".

If you wish to use the cPanel email service, it should be set to "Local Mail Exchanger".    

Here is a guide for your reference: https://www.namecheap.com/support/knowledgebase/article.aspx/9258/29/how-to-change-mx-records-and-email-routing-in-cpanel/#routing