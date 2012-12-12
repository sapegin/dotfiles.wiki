## Reload .inputrc

```
bind -f ~/.inputrc
```

## Fix blurred icons

```
qlmanage -r cache && sudo find /private/var/folders -name "thumbnails.data" -delete
```
