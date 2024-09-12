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

> **_NOTE:_** Καλό είναι να γίνει και ένα restart του Server:

`sudo reboot`  