# Website health and security-header audit method

A checklist for auditing a website **you own or are authorised to test**.

1. **Availability:** HTTP status of every URL in the sitemap, real 404 on unknown pages, redirect chain.
2. **DNS:** name servers, records, CAA.
3. **TLS:** certificate validity and expiry date.
4. **Security headers:** HSTS, Content-Security-Policy, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy.
5. **Email:** SPF, DKIM, DMARC.
6. **Search:** robots.txt, sitemap, canonical and hreflang tags, indexing in Search Console.
7. **Report:** verdict, evidence, then actions ranked by priority.
