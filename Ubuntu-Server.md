# Ubuntu Server 2024 (Ubuntu 24.04.1 LTS)

### Προετοιμασία για εγκατάσταση ISO FILE

Εγκατάσταση από το επίσημο site το image file του ubuntu server: [https://ubuntu.com/download/server](https://ubuntu.com/download/server)

Αρχείο της μορφής: **ubuntu-24.04.1-live-server-amd64.iso**

H τελευταία έκδοση είναι η **Ubuntu 24.04.1 LTS**

Θα πρέπει να δημιουργήσουμε ένα **bootable USB stick**.

Μπορούμε να το κάνουμε εύκολα χρησιμοποιώντας το **Balena Etcher**: [https://etcher.balena.io/](https://etcher.balena.io/)

Κατεβάζουμε το πρόγραμμα και ακολουθούμε τα βήματα της εγκατάστασης.

**Το πρόγραμμα είναι πολύ απλό και χωρίζεται σε 3 βήματα.**
1.  Στο πρώτο βήμα επιλέγουμε το **Flash from file** και διαλέγουμε το αρχείο που θέλουμε να οδηγήσει.
Βρίσκουμε το **ubuntu-24.04.1-live-server-amd64.iso** και το επιλέγουμε.

2. Στο δεύτερο βήμα επιλέγουμε το **Select targer** και διαλέγουμε σε ποια μονάδα δίσκου θέλουμε να το εγκαταστήσουμε.
Επιλέγουμε το **USB Stick** μας. Να σημειωθεί ότι οτιδήποτε περιέχει το USB μέσα θα διαγραφεί.

3. Στο τρίτο βήμα επιλέγουμε **Flash!** και περιμένουμε μέχρι να δημιουργήσει το **OS image**.

Αφού δημιουργηθεί το USB είμαστε έτοιμοι να προχωρήσουμε στην εγκατάσταση του OS στον Server.

### Εγκατάσταση OS στον Server

Τοποθετούμε το USB stick στον Server και τον ενεργοποιούμε.
Αν δεν εκκινήσει από το USB Stick θα πρέπει να το ορίσουμε εμείς πηγαίνοντας στο **BIOS του server** και να ορίσουμε ως **πρώτη συσκευή εκκίνησης το USB Stick** αντί του δίσκου.
Αφού το αλλάξουμε κάνουμε **επανεκκίνηση** και τώρα θα κάνει boot από το USB Stick. 







**Πακέτο apt-transport-https στο σύστημά.** 
Είναι απαραίτητο, για να επιτραπεί η χρήση του HTTPS για τη λήψη πακέτων μέσω του apt.

`sudo apt-get install -y apt-transport-https ca-certificates curl`




αλλαγη ωρας στον σερβερ
## SSH στον Server μας
## Apache στον Server μας
## Scripting στον Server μας
## Zerotier στον Server μας
## Cloudflare Tunnel στον Server μας
## PostgreSQL στον Server μας
## KCLI στον Server μας
## Docker στον Server μας

**Πρώτα φροντίζουμε να είναι ενημερωμένο το σύστημα μας:**

`sudo apt-get update `

**Εγκατάσταση της υπηρεσίας του Docker:**

`sudo apt-get install -y docker.io`

**Ορισμός του Docker ώστε να ξεκινά αυτόματα κάθε φορά που ανοίγει ο Server:**

`sudo systemctl enable docker`

**Μπορούμε να δούμε την κατάσταση του Docker ότι λειτουργεί και τρέχει σωστά:**

`sudo systemctl status docker`

**Προσθήκη του χρήστη στην ομάδα docker, ώστε να μπορεί να εκτελεί εντολές Docker χωρίς το sudo:**

`sudo usermod -aG docker $USER`

**Καλό είναι να γίνει και ένα restart του Server: **

`sudo reboot`  

