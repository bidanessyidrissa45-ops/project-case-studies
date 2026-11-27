# Passive OSINT method (lab)

> For authorised and educational use only. No target and no result is published here.

## Passive vs active
Passive reconnaissance queries information already collected by third parties. Sending probes to a target (for example a port scan) is **active** and needs written authorisation (in France, see Code pénal art. 323-1 and following).

## Sources and tools
| Step | Tool or source | MITRE ATT&CK |
|---|---|---|
| Search engines and websites | search operators | T1593 |
| Email addresses | theHarvester | T1589.002 |
| Registration and DNS data | WHOIS / RDAP | T1596.001 |
| Certificate transparency | crt.sh | T1596.003 |
| Scan databases | Shodan | T1596.005 |

## Typical defensive recommendations
- Do not expose internal tools directly to the Internet
- Keep test environments off the public network
- Configure SPF, DKIM and DMARC
- Monitor certificate transparency logs for forgotten subdomains
