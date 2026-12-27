#### https://github.com/fortra/impacket

```
$ mssqlclient.py scott:'Sm230#C5NatH'@DC01.signed.htb
```

```
# xp_cmdshell is a builtin stored procedure in MSSQL that lets you execute OS commands
SQL (scott  guest@master)> xp_cmdshell whoami
ERROR(DC01): Line 1: The EXECUTE permission was denied on the object 'xp_cmdshell', database 'mssqlsystemresource', schema 'sys'.
SQL (scott  guest@master)> enable_xp_cmdshell
....

# this is netexec command. enumeration allows one user to act as another user in MSSQL.
SQL (scott  guest@master)> enum_impersonate

# netexec command. Linked SQL servers allow to communicate with each other.
SQL (scott  guest@master)> enum_links

# directory enumeration
xp_dirtree
```
