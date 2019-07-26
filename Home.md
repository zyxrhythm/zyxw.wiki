Welcome to the zyxw wiki!

Notable Updates made on the 4353.info branch:

07-24-19
Updated whois.conf file - changed .cam whois server to whois.nic.cam

07-24-19
Added and option for the special tool (dip.zyx)  to skip the 'authoritative name server check' ( that checks if the authoritative name servers under a domain resolves to an IP address and if they can reply to dig queries ) - by default the tool should check them which causes a lot of delay if one or all name servers does not resolve to an IP address of cannot respond to dig queries, the toll will still do the check unless the "Skip NS Check" radio button is ticked.

7-26-19
SSL check tool should be able to identify if the SSL certificate found is Self-Signed.