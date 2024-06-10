You can read more about [AMPRNet](https://en.wikipedia.org/wiki/AMPRNet), however essentially it is IP addresses comprised of 44.0.0.0/9 and 44.128.0.0/10 which can be used by any licensed HAM operator.<br/><br/>

### 44.0.0.0/9
Network range		- 44.0.0.0 - 44.127.255.255<br/>
Usable range		- 44.0.0.1 - 44.127.255.254<br/>
Addresses in network	- 8388608<br/><br/>

### 44.128.0.0/10
Network range		- 44.128.0.0 - 44.191.255.255<br/>
Usable range		- 44.128.0.1 - 44.191.255.254<br/>
Addresses in network	- 4194304<br/><br/>

### Getting Started<br/>
1) First you have to sign up for [LoTW account/certificate](https://lotw.arrl.org/lotw-help/certreq/?lang=en).<br/><br/>

2) Sign up to for the [44Net Groups.io](https://ardc.groups.io/g/main).<br/><br/>

3) Visit [ARDC portal](https://portal.ampr.org/), and register. At this point, you'll have to start completing the [LoT](https://portal.ampr.org/lot/list) (Level of Trust). When you first register, both your IPv4 and IPv6 limits are set to zero, meaning you cannot request any address space. Once you verify your call sign, the limit is raised to /25 (126 usable host addresses) for IPv4 and /64 (18,446,744,073,709,551,616 usable host addresses) for IPv6. Anything above a /25 is considered on a case by case basis, you are free to request any size of address space, the person handling your request will discuss this with you. You'll have to verify your address with a utility bill, passport, driver's license, etc if you want anything larger than a /25 (126 usable addresses). If you'd like a BGP announcement, the minimum you can get is a /24. If you don't know how CIDR works, [read up on it](https://www.digitalocean.com/community/tutorials/understanding-ip-addresses-subnets-and-cidr-notation-for-networking).<br/><br/>

Be patient, the verification is not the fastest as there are only a few people working the ticketing system and verifying.<br/><br/>

[BGP Services](https://bgp.services/) has a list of providers which can help you decide who you'd like to advertise your addresses to. The 44Net Wiki mentions VULTR a lot, however I do not use them for this purpose.<br/><br/>

Last Updated: Jun 09, 2024


