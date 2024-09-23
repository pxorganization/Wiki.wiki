## Δημιουργια Systemmd service

**ΑΡΧΕΙΟ ΩΣΤΕ ΝΑ ΕΚΚΙΝΕΙ ΤΟ NODEJS SCRIPT ΑΥΤΟΜΑΤΑ ΣΕ ΚΑΘΕ ΕΚΚΙΝΗΣΗ ΤΟΥ SERVER**

**Δημιούργησε ένα νέο αρχείο service, π.χ. myserver.service, στο φάκελο /etc/systemd/system/**

`sudo nano /etc/systemd/system/myserver.service`

**Προσθήκη του παρακάτω περιεχομένου ΣΤΟ ΑΡΧΕΙΟ ΠΟΥ ΦΤΙΑΞΑΜΕ:**

> [Unit]
>
> Description=Node.js Server
>
> [Service]
>
> ExecStart=/usr/bin/node /home/first/index.js
>
> Restart=always
>
> User=your-user   <-- ubuntu
>
> Group=your-user    <-- ubuntu
>
> Environment=PATH=/usr/bin:/usr/local/bin
>
> Environment=NODE_ENV=production
>
> WorkingDirectory=/home/first
>
> [Install]
>
> WantedBy=multi-user.target


**Ενεργοποίηση του service:**

**Εκτέλεσε τις παρακάτω εντολές για να ενεργοποιήσεις και να ξεκινήσεις το service:**


`sudo systemctl enable myserver`

`sudo systemctl start myserver`

**Επαναφόρτωση των υπηρεσιών systemd και επανεκκίνηση του service:**
**Τρέξε τις παρακάτω εντολές:**


`sudo systemctl daemon-reload`

`sudo systemctl restart nodejs1st`

**Έλεγχος της κατάστασης:**
**Επιβεβαίωσε αν το service ξεκίνησε κανονικά:**

`sudo systemctl status nodejs1st`

**Δες τα logs για περισσότερες πληροφορίες: Για να δεις τα logs του συγκεκριμένου service, μπορείς να χρησιμοποιήσεις την εντολή:**

`sudo journalctl -u myserver`