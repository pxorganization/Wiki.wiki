## Docker στον Server μας

* **Το Docker επιτρέπει την δημιουργία και την εκτέλεση εφαρμογών μέσα σε (containers). Ένα κοντέινερ είναι μια ελαφριά, αυτόνομη μονάδα λογισμικού που περιέχει όλα τα αναγκαία για να εκτελέσεις μια εφαρμογή. Η εφαρμογή μπορεί να τρέξει ανεξάρτητα από το περιβάλλον.**

* **Μπορείς να τρέξεις πολλές εφαρμογές στον ίδιο server χωρίς να επηρεάζουν η μία την άλλη.**

* **Τα containers μπορούν να τρέχουν σε οποιοδήποτε σύστημα που υποστηρίζει Docker, είτε είναι τοπικό είτε στο cloud.**

***


 **Με τα containers, μπορείς να διαχειρίζεσαι πόσους πόρους χρησιμοποιεί κάθε εφαρμογή (π.χ., CPU, RAM).**

 **Αν χρειαστείς να επεκτείνεις τη λειτουργία των εφαρμογών (π.χ., περισσότερες ιστοσελίδες ή μεγαλύτερη βάση δεδομένων), μπορείς απλά να προσθέσεις νέα containers.**

 **Μπορείς να έχεις έτοιμες τις ρυθμίσεις και τα αρχεία που χρειάζεσαι για κάθε εφαρμογή, και να τις αναπτύσσεις σε οποιοδήποτε περιβάλλον με τα ίδια containers.**


***


**Πρώτα φροντίζουμε να είναι ενημερωμένο το σύστημα μας:**
```
sudo apt-get update 
```
**Εγκατάσταση της υπηρεσίας του Docker:**
```
sudo apt-get install -y docker.io
```
**Ορισμός του Docker ώστε να ξεκινά αυτόματα κάθε φορά που ανοίγει ο Server:**
```
sudo systemctl enable docker
```
**Μπορούμε να δούμε την κατάσταση του Docker ότι λειτουργεί και τρέχει σωστά:**
```
sudo systemctl status docker
```
**Προσθήκη του χρήστη στην ομάδα docker, ώστε να μπορεί να εκτελεί εντολές Docker χωρίς το sudo:**
```
sudo usermod -aG docker $USER
```
**Καλό είναι να γίνει και ένα restart του Server:**
```
sudo reboot  
```

***

* **Έλεγχος Docker έκδοσης:** `docker --version`

* **Λίστα ενεργών containers:** `docker ps`

* **Λίστα όλων των containers (συμπεριλαμβανομένων και αυτών που έχουν σταματήσει):** `docker ps -a`

* **Λίστα εικόνων Docker:** `docker images`

* **Παρακολούθηση logs:** `docker logs -f <container_name>`


***

**Τα containers δημιουργούνται από (images). Μπορούμε να βρούμε έτοιμες εικόνες στο Docker Hub ή να δημιουργήσουμε δικές μας.**

Docker Hub: [https://hub.docker.com/](https://hub.docker.com/)

Μπορούν να χρησιμοποιηθούν με την εντολή: `docker pull`

***

* **Εκκίνηση container:** 
```
docker start <container_name_or_id>
```

* **Επανεκκίνηση container:** 
```
docker restart <container_name_or_id>
```
* **Σταμάτημα container:** 
```
docker stop <container_name_or_id>
```
* **Επανεκκίνηση όλων των container:** 
```
docker restart $(docker ps -a -q)
```


* **Διαγραφή container:** 
```
docker rm <container_name_or_id>
```
* **Διαγραφή εικόνας:** 
```
docker rmi <image_name_or_id>
```
**Μπορείς να παρακολουθείς τη χρήση πόρων (CPU, μνήμη, δίσκο) από τα containers σου με την εντολή:**
```
docker stats
```

***

### **Restart Policies:**

> **no: Το container δεν θα επανεκκινείται ποτέ αυτόματα (default).**
>
> **always: Το container θα επανεκκινείται πάντα, ακόμη και αν τερματίζεται με σφάλμα.**
>
> **on-failure: Το container θα επανεκκινείται μόνο αν τερματιστεί λόγω σφάλματος.**
>
> **unless-stopped: Το container θα επανεκκινείται πάντα εκτός αν το σταματήσεις χειροκίνητα.**

**Ρύθμιση αυτόματης επανεκκίνησης**
```
docker run -d --restart unless-stopped -p port:port --name my-docker-name my-docker-image
```
**Αν θέλουμε να το εφαρμόσουμε σε ένα ήδη ενεργό container**
```
docker update --restart unless-stopped <container_name_or_id>
```

**Docker Compose και αυτόματη επανεκκίνηση**

`docker-compose.yml`

~~~
version: '3'
  services:
    api:
      image: my-docker-image
      ports:
        - "port:port"
      restart: unless-stopped
~~~

***

### **Χρήση της εντολής docker exec για να μπούμε στο container**

`-it` **σημαίνει interactive mode και επιτρέπει την αλληλεπίδραση με το terminal του container**
```
docker exec -it <container_name_or_id> /bin/bash
```
**ή**
```
docker exec -it <container_name_or_id> /bin/sh
```

> **Χρηση εντολών terminal κανονικά**

**Για έξοδο:**
```
exit
```

***

## Δημιουργία διαφορετικών Docker containers για να τρέχουν ιστοσελίδες με nginx

**Δημιουργία φακέλων για τις ιστοσελίδες**
**Πχ στο home για να φαίνονται καθαρά:**

`mkdir -p home/site1 home/site2`

**Για κάθε ιστοσελίδα, θα χρειαστούμε ένα Dockerfile που θα χρησιμοποιεί τον Nginx.**

`sudo nano /home/site1/Dockerfile`

`sudo nano /home/site2/Dockerfile`

**Με περιεχόμενο:**

~~~
#site1(..site2..)/Dockerfile
FROM nginx:latest
COPY . /usr/share/nginx/html
~~~

**Αυτά τα Dockerfile θα αντιγράψουν τα περιεχόμενα των φακέλων site1 και site2 μέσα στον Nginx για να τα δημοσιεύσει.**

> Η αναφορά στο ίδιο path (/usr/share/nginx/html) στα δύο Dockerfile οφείλεται στο γεγονός ότι αυτό είναι το προεπιλεγμένο path στον Nginx όπου αποθηκεύονται τα αρχεία της ιστοσελίδας. Ο Nginx ψάχνει για αρχεία HTML σε αυτόν τον κατάλογο για να τα σερβίρει στους επισκέπτες της ιστοσελίδας.
>
> Παρά το γεγονός ότι τα δύο Dockerfiles χρησιμοποιούν το ίδιο path μέσα στο container, στην πραγματικότητα κάθε container είναι εντελώς απομονωμένο από τα υπόλοιπα. Αυτό σημαίνει ότι τα αρχεία του site1 και του site2 δεν "συγκρούονται" γιατί βρίσκονται σε διαφορετικά containers.

`COPY . /usr/share/nginx/html`: Αυτή η εντολή παίρνει τα αρχεία από τον τοπικό φάκελο του project (δηλ. του site1 ή site2) και τα αντιγράφει μέσα στο container, στο φάκελο όπου ο Nginx περιμένει τα αρχεία της ιστοσελίδας.

**Κάθε container έχει το δικό του απομονωμένο σύστημα αρχείων, οπότε αν και χρησιμοποιείς το ίδιο path, τα αρχεία του site1 δεν επηρεάζουν το site2.**

**Δημιουργία image για κάθε site - στον φάκελο κάθε site**

Site1:

~~~
cd ~/site1
docker build -t site1-image .
~~~

Site2:

~~~
cd ~/site2
docker build -t site2-image .
~~~

## **Ρύθμιση Reverse Proxy με Nginx**

Τώρα που τα 2 containers τρέχουν στις θύρες 8081, 8082, μπορούμε να ρυθμίσουμε ένα Nginx reverse proxy για να διαχειρίζεται τα αιτήματα στο DOMAIN μας.

Εγκαθιστούμε Nginx στον server σου αν δεν το έχουμε:

`sudo apt install nginx` 

Ανοίγουμε το αρχείο ρυθμίσεων για το Nginx:

`sudo nano /etc/nginx/sites-available/default`

Προσθέτουμε τις παρακάτω γραμμές για τα site:
~~~
server {
    listen 80;
    server_name site1.ubser04.gr;

    location / {
        proxy_pass http://localhost:8081;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 80;
    server_name site2.ubser04.gr;

    location / {
        proxy_pass http://localhost:8082;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
~~~
**Έλεγχος του Nginx configuration:**

`sudo nginx -t`

**Επανεκκίνηση του Nginx:**

`sudo systemctl restart nginx`

## Docker Compose

Για να διαχειριζόμαστε και να εκκινούμε όλα τα containers αυτόματα όταν ξεκινά ο server. Το αρχείο docker-compose.yml χρησιμοποιείται για να περιγράψουμε πώς πρέπει να εκκινούν τα containers, ποια volumes να χρησιμοποιούν, ποια ports να εκθέτουν, κτλ.

* Είναι ένα αρχείο YAML που περιέχει όλες τις ρυθμίσεις για πολλαπλά containers.

* Με αυτό το αρχείο μπορούμε να διαχειριστούμε πολλά containers μαζί.

* Όταν χρησιμοποιούμε το Docker Compose, δεν χρειάζεται να ξεκινάμε χειροκίνητα κάθε container ή να φτιάχνουμε systemd services. Το Docker Compose το χειρίζεται μόνο του.

**Δημιουργούμε το αρχείο docker-compose.yml: Μέσα στον φάκελο που βρίσκονται τα sites.**

`sudo nano /home/docker-compose.yml`

**Έχει περιεχόμενο:**

~~~
services:
  site1:
    image: site1-image
    container_name: site1-container
    restart: always
    ports:
      - "8081:80"
    volumes:
      - /home/sites_docker/site1:/usr/share/nginx/html

  site2:
    image: site2-image
    container_name: site2-container
    restart: always
    ports:
      - "8082:80"
    volumes:
      - /home/sites_docker/site2:/usr/share/nginx/html
~~~

**Τι κάνει το κάθε κομμάτι:**

* version: Η έκδοση του Docker Compose (εδώ η έκδοση 3).
* services: Τα containers που θέλεις να τρέχουν. Κάθε container ορίζεται με ένα μοναδικό όνομα.
* image: Το Docker image που θα χρησιμοποιηθεί για το κάθε container.
* container_name: Το όνομα του container.
* restart: always: Αυτό επιτρέπει στο container να ξεκινάει αυτόματα κάθε φορά που ξεκινά ο server.
* ports: Χαρτογραφεί την πόρτα του container στην πόρτα του server (π.χ., 8081:80).
* volumes: Χρησιμοποιείται για να συνδέσεις έναν φάκελο από το σύστημα αρχείων του server με έναν φάκελο μέσα στο container.

Αφού είναι έτοιμο μπορούμε να ενεργοποιήσουμε τα containers χρησιμοποιώντας:

`docker-compose up -d`

**Έλεγχος κατάστασης:**

`docker-compose ps`


***

## Export του container και μεταφορά

### **Εξαγωγή του Image δημιουργώντας αρχείο .tar Πχ για site1:**

`docker save -o site1-image.tar site1-image`

**Μεταφορά του αρχείου στον νέο server: Αντιγράφουμε το αρχείο .tar στο νέο περιβάλλον ίσως με scp.**

**Φόρτωση του image στο νέο περιβάλλον:**

`docker load -i site1-image.tar`

**Εκκίνηση του container στο νέο περιβάλλον:**

`docker run -d -p 8081:80 --name site1-container site1-image`

### Μεταφορά μέσω Docker Hub

Μπορούμε να κάνουμε push το image στο Docker Hub και να το τραβήξουμε σε οποιονδήποτε άλλο server.

**Push στο Docker Hub κάνουμε login στο Docker Hub:

`docker login`

> USING WEB-BASED LOGIN
> To sign in with credentials on the command line, use 'docker login -u <username>'
>
> Your one-time device confirmation code is: ΧΧΧΧ-ΧΧΧΧ
> Press ENTER to open your browser or submit your device code here: https://login.docker.com/activate
>
> Waiting for authentication in the browser…

**Ανοίγουμε τον σύνδεσμο, συνδεόμαστε στον λογαριασμό μας και βάζουμε τον 8ψηφιο μοναδικό κωδικό που μας δίνει το terminal.**

**Κάνουμε tag το image με το Docker Hub username μας:**

`docker tag site1-image your_dockerhub_username/site1-image`

**Κάνουμε push το image:**

`docker push your_dockerhub_username/site1-image`

**Pull από τον νέο server: Στον νέο server, μπορούμε να τραβήξουμε το image και να τρέξουμε το container:**

`docker pull your_dockerhub_username/site1-image`

**Τρέχουμε με:**

`docker run -d -p 8081:80 --name site1-container your_dockerhub_username/site1-image`


