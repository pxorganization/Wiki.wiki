## Nginx Install

Επειδή το Nginx είναι διαθέσιμο στα προεπιλεγμένα αποθετήρια του Ubuntu, είναι δυνατή η εγκατάσταση του από αυτά τα αποθετήρια χρησιμοποιώντας το `apt `σύστημα συσκευασίας.
~~~
sudo apt update
sudo apt install nginx
~~~

Έλεγχος ότι τρέχει:

`systemctl status nginx`

Output:

~~~
ubuntu@server04:/home$ sudo systemctl status nginx
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Tue 2024-09-24 12:16:30 EEST; 47min ago
       Docs: man:nginx(8)
    Process: 25381 ExecReload=/usr/sbin/nginx -g daemon on; master_process on; -s reload (code=exited, status=0/SUCCESS)
   Main PID: 19456 (nginx)
      Tasks: 5 (limit: 9334)
     Memory: 8.4M (peak: 14.0M)
        CPU: 1.825s
     CGroup: /system.slice/nginx.service
             ├─19456 "nginx: master process /usr/sbin/nginx -g daemon on; master_process on;"
             ├─25384 "nginx: worker process"
             ├─25385 "nginx: worker process"
             ├─25386 "nginx: worker process"
             └─25387 "nginx: worker process"

Sep 24 12:16:30 server04 systemd[1]: Starting nginx.service - A high performance web server and a reverse proxy server.>
Sep 24 12:16:30 server04 systemd[1]: Started nginx.service - A high performance web server and a reverse proxy server.
~~~

Για να το ξεκινήσουμε αν είναι σταματημένος:

`sudo systemctl start nginx`

Για να το σταματήσουμε:

`sudo systemctl stop nginx`

Για να το σταματήσουμε και να το εκκινήσουμε αυτόματα:

`sudo systemctl restart nginx`

Αν κάνουμε μόνο configuration αλλαγές μπορούμε να το επανεκκινήσουμε χωρίς να τον ρίξουμε τους clients:

`sudo systemctl reload nginx`

Για απενεργοποίηση όταν θα γίνεται boot ο server:

`sudo systemctl disable nginx`

Για ενεργοποίηση όταν θα γίνεται boot ο server:

`sudo systemctl enable nginx`

***

## Nginx Reverse Proxy

**Αν έχουμε μια υπηρεσία που τρέχει σε μια συγκεκριμένη πόρτα του server μας μπορούμε να χρησιμοποιήσουμε το reverse proxy του nginx για να το προωθούμε σε μια συγκεκριμένη διεύθυνση. (DNS record)**

Για να το κάνουμε αυτό πρέπει να το ορίσουμε στο αρχείο: `sudo nano /etc/nginx/sites-enabled/default`

Η εγγραφή μας θα πρέπει να είναι έτσι (Για προώθηση στην port 80 που είναι το http μας):

~~~
server {
    listen 80;
    server_name subdomain.domain_name.gr;

    location / {
        proxy_pass http://localhost:XXX <-PORT FORWARDING;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
~~~

Κάθε φορά που κάνουμε αλλαγές πρέπει να κάνουμε επανεκκίνηση τον nginx:

`sudo systemctl restart nginx`

***

## Γιατί Reverse Proxy;

> **Ασφάλεια: Δεν χρειάζεται να εκθέσεις απευθείας υπηρεσίες όπως το Kafka, προστατεύοντας την πόρτα 9092 από άμεση πρόσβαση.**
>
> **Απόκρυψη Πορτών: Οι χρήστες ή εφαρμογές επικοινωνούν μέσω του domain και δεν χρειάζεται να γνωρίζουν την πόρτα 9092.**
>
> **Κλιμάκωση: Με το reverse proxy μπορείς να προσθέσεις πολλαπλές υπηρεσίες πίσω από ένα domain και να τις διαχειρίζεσαι μέσω του nginx.**
>
> **Ευελιξία: Αν χρειαστεί να αλλάξεις την εσωτερική υπηρεσία ή πόρτα, μπορείς να το κάνεις χωρίς να επηρεάσεις τους χρήστες, καθώς η εξωτερική επικοινωνία παραμένει σταθερή.**

***

## HTTPS στον Nginx

**Let's Encrypt για δωρεάν SSL πιστοποιητικά.**

Certbot και το plugin για Nginx:

~~~
sudo apt update
sudo apt install certbot python3-certbot-nginx
~~~

Για να αποκτήσoυμε το SSL πιστοποιητικό από το Let's Encrypt και να ρυθμίσουμε τον Nginx αυτόματα:

Ζητάμε πιστοποιητικό για κάθε domain μας που τρέχουμε στο `sudo nano /etc/nginx/sites-enabled/default` :

`sudo certbot --nginx -d site1.ubser04.gr -d site2.ubser04.gr -d site3.ubser04.gr`

**Αυτόματη Ανανέωση Πιστοποιητικών:**

Το Let's Encrypt SSL πιστοποιητικό ισχύει για 90 ημέρες, αλλά το certbot προσθέτει αυτόματα έναν cron job για την ανανέωση του πιστοποιητικού.

`sudo certbot renew --dry-run`

Τώρα το αρχείο `sudo nano /etc/nginx/sites-enabled/default` θα πρέπει να έχει αλλάξει αυτόματα σε αυτή τη μορφή (Πχ για site1 στο domain ubser04.gr και πόρτα 8081:

~~~
server {
    server_name site1.ubser04.gr;

    location / {
        proxy_pass http://localhost:8081;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/site1.ubser04.gr/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/site1.ubser04.gr/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}

server {
    if ($host = site1.ubser04.gr) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    listen 80;
    server_name site1.ubser04.gr;
    return 404; # managed by Certbot


}
~~~

Για διαγραφή πιστοποιητικού:

`sudo certbot delete --cert-name database.ubser04.gr`
