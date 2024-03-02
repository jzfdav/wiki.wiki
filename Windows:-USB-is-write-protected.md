If you've written a Linux OS image to your USB drive, Windows may not be able to open / format it.
You can use the command as Administrator to format the disk. 

https://www.wikihow.com/Format-a-USB-Using-Cmd

```
diskpart
```

```
list disk
```

```
select disk 1
```

```
clean
```

```
create partition primary
```

```
format fs=ntfs
```


```
exit
```