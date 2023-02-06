The Capital One data breach is widely considered the largest of all time. Over 100,000 people's personal information was compromised.

This attack was made possible by a firewall misconfiguration and user permissions more permissive than recommended.  The perpetrator used TOR and made several connection attempts.  This information and thus attack took place on an AWS S3 virtual server.

Once connection was made, it took merely 3 commands to download the overall 700 folders of data. Several months after the compromise, Capital One was notified by a third-party of the incident.  The attacker proudly posted the information on his own Github account.  Interesting to note that while this is known as the "Capital One" breach, it was AWS' server that was compromised.

The attacker identified and exploited a misconfigured Web Application Firewall. That coupled with heightened IAM permissions and a Server-side Request Forgery(SSRF) yielded a weakened infrastructure, even though the AWS instance wasn't forward facing.


https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf