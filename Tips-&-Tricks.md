## Reload .inputrc

```
bind -f ~/.inputrc
```

## Fix blurred icons in Finder

```
qlmanage -r cache && sudo find /private/var/folders -name "thumbnails.data" -delete
```
