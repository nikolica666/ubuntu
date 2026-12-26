```bash
mountpoint -q /media/nikola/MyDrive && \
rsync -rtvh --modify-window=1 --info=progress2 --stats \
--exclude='/lost+found/' \
/home/Music/ /media/nikola/MyDrive/Music/
```
