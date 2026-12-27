#### https://www.netexec.wiki/

https://www.netexec.wiki/mssql-protocol/authentication#local-auth  

```
# this is domain account authentication
$ netexec mssql 10.129.242.173 -u scott -p 'Sm230#C5NatH'  

MSSQL       10.129.242.173  1433   DC01             [*] Windows 10 / Server 2019 Build 17763 (name:DC01) (domain:SIGNED.HTB)  
MSSQL       10.129.242.173  1433   DC01             [-] SIGNED.HTB\scott:Sm230#C5NatH (Login failed. The login is from an untrusted domain and cannot be used with Integrated authentication. Please try again with or without '--local-auth')  

# this is MSSQL specific account authentication
$ netexec mssql 10.129.242.173 -u scott -p 'Sm230#C5NatH' --local-auth  
# this only checks authentication. it does not actually give you DB shell. for that gotta use client such as impacket-mssqlclient or sqlcmd
```


