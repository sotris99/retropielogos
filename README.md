# retropielogos

Προσθέτει στη λίστα συστημάτων του **EmulationStation στο RetroPie** (themes **Carbon** και **Carbon 2021**) συστήματα που δεν έχει από μόνο του, όπως PS5, Xbox Series X, Commodore 128, Sega Model 2, Sinclair QL, Sharp MZ-700 και άλλα. Κάθε σύστημα μπαίνει με το **logo** του και το **περίγραμμα της κονσόλας ή του υπολογιστή**, στο ίδιο στυλ με τα συστήματα του ίδιου του theme.

![Το Sharp MZ-700 στο Carbon](docs/mz700-preview.png)

## Τι κάνει

Για κάθε σύστημα το script:

1. **Φτιάχνει theme** στο `/etc/emulationstation/themes/carbon/<σύστημα>/`:
   - logo στη λευκή λωρίδα της λίστας συστημάτων και ανοιχτόχρωμη εκδοχή του στη σκούρα κεφαλίδα της λίστας παιχνιδιών,
   - περίγραμμα πάνω από το logo (το Carbon το βάφει σκούρο κόκκινο) και μικρό πάνω δεξιά στη λίστα παιχνιδιών,
   - όπου δεν υπάρχει logo, το όνομα του συστήματος με τη γραμματοσειρά και το χρώμα του Carbon.
2. **Το βάζει και στο Carbon 2021**, αν το έχεις. Είναι το προεπιλεγμένο theme στις νεότερες εκδόσεις του RetroPie, και υποστηρίζονται και οι παραλλαγές του `carbon-2021-centered` και `carbon-2021-nometa`. Φτιάχνει φάκελο `/etc/emulationstation/themes/carbon-2021/<σύστημα>/`, που κρατά όλο το Carbon 2021 και αλλάζει μόνο το logo και το περίγραμμα:
   - logo στη λωρίδα της λίστας συστημάτων και ανοιχτόχρωμη εκδοχή του στη σκούρα κεφαλίδα της λίστας παιχνιδιών,
   - περίγραμμα πάνω από τη λωρίδα και στην κεφαλίδα, βαμμένο στο χρώμα του theme.
3. **Το προσθέτει στο `es_systems.cfg`** σε αλφαβητική σειρά, όπως κάνει και το RetroPie, και κρατά πρώτα αντίγραφο ασφαλείας:
   - αν το RetroPie έχει emulator για το σύστημα (π.χ. `zx81` → `lr-81`), η εγγραφή γίνεται **ακριβώς όπως θα την έκανε το RetroPie**, οπότε τα παιχνίδια παίζουν μόλις εγκαταστήσεις τον emulator,
   - αλλιώς το σύστημα ανοίγει αρχεία **`.sh`**, όπως τα Ports (π.χ. scripts για Remote Play, streaming κ.λπ.).
4. **Φτιάχνει τον φάκελο** `~/RetroPie/roms/<σύστημα>`.

Μπορείς να το ξανατρέξεις όσες φορές θέλεις. Τα συστήματα που υπάρχουν ήδη δεν τα ξαναπροσθέτει. Μόνο ανανεώνει το logo και το περίγραμμά τους.

## Απαιτήσεις

- RetroPie με EmulationStation και το theme **Carbon** ή το **Carbon 2021**. Το Carbon 2021 είναι το προεπιλεγμένο στις νεότερες εκδόσεις.
- Internet στο Pi: τα logo κατεβαίνουν από συγκεκριμένες, «κλειδωμένες» εκδόσεις αποθετηρίων στο GitHub.
- `curl`, `python3` και `xmlstarlet`, που υπάρχουν ήδη σε κάθε εγκατάσταση RetroPie.

## Εγκατάσταση και χρήση

Από SSH στο Pi, **ως `pi` και όχι με `sudo`**. Το script ζητά κωδικό μόνο όπου χρειάζεται:

```bash
wget https://raw.githubusercontent.com/sotris99/retropielogos/main/retropie-extra-systems.sh

# όλα τα συστήματα της προεπιλεγμένης λίστας
bash retropie-extra-systems.sh

# ή μόνο όσα γράψεις: οποιοδήποτε όνομα συστήματος του Batocera, και κεφαλαία ή μικρά
bash retropie-extra-systems.sh gamecom pv1000 supracan
```

Μετά κάνε restart το EmulationStation: **Start → Quit → Restart EmulationStation**.

> **Γιατί δεν φαίνεται ένα σύστημα;** Το EmulationStation δείχνει ένα σύστημα μόνο αν ο φάκελός του στο `~/RetroPie/roms/` έχει τουλάχιστον ένα αρχείο. Για τα συστήματα με `.sh` βάλε εκεί τα scripts που θέλεις να ανοίγουν. Για μια γρήγορη δοκιμή φτάνει κι ένα άδειο αρχείο: `touch ~/RetroPie/roms/ps4/test.sh`.

Στο τέλος το script δείχνει τι έκανε για κάθε σύστημα, ποια έμειναν χωρίς logo ή περίγραμμα και ποιο πακέτο του RetroPie χρειάζεται όπου υπάρχει emulator.

## Συστήματα της προεπιλεγμένης λίστας

| Όνομα | Σύστημα | Ανοίγει | Logo | Περίγραμμα |
|---|---|---|---|---|
| `amigacdtv` | Amiga CDTV | `.sh` | ✓ (Batocera) | ✓ |
| `apple2gs` | Apple IIGS | `.sh` | ✓ (Batocera) | ✓ |
| `arcadia` | Arcadia 2001 | emulator RetroPie: `lr-mess` | ✓ (Batocera) | ✓ |
| `arduboy` | Arduboy | `.sh` | ✓ (Batocera) | ✓ |
| `atarifalcon` | Atari Falcon | `.sh` | ✓ (δικό μας (από φωτογραφίες του σήματος)) | ✓ (του Atari ST, ίδιο κουτί) |
| `bennugd` | BennuGD | emulator RetroPie: `lr-bennugd` | ✓ (Batocera) | — |
| `c128` | Commodore 128 | `.sh` | ✓ (Batocera) | ✓ |
| `cdi` | CD-i | `.sh` | ✓ (Batocera) | ✓ |
| `dsi` | Nintendo DSi | `.sh` | ✓ (Wikimedia Commons) | ≈ DS |
| `easyrpg` | EasyRPG | `.sh` | ✓ (Batocera) | ✓ |
| `electron` | Electron | `.sh` | ✓ (Batocera) | ✓ |
| `flash` | Flash Player | `.sh` | ✓ (Batocera) | ✓ |
| `fm7` | Fujitsu FM-7 Series | emulator RetroPie: `xm7` | ✓ (Batocera) | ✓ |
| `fmtowns` | FM-TOWNS | `.sh` | ✓ (Batocera) | ✓ |
| `gamecom` | Game.com | `.sh` | ✓ (Batocera) | ✓ |
| `gta6` | Grand Theft Auto VI | `.sh` | ✓ (Dashboard Icons) | ≈ χειριστήριο PS4 |
| `j2me` | Java 2 MicroEdition | `.sh` | ✓ (Batocera) | ✓ |
| `lowresnx` | Lowres NX | `.sh` | ✓ (Batocera) | ✓ |
| `megaduck` | Mega Duck / Cougar Boy | `.sh` | ✓ (Batocera) | ✓ |
| `model2` | Sega Model 2 | `.sh` | ✓ (Batocera) | ✓ |
| `model3` | Sega Model 3 | `.sh` | ✓ (Batocera) | ✓ |
| `msx2` | MSX2 | `.sh` | ✓ (Batocera) | ✓ |
| `msxturbor` | MSX Turbo-R | `.sh` | ✓ (Batocera) | ✓ |
| `mz700` | Sharp MZ-700 | `.sh` | ✓ (δικό μας (από την οθόνη του MZ-700)) | ✓ (δικό μας) |
| `ngage` | N-Gage | `.sh` | ✓ (Batocera) | — |
| `openbor` | OpenBOR | `.sh` | ✓ (Batocera) | ✓ |
| `palm` | Palm OS | `.sh` | ✓ (Batocera) | — |
| `pc6001` | NEC PC-6001 | `.sh` | ✓ (Batocera) | — |
| `pet` | Commodore PET | `.sh` | ✓ (Batocera) | ✓ |
| `plus4` | Commodore Plus/4 | `.sh` | ✓ (Batocera) | ✓ |
| `ps4` | PlayStation 4 | `.sh` | ✓ (Simple Icons) | ✓ |
| `ps5` | PlayStation 5 | `.sh` | ✓ (Simple Icons) | ≈ χειριστήριο PS4 |
| `psvita` | PlayStation Vita | `.sh` | ✓ (Batocera) | ✓ (γεμάτη εικόνα) |
| `ql` | Sinclair QL | `.sh` | ✓ (δικό μας (από σκαναρίσματα)) | — |
| `scv` | Super Cassette Vision | `.sh` | ✓ (Batocera) | ✓ |
| `segapico` | Sega Pico | `.sh` | ✓ (Batocera) | — |
| `sgb` | Super Game Boy | `.sh` | ✓ (Batocera) | ✓ |
| `spectravideo` | Spectravideo SV-328 | `.sh` | ✓ (Batocera) | ✓ (γεμάτη εικόνα) |
| `sufami` | SuFami Turbo | `.sh` | ✓ (Batocera) | ✓ |
| `supervision` | Supervision | `.sh` | ✓ (Batocera) | ✓ |
| `switch2` | Nintendo Switch 2 | `.sh` | ✓ (Batocera) | ≈ Switch |
| `tic80` | TIC-80 | emulator RetroPie: `lr-tic80` | ✓ (Batocera) | ✓ |
| `uzebox` | Uzebox | `.sh` | ✓ (Batocera) | ✓ |
| `vic20` | Commodore VIC-20 | `.sh` | ✓ (Batocera) | ✓ |
| `vircon32` | Vircon32 | `.sh` | ✓ (Batocera) | — |
| `vmu` | Dreamcast VMU | `.sh` | ✓ (Batocera) | — |
| `vsmile` | V.Smile | `.sh` | ✓ (Batocera) | ✓ |
| `wasm4` | WASM-4 | `.sh` | ✓ (Batocera) | ✓ |
| `windows` | Windows | `.sh` | ✓ (Batocera) | ✓ |
| `x1` | Sharp X1 | emulator RetroPie: `lr-x1` | ✓ (Batocera) | ✓ |
| `xbox` | Xbox | `.sh` | ✓ (Batocera) | ✓ |
| `xbox360` | Xbox 360 | `.sh` | ✓ (Batocera) | ✓ |
| `xboxone` | Xbox One | `.sh` | ✓ (art-book-next) | ≈ χειριστήριο Xbox 360 |
| `xboxseriesx` | Xbox Series X | `.sh` | ✓ (ReskinPS5 (σήμα X|S)) | ≈ χειριστήριο Xbox 360 |
| `zx81` | ZX81 | emulator RetroPie: `lr-81` | ✓ (Batocera) | ✓ |

**≈** σημαίνει ότι δεν υπάρχει σχέδιο για τη συγκεκριμένη συσκευή και μπαίνει το πιο κοντινό της ίδιας οικογένειας.
**Γεμάτη εικόνα** σημαίνει ότι η πηγή έχει μόνο σχέδιο γεμάτο χρώμα και όχι σε γραμμές.

Τα συστήματα με emulator του RetroPie εγκαθίστανται από **RetroPie-Setup → Manage packages**:

| Σύστημα | Πακέτο |
|---|---|
| Sinclair ZX81 | `lr-81` |
| Arcadia 2001 | `lr-mess` |
| BennuGD | `lr-bennugd` |
| Fujitsu FM-7 | `xm7` |
| TIC-80 | `lr-tic80` |
| Sharp X1 | `lr-x1` |

## Πώς προσθέτω κι άλλο σύστημα

- **Σύστημα του Batocera:** δώσ' το απλώς στην εντολή, π.χ. `bash retropie-extra-systems.sh pv1000`. Το logo, το περίγραμμα και το πλήρες όνομα έρχονται αυτόματα από το Carbon και τη λίστα συστημάτων του Batocera.
- **Μόνιμα στην προεπιλογή:** πρόσθεσέ το στη μεταβλητή `DEFAULT` στην αρχή του script.
- **Διαφορετικό όνομα, logo ή περίγραμμα:** πρόσθεσε μια γραμμή στον πίνακα `SPECIAL` με τη μορφή `όνομα|πλήρες όνομα|είδος logo|χρώμα|πηγή logo|περίγραμμα`. Για παράδειγμα, το `segapico` παίρνει το logo `pico` του Batocera και το `vic20` το περίγραμμα `c20.svg`. Τα είδη logo εξηγούνται σε σχόλια μέσα στο script.

## Τι αλλάζει στο σύστημα και πώς το αναιρείς

| Τι | Πού | Αναίρεση |
|---|---|---|
| Themes | `/etc/emulationstation/themes/carbon/<σύστημα>/` | `sudo rm -r /etc/emulationstation/themes/carbon/<σύστημα>` |
| Themes στο Carbon 2021 | `/etc/emulationstation/themes/carbon-2021/<σύστημα>/` και τα ίδια στις παραλλαγές του | `sudo rm -r /etc/emulationstation/themes/carbon-2021/<σύστημα>` |
| Εγγραφές συστημάτων | `~/.emulationstation/es_systems.cfg` αν έχεις δικό σου αντίγραφο, αλλιώς `/etc/emulationstation/es_systems.cfg` | επαναφορά του αντιγράφου `es_systems.cfg.bak-<ημερομηνία>` που κρατά το script δίπλα στο αρχείο |
| Φάκελοι | `~/RetroPie/roms/<σύστημα>` | σβήνονται με το χέρι, αν δεν τους θες |

Τα themes που έχει ήδη το Carbon του RetroPie (π.χ. `nes`, `msx`) **δεν τα αγγίζει** ποτέ. Ούτε τα αρχεία του ίδιου του Carbon 2021: για συστήματα που έχει ήδη δικό του logo δεν φτιάχνει φάκελο.

## Σημειώσεις

- **Παλιές εκδόσεις του EmulationStation:** Όσες βγήκαν πριν το 2025 (μέχρι και την v2.11.2, δηλαδή οι περισσότερες εγκαταστάσεις) έχουν παλιό SVG parser. Όλα τα logo και τα περιγράμματα δοκιμάστηκαν με αυτόν. Τα SVG του PS4 και του PS5 διορθώνονται αυτόματα, και για το GTA VI χρησιμοποιείται PNG, γιατί το SVG του δεν εμφανίζεται σωστά.
- **Carbon και Carbon 2021:** Τα themes «πατάνε» πάνω στο `carbon.xml` του Carbon ή στο `theme.xml` του Carbon 2021 και αλλάζουν μόνο το logo και το περίγραμμα. Αν το ενεργό theme σου είναι άλλο, το script σε ειδοποιεί. Οι ενημερώσεις του Carbon 2021 από το RetroPie-Setup κρατούν τους φακέλους των συστημάτων. Αν όμως το απεγκαταστήσεις και το ξαναβάλεις, ξανατρέξε το script.
- **Nintendo DSi:** Το logo κατεβαίνει από το Wikimedia Commons την ώρα της εγκατάστασης. Η εκδοχή για τη σκούρα κεφαλίδα της λίστας παιχνιδιών φτιάχνεται αυτόματα με αλλαγή χρωμάτων (μαύρο → λευκό, γκρι → ανοιχτό γκρι). Αν το Wikimedia δεν απαντά, το DSi μπαίνει με το όνομά του σε κείμενο και το περίγραμμα.
- **Atari Falcon:** Το logo είναι το σήμα «ATARI FALCON030» του υπολογιστή, ξαναφτιαγμένο σε vector από φωτογραφίες. Έχει δικό του σκούρο φόντο, γι' αυτό είναι ίδιο και στη λίστα συστημάτων και στη λίστα παιχνιδιών.
- **Χωρίς περίγραμμα:** BennuGD, N-Gage, Palm, PC-6001, Sinclair QL, Sega Pico, Vircon32, VMU.

## Αρχεία

| Αρχείο | Τι είναι |
|---|---|
| `retropie-extra-systems.sh` | Το script. Τα logo του QL, του MZ-700 και του Falcon είναι ενσωματωμένα μέσα του. |
| `logos/sinclair-ql.svg`, `logos/sinclair-ql-light.svg` | Logo «sinclair QL» για ανοιχτό και για σκούρο φόντο |
| `logos/sharp-mz700.svg`, `logos/sharp-mz700-light.svg` | Logo «SHARP PERSONAL COMPUTER MZ700 SERIES» για ανοιχτό και για σκούρο φόντο |
| `logos/sharp-mz700-outline.svg` | Περίγραμμα του MZ-700 στο στυλ του Carbon |
| `logos/atari-falcon030.svg` | Logo «ATARI FALCON030» όπως το σήμα του υπολογιστή, ίδιο για ανοιχτό και για σκούρο φόντο |
| `docs/` | Εικόνες προεπισκόπησης |

![Sinclair QL και Sharp MZ-700 στο Carbon](docs/ql-mz700-preview.png)

![Atari Falcon στο Carbon](docs/atari-falcon-preview.png)

## Πηγές

- [Carbon του Batocera](https://github.com/fabricecaruso/es-theme-carbon): τα περισσότερα logo και περιγράμματα.
- [Λίστα συστημάτων του Batocera](https://github.com/batocera-linux/batocera.linux/blob/master/package/batocera/emulationstation/batocera-es-system/es_systems.yml): τα πλήρη ονόματα.
- [Simple Icons](https://github.com/simple-icons/simple-icons): logo PS4 και PS5, και το σήμα Fuji στο logo του Falcon.
- [art-book-next-es-de](https://github.com/anthonycaccese/art-book-next-es-de): logo Xbox One.
- [ReskinPS5](https://github.com/DoganM95/ReskinPS5): σήμα Xbox Series X|S.
- [Dashboard Icons](https://github.com/homarr-labs/dashboard-icons): logo GTA VI.
- [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Nintendo_DSi_logo.svg): logo Nintendo DSi (public domain).
- [RetroPie-Setup](https://github.com/RetroPie/RetroPie-Setup): ποια συστήματα έχουν emulator και πώς τα καταχωρεί το RetroPie.
- Sinclair QL, Sharp MZ-700 και Atari Falcon: φτιαγμένα για αυτό το project από σκαναρίσματα, από την οθόνη επίδειξης του MZ-700 και από φωτογραφίες του σήματος του Falcon.

Όλα τα logo και τα εμπορικά σήματα ανήκουν στους κατόχους τους. Το script κατεβάζει τα logo των τρίτων από τις πηγές τους και δεν τα αναδιανέμει.
