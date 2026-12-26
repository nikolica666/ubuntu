# Sigurnosna kopija glazbene kolekcije (Linux)

Cilj: kopirati cijelu aktualnu kolekciju na eksterni disk. Originali na računalu ostaju netaknuti. Postojeću staru kopiju na eksternom disku prvo preimenujemo, a brišemo je tek nakon uspješne provjere nove kopije.

## Diskovi

| | Glazbeni disk (izvor) | Eksterni disk (odredište) |
|---|---|---|
| Oznaka | Music | MyDrive |
| Kapacitet particije | 649,5 GB | 4,5 TB |
| Datotečni sustav | ext4 | exFAT |
| Putanja | `/home/Music` | `/media/nikola/MyDrive` |

Na eksternom disku dostupno je oko 3,3 TB, što je dovoljno za zadržavanje stare i kopiranje cijele nove kolekcije s glazbene particije. Folder `video` ne diramo.

Upute pretpostavljaju da se cijela aktualna glazbena kolekcija nalazi unutar `/home/Music/`.

## 1. Priključi eksterni disk i provjeri stanje

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINTS
df -h /home/Music /media/nikola/MyDrive
ls -lah /media/nikola/MyDrive/
```

Provjeri jesu li oba diska montirana na očekivanim putanjama i ima li dovoljno slobodnog prostora.

## 2. Preimenuj staru kolekciju (samo prvi put)

Stari folder `music` preimenujemo u `music-old`. Ova naredba ne briše niti ponovno kopira datoteke.

```bash
if mountpoint -q /media/nikola/MyDrive &&
   [ -d /media/nikola/MyDrive/music ] &&
   [ ! -e /media/nikola/MyDrive/music-old ]; then
    mv -T -- /media/nikola/MyDrive/music /media/nikola/MyDrive/music-old
else
    echo "Zaustavljeno: provjeri eksterni disk i postojeće foldere."
fi
```

Provjeri da je preimenovanje uspjelo i da vidiš `music-old` i `video`, ali da više nema `music`:

```bash
ls -lah /media/nikola/MyDrive/
```

Nastavi tek ako je stari folder uspješno preimenovan. Ovaj korak ne ponavljaj pri budućim backupima.

## 3. Kopiraj aktualnu kolekciju u novi folder music

```bash
if mountpoint -q /home/Music &&
   mountpoint -q /media/nikola/MyDrive &&
   [ -d /media/nikola/MyDrive/music-old ]; then
    rsync -rtvh --modify-window=1 --info=progress2 --stats \
        --exclude='/lost+found/' \
        /home/Music/ /media/nikola/MyDrive/music/
else
    echo "Zaustavljeno: provjeri jesu li diskovi montirani i postoji li music-old."
fi
```

Rsync će stvoriti folder `music`, kopirati glazbu, omote i ostale obične datoteke, sačuvati strukturu foldera, MP3 tagove i vremena izmjene te prikazati napredak. Ne mijenja originale niti sadržaj foldera `music-old` i `video`.

Ako kopiranje bude prekinuto, ponovi naredbu iz ovog koraka. Ne preimenuj ponovno stari folder.

## 4. Provjeri novu kopiju

```bash
if mountpoint -q /home/Music &&
   mountpoint -q /media/nikola/MyDrive &&
   [ -d /media/nikola/MyDrive/music ]; then
    rsync -rcn --itemize-changes --exclude='/lost+found/' \
        /home/Music/ /media/nikola/MyDrive/music/
else
    echo "Zaustavljeno: provjeri diskove i novi folder music."
fi
```

Opcija `-n` znači da je ovo samo provjera (dry run): datoteke se ne mijenjaju. Kontrolni zbrojevi provjeravaju sadržaj običnih datoteka. Za veliku kolekciju provjera može potrajati.

Ako nema ispisa razlika ni grešaka, provjerene obične datoteke iz izvora imaju odgovarajuće kopije na eksternom disku. Ako postoje razlike, riješi ih prije brisanja stare kopije.

## 5. Provjeri ima li u staroj kopiji nešto što želiš sačuvati

Moguće je da se na starom disku nalaze albumi ili datoteke koje više nisu na računalu. Sljedeća naredba samo ispisuje stavke iz stare kopije koje nemaju odgovarajuću putanju u novoj; ništa ne kopira i ništa ne briše.

```bash
if mountpoint -q /media/nikola/MyDrive &&
   [ -d /media/nikola/MyDrive/music-old ] &&
   [ -d /media/nikola/MyDrive/music ]; then
    rsync -rn --ignore-existing --itemize-changes \
        /media/nikola/MyDrive/music-old/ /media/nikola/MyDrive/music/
else
    echo "Zaustavljeno: provjeri obje kopije."
fi
```

Pregledaj ispis i zasebno sačuvaj ono što želiš zadržati. Ova provjera ne uspoređuje različite verzije datoteka koje imaju isto ime i putanju.

## 6. Obriši staru kopiju

**Tek nakon što je nova kopija provjerena i odlučiš da ti stara više nije potrebna**, u upravitelju datoteka obriši isključivo folder:

`/media/nikola/MyDrive/music-old`

Nemoj brisati `music` ni `video`. Brisanje stare kopije može biti trajno, pa prije potvrde provjeri naziv foldera.

## 7. Budući backupi

Za redovita ažuriranja samo koristi ovu naredbu, bez preimenovanja i brisanja:

```bash
if mountpoint -q /home/Music && mountpoint -q /media/nikola/MyDrive; then
    rsync -rtvh --modify-window=1 --info=progress2 --stats \
        --exclude='/lost+found/' \
        /home/Music/ /media/nikola/MyDrive/music/
else
    echo "Greška: glazbeni ili eksterni disk nije montiran."
fi
```

Rsync obično kopira samo nove i izmijenjene datoteke. Po želji ponovi provjeru iz četvrtog koraka. Nakon završetka sigurno izbaci (Eject / Safely Remove) eksterni disk prije odspajanja.

## Važne napomene

- Nemoj dodavati opciju `--delete` ako želiš da se datoteke slučajno obrisane na računalu sačuvaju na eksternom disku.
- Ovaj backup nije sustav verzioniranja: izmijenjena datoteka pri sljedećem kopiranju može zamijeniti prethodnu kopiju na eksternom disku.
- exFAT ne podržava Linuxova vlasništva, dozvole i simboličke poveznice kao ext4. MP3 tagovi i sadržaj običnih datoteka ostaju sačuvani. Ako rsync prijavi preskočene datoteke ili nepodržane nazive, potrebno ih je posebno provjeriti.
- Nema potrebe formatirati disk niti koristiti `sudo` ako imaš normalne dozvole za čitanje i pisanje.
