## Command
Full command
```shell
$ gekko sense [Remark] -p [SSH Password]
```
Alias
```shell
$ gekko ss [Remark] -p [SSH Password]
```
If `-p [SSH Password]` is not specified, you need to provide it later.  
If you use SSH key as the authentication method, there's no need to add `-p [SSH Password]`
## Output
Gekko will show all the changes will be taken when syncing. Also, Gekko will show the total size needed to upload.
```
+ /root/upload/a.txt
* /root/upload/b.txt

1.750 MB need to upload
```
`+` represents a file to be uploaded,  
`*` represents a file to be replaced.