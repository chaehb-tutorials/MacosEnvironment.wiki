# Mount Volume
> Create Volume with APFS

> Sync data if necessary
```zsh
sudo rsync -avh {src} /Volumes/{Volume Name}[/{target directory}]
```

> `sudo vifs`
```ini
UUID={Volume UUID} /{mount point} apfs rw,noatime,auto,nobrowse,nosuid,owners
```

> `sudo vi /etc/synthetic.conf`
```ini
# caution : without start without /
{mount point}
```
