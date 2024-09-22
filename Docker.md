## Docker στον Server μας

* **Το Docker επιτρέπει την δημιουργία και την εκτέλεση εφαρμογών μέσα σε (containers). Ένα κοντέινερ είναι μια ελαφριά, αυτόνομη μονάδα λογισμικού που περιέχει όλα τα αναγκαία για να εκτελέσεις μια εφαρμογή. Η εφαρμογή μπορεί να τρέξει ανεξάρτητα από το περιβάλλον.**

* **Μπορείς να τρέξεις πολλές εφαρμογές στον ίδιο server χωρίς να επηρεάζουν η μία την άλλη.**

* **Τα containers μπορούν να τρέχουν σε οποιοδήποτε σύστημα που υποστηρίζει Docker, είτε είναι τοπικό είτε στο cloud.**

***


> **Με τα containers, μπορείς να διαχειρίζεσαι πόσους πόρους χρησιμοποιεί κάθε εφαρμογή (π.χ., CPU, RAM).**
>
> **Αν χρειαστείς να επεκτείνεις τη λειτουργία των εφαρμογών (π.χ., περισσότερες ιστοσελίδες ή μεγαλύτερη βάση δεδομένων), μπορείς απλά να προσθέσεις νέα containers.**
>
> **Μπορείς να έχεις έτοιμες τις ρυθμίσεις και τα αρχεία που χρειάζεσαι για κάθε εφαρμογή, και να τις αναπτύσσεις σε οποιοδήποτε περιβάλλον με τα ίδια containers.**


***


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

**Καλό είναι να γίνει και ένα restart του Server:**

`sudo reboot`  


***

* **Έλεγχος Docker έκδοσης:** `docker --version`

* **Λίστα ενεργών containers:** `docker ps`

* **Λίστα όλων των containers (συμπεριλαμβανομένων και αυτών που έχουν σταματήσει):** `docker ps -a`

* **Λίστα εικόνων Docker:** `docker images`

***

**Τα containers δημιουργούνται από (images). Μπορούμε να βρούμε έτοιμες εικόνες στο Docker Hub ή να δημιουργήσουμε δικές μας.**

Docker Hub: [https://hub.docker.com/](https://hub.docker.com/)

Μπορούν να χρησιμοποιηθούν με την εντολή: `docker pull`

***

* **Εκκίνηση container:** `docker start <container_name_or_id>`

* **Σταμάτημα container:** `docker stop <container_name_or_id>`

* **Διαγραφή container:** `docker rm <container_name_or_id>`

* **Διαγραφή εικόνας:** `docker rmi <image_name_or_id>`

**Μπορείς να παρακολουθείς τη χρήση πόρων (CPU, μνήμη, δίσκο) από τα containers σου με την εντολή:**

`docker stats`


***

**Restart Policies:**

> **no: Το container δεν θα επανεκκινείται ποτέ αυτόματα (default).**
>
> **always: Το container θα επανεκκινείται πάντα, ακόμη και αν τερματίζεται με σφάλμα.**
>
> **on-failure: Το container θα επανεκκινείται μόνο αν τερματιστεί λόγω σφάλματος.**
>
> **unless-stopped: Το container θα επανεκκινείται πάντα εκτός αν το σταματήσεις χειροκίνητα.**

**Ρύθμιση αυτόματης επανεκκίνησης**

`docker run -d --restart unless-stopped -p port:port --name my-docker-name my-docker-image`

**Αν θέλουμε να το εφαρμόσουμε σε ένα ήδη ενεργό container**

`docker update --restart unless-stopped <container_name_or_id>`

**Docker Compose και αυτόματη επανεκκίνηση**

`docker-compose.yml`

> **version: '3'**
>
> **services:**
>
>   **api:**
>
>     **image: my-docker-image**
>
>     **ports:**
>
>       **- "port:port"**
>
>     **restart: unless-stopped**


***

**Χρήση της εντολής docker exec για να μπούμε στο container**

`-it` **σημαίνει interactive mode και επιτρέπει την αλληλεπίδραση με το terminal του container**

`docker exec -it <container_name_or_id> /bin/bash`

**ή**

`docker exec -it <container_name_or_id> /bin/sh`

> **Χρηση εντολών terminal κανονικά**

**Για έξοδο:**

`exit`


