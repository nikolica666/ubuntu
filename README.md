# Sigurnosna kopija glazbene kolekcije (Linux)

Cilj: kopirati cijelu glazbenu kolekciju na eksterni disk, bez brisanja ili mijenjanja originala na računalu. Kopija zadržava strukturu foldera, albume, omote, MP3 tagove i ostale obične datoteke.

## Diskovi

| | Glazbeni disk (izvor) | Eksterni disk (odredište) |
|---|---|---|
| Oznaka | Music | MyDrive |
| Kapacitet | 649,5 GB | 4,5 TB |
| Datotečni sustav | ext4 | exFAT |
| Putanja | `/home/Music` | `/media/nikola/MyDrive` |

Kopija glazbe bit će spremljena u folder `/media/nikola/MyDrive/Music/`.

Upute pretpostavljaju da se cijela kolekcija nalazi unutar `/home/Music/`.

## 1. Priključi eksterni disk i provjeri slobodan prostor

U terminalu pokreni:

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINTS
df -h /home/Music /media/nikola/MyDrive
```

U stupcu `Avail` provjeri ima li na eksternom disku dovoljno slobodnog prostora. Veličinu kolekcije možeš provjeriti ovako:

```bash
du -sh /home/Music
```

## 2. Pokreni sigurnosno kopiranje

```bash
if mountpoint -q /home/Music && mountpoint -q /media/nikola/MyDrive; then
    rsync -rtvh --modify-window=1 --info=progress2 --stats \
        --exclude='/lost+found/' \
        /home/Music/ /media/nikola/MyDrive/Music/
else
    echo "Greška: glazbeni ili eksterni disk nije montiran."
fi
```

Naredba:

- kopira sve obične datoteke, uključujući glazbu, omote i ostale prateće datoteke;
- zadržava strukturu foldera i vremena izmjene datoteka;
- prikazuje napredak, brzinu prijenosa i završnu statistiku;
- koristi opcije prilagođene exFAT disku;
- preskače sistemski folder `lost+found`;
- ne mijenja niti briše originale;
- ne briše datoteke s eksternog diska koje više ne postoje na računalu.

Ako terminal ispiše grešku, nemoj smatrati kopiranje dovršenim. Nakon rješavanja problema možeš ponovno pokrenuti istu naredbu.

## 3. Provjeri sadržaj kopije

Po završetku kopiranja pokreni provjeru kontrolnih zbrojeva. Za velike kolekcije može potrajati jer se čita sadržaj datoteka na oba diska.

```bash
if mountpoint -q /home/Music && mountpoint -q /media/nikola/MyDrive; then
    rsync -rcn --itemize-changes --exclude='/lost+found/' \
        /home/Music/ /media/nikola/MyDrive/Music/
else
    echo "Greška: glazbeni ili eksterni disk nije montiran."
fi
```

Opcija `-n` znači da je ovo samo provjera (dry run): datoteke se ne mijenjaju. Ako nema ispisa razlika ni grešaka, provjerene obične datoteke iz izvora imaju odgovarajuće kopije na eksternom disku.

Ako se pojave razlike, ponovno pokreni kopiranje iz drugog koraka. Ako se neka razlika i dalje pojavljuje, provjeri je prije uklanjanja diska.

## 4. Buduća ažuriranja

Za svaki sljedeći backup priključi disk i ponovi naredbu iz drugog koraka. Rsync obično kopira samo nove i izmijenjene datoteke, pa su sljedeća kopiranja brža. Nakon kopiranja po želji ponovi provjeru iz trećeg koraka.

Izbaci (Eject / Safely Remove) eksterni disk kroz upravitelj datoteka prije fizičkog odspajanja.

## Važne napomene

- Nemoj dodavati opciju `--delete` ako želiš da se datoteke slučajno obrisane na računalu sačuvaju na eksternom disku.
- Ovaj backup nije sustav verzioniranja: izmijenjena datoteka na računalu pri sljedećem kopiranju može zamijeniti prethodnu kopiju na eksternom disku.
- exFAT ne podržava Linuxova vlasništva, dozvole i simboličke poveznice kao ext4. MP3 tagovi i sadržaj običnih datoteka ostaju sačuvani. Ako rsync prijavi preskočene datoteke ili nepodržane nazive, potrebno ih je posebno provjeriti.
- Nema potrebe formatirati disk niti koristiti `sudo` ako imaš normalne dozvole za čitanje i pisanje.
