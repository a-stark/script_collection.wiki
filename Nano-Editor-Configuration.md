# Color highlight

The nano editor provides syntax highlighting for a few languages and scripts by itself. Check out 

```bash
/usr/share/nano/
```

Link them to your user's nano configuration file present at ~/.nanorc with something similiar to this line:

```bash
cd 
nano .nanorc
```
and add to the line

```
include /usr/share/nano/sh.nanorc
```

to enable `shell` highlighting. You can also write include `/usr/share/nano/*` to the `.nanorc` file to enable all languages to be highlighted if your nano version supports it.


Reference:

https://askubuntu.com/questions/90013/how-do-i-enable-syntax-highlighting-in-nano
