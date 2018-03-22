## Command
Full command:
```shell
$ gekko run [Remark] -p [SSH Password] -f
```
Alias:
```shell
$ gekko rn [Remark] -p [SSH Password] -f
```
* If `-p [SSH Password]` is not specified, you need to provide it later.  
* If you use SSH key as the authentication method, there's no need to add `-p [SSH Password]`  
* `-f` is optional
## Parameters
`-f`: Full sync. Add `-f`, Gekko will remote all remote files then re-upload the local ones to the remote.