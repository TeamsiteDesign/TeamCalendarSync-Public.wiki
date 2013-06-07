## Setup DNS
You'll need to configure your DNS for autodiscover to work.

There is an extensive guide provided by Microsoft with hosting specific instructions:
[Create DNS records for Office 365](http://office.microsoft.com/client/15/help/home?Shownav=true&lcid=1033&ns=O365ENTADMIN&ver=15&services=EXCHANGE_S_STANDARD&HelpID=O365E_DomainsDNSSettings_CreateDNSRecords)

## Setup Webmail pointer
In additional to the DNS setup above, you may want webmail.yourdomain.com to point to the Office 365 login.

1. Create a new CNAME record.
2. Point the host "webmail" to "mail.office365.com".