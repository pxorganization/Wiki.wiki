## Apache στον Server μας
## Scripting στον Server μας
## Zerotier στον Server μας

## Cloudflare Tunnel στον Server μας
## PostgreSQL στον Server μας

**Postgres came up with another authentication that we can use to replace md5 called scram-sha-256. This is the most secure cryptographic hashed function which prevents password sniffing and supports storing passwords.**

**How we can check which encryption method we are using?**

`show password_encryption ;`

**Για δημιουργια id φροντίζουμε να έχει: NOT NULL, SERIAL , PRIMARY KEY**







## KCLI στον Server μας

**KCLI**

`sudo pip3 install bpytop`

bpytop


**Download rep:**

`curl -s https://raw.githubusercontent.com/karmab/kcli/main/install.sh | bash`

**Install rep:**

`sudo apt install -y qemu-kvm virt-manager libvirt-daemon-system virtinst libvirt-clients bridge-utils`

**Enable and Start:**

`sudo systemctl enable --now libvirtd`

`sudo systemctl start libvirtd`

**Status:**

`sudo systemctl status libvirtd`

**Δικαιώματα χρήστη ?? Θέλει μελέτη (Δεν δουλεύει)**

`sudo usermod -aG kvm $USER`

`sudo usermod -aG libvirt $USER`

**Create a Ubuntu VM**

> Download an Ubuntu 22.04 Image:

`---kcli download image ubuntu2204`

> This command downloads an Ubuntu 22.04 image that can be used for creating virtual machines.

**Create a Virtual Machine:**

`----kcli create vm -i ubuntu2204 myvm`

> This command creates a virtual machine named 'myvm' using the Ubuntu 22.04 image.

**List Virtual Machines:**

`-----kcli list vm`

> Lists the virtual machines.

**SSH into the Virtual Machine:**

`----kcli ssh myvm`

> This command allows you to SSH into the 'myvm' virtual machine.

**DELETE vm**

`sudo kcli delete vm myvm -y`

**View images list**

`sudo kcli list images`

**View network vm list**

`sudo kcli list networks`

## Cluster με Server

## Rest API Στον σερβερ μας
#### Node.JS και Express.JS Στον σερβερ μας

sudo apt update - This command will refresh the local package index;

sudo apt install nodejs - The command will install Node.js automatically;

node -v - This command will show you the version of the currently installed Node.js. If you receive an output that shows the version the installation was successful;

sudo apt install npm - This will install NPM on the server. We recommend you install it now, even if you may not need it immediately.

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

_________________________________________________________________________________________________________


* Nodemon is a tool that helps develop node.js based applications by automatically restarting the node application when file changes in the directory are detected.

`npm install nodemon --save-dev`

* Express is a web application framework for Node.js that is designed for building web applications and API’s.
* EJS is a simple templating language that lets you generate HTML markup with plain JavaScript. PUG is another good alternative that you can use.

`npm install express ejs`

* Run your project by simply doing.

`npm start`

#### Spring Boot
#### postman

**Η Postman είναι μια εταιρεία λογισμικού που προσφέρει μια πλατφόρμα API για προγραμματιστές για να σχεδιάσουν, να δημιουργήσουν, να δοκιμάσουν και να συνεργαστούν σε API.**


JavaScript random

**Σημαντικο παράδειγμα**

[https://www.digitalocean.com/community/tutorials/how-to-create-a-web-server-in-node-js-with-the-http-module](https://www.digitalocean.com/community/tutorials/how-to-create-a-web-server-in-node-js-with-the-http-module)

**Κανει format μια μεταβλητη αυτοματα στο καθε κερμα**
> const price = 143450;
>
> console.log(new Intl.NumberFormat('en-US').format(price)); // 143,450
>
> console.log(new Intl.NumberFormat('en-IN').format(price)); // 1,43,450
>
> console.log(new Intl.NumberFormat('en-DE').format(price)); // 143.450

**Μερικα παραδειγματα**

`// format number to US dollar`
`let USDollar = new Intl.NumberFormat('en-US', {`
    `style: 'currency',`
    `currency: 'USD',`
`});`

`// format number to British pounds`
`let pounds = Intl.NumberFormat('en-GB', {`
    `style: 'currency',`
    `currency: 'GBP',`
`});`

`// format number to Indian rupee`
`let rupee = new Intl.NumberFormat('en-IN', {`
    `style: 'currency',`
    `currency: 'INR',`
`});`

`// format number to Euro`
`let euro = Intl.NumberFormat('en-DE', {`
    `style: 'currency',`
    `currency: 'EUR',`
`});`

`console.log('Dollars: ' + USDollar.format(price));`
`// Dollars: 43,450.00`

`console.log(`Pounds: ${pounds.format(price)}`);`
`// Pounds: £143,450.00`

`console.log('Rupees: ' + rupee.format(price));`
`// Rupees: ₹1,43,450.00`

`console.log(`Euro: ${euro.format(price)}`);`
`// Euro: €143,450.00`

