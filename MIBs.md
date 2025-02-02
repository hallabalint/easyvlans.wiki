# Interface controlling
The program has 3 type of controlling MIB
- Membership set
- Persist changes
- combined

Here is the avaiable MIBs
||Used Mib|Set Membership|Persist changes|
|:---|:----:|:----:|:---:|
|[[ciscoconfigcopy]]||❌|✅|
|[[ciscosbcopy]]||❌|✅|
|[[ciscovlanmembership]]||✅|❌|
|[[dlinkdgs1210]]||✅|✅|
|[[hpbasicconfig]]||❌|✅|
|[[oldciscosys]]||❌|✅|
|[[qbridge]]||✅|❌|
|[[tplink]]||✅|✅|

# Interface status

The program use the mib-2 (RFC 1213) MIB to get [[Interface Status]]