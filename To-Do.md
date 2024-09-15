## Apache στον Server μας
## Scripting στον Server μας
## Zerotier στον Server μας
## Git στον Server μας

 **Το Git παρακολουθεί όλες τις αλλαγές που γίνονται σε αρχεία και φακέλους, επιτρέποντας την αναίρεση αυτών των αλλαγών αν χρειαστεί.**

 **Υποστηρίζει τη συνεργασία μεταξύ πολλών προγραμματιστών, επιτρέποντας την ενσωμάτωση των αλλαγών που κάνει ο καθένας χωρίς να χάνεται η εργασία των υπολοίπων.**

 **Κάθε αλλαγή που γίνεται καταγράφεται και πιστοποιείται με ένα μοναδικό hash, πράγμα που καθιστά το σύστημα πολύ ασφαλές και δύσκολο να παραποιηθεί.**

 **Χρησιμοποιείται από προγραμματιστές, μικρές ομάδες και μεγάλες εταιρείες σε όλο τον κόσμο για την ανάπτυξη λογισμικού.**

***

 **Repository:** Ένας φάκελος που περιέχει τον κώδικα του έργου και την ιστορία των αλλαγών του. Μπορεί να είναι τοπικό στον υπολογιστή σου ή απομακρυσμένο σε έναν server (π.χ. GitHub).

 **Commit:** Μια καταγραφή αλλαγών που κάνεις στον κώδικά σου. Κάθε commit έχει ένα μοναδικό hash και περιέχει πληροφορίες όπως ποιος έκανε τις αλλαγές και πότε.

 **Branch (Κλάδος):** Μια ξεχωριστή γραμμή ανάπτυξης μέσα σε ένα repository. Επιτρέπει την εργασία σε νέα χαρακτηριστικά ή διορθώσεις χωρίς να επηρεάζει τον κύριο κώδικα (συνήθως στον κύριο κλάδο main ή master).

 **Merge:** Η διαδικασία συνένωσης αλλαγών από έναν κλάδο σε έναν άλλο.

 **Pull και Push:** Pull χρησιμοποιείται για να φέρεις τις τελευταίες αλλαγές από ένα απομακρυσμένο repository στο τοπικό σου, ενώ Push στέλνει τις αλλαγές σου από το τοπικό repository στο απομακρυσμένο.

***

**Εγκατάσταση Git**

`sudo apt-get install git`

**Έλεγχος ότι εγκαταστάθηκε σωστά:**

`git -v`

**Μετά την εγκατάσταση, πρέπει να ρυθμίσεις μερικές βασικές πληροφορίες, όπως το όνομά σου και το email σου. Αυτά θα εμφανίζονται σε κάθε commit που κάνεις.**

`git config --global user.name username`

`git config --global user.email email`

**Έλεγχος αν έχουν οριστεί το όνομα και το email σωστά:**

`git config user.name`

`git config user.email`

**Δημιουργία ενός φακέλου για το project σου:**

`mkdir my-first-git-repo`

`cd my-first-git-repo`

**Αρχικοποίηση του repository:**

`git init`

> Στην αρχικοποίηση το Git χρησιμοποιεί ακόμα το "master" ως προεπιλεγμένο όνομα για το κύριο branch, αλλά σου υπενθυμίζει ότι μπορείς να αλλάξεις αυτήν την προεπιλογή σε ένα άλλο όνομα, όπως "main", "trunk" ή "development".

**Αν θέλεις να αλλάξεις το προεπιλεγμένο όνομα του branch σε όλα τα μελλοντικά αποθετήρια που θα δημιουργήσεις, μπορείς να χρησιμοποιήσεις την εντολή:**

`git config --global init.defaultBranch main`

**Εάν θέλεις να μετονομάσεις τον αρχικό κλάδο του τρέχοντος αποθετηρίου που μόλις δημιούργησες, μπορείς να το κάνεις ως εξής:**

> Μετονομασία του κλάδου από "master" σε "main":

`git branch -m main`

> Τυχόν πρόβλημα: Αν αποθετήριο αρχικοποιήθηκε με το `sudo git init`, με αποτέλεσμα τα αρχεία και οι φάκελοι να ανήκουν στο χρήστη root.
>
> Αλλαγή Ιδιοκτησίας του Αποθετηρίου: Μπορείς να αλλάξεις την ιδιοκτησία όλων των αρχείων και φακέλων στο αποθετήριο ώστε να ανήκουν στον τρέχοντα χρήστη. Υποθέτοντας ότι είσαι ο μόνος χρήστης που θα εργαστεί με αυτό το αποθετήριο:
>
> `sudo chown -R $USER:$USER /home/firstgitrepo`
>
> Αν δεν θέλεις να αλλάξεις την ιδιοκτησία, μπορείς να πεις στο Git να θεωρεί αυτό το αποθετήριο ως "ασφαλές":
>
> `git config --global --add safe.directory /home/firstgitrepo`

**Δημιούργησε ένα νέο αρχείο:**

`sudo nano README.md`

> Προσθέτουμε ότι θέλουμε μέσα.

**Πρόσθεσε το αρχείο στο Git staging area:**

`git add README.md`

**Κάνε commit τις αλλαγές:**

`git commit -m "Πρώτο commit: Προσθήκη του αρχείου README"`

**Βασικές Εντολές**

**git status:** Εμφανίζει την κατάσταση του repository (ποια αρχεία έχουν αλλάξει, ποια περιμένουν να γίνουν commit κλπ).

**git log: Δείχνει την ιστορία των commits.

**git branch:** Λίστα με τους κλάδους (branches) και δημιουργία νέων.

**git checkout:** Μετακίνηση μεταξύ των κλάδων.

**git merge:** Συνένωση κλάδων.

> You can use `git remote -v` to list the remote repositories linked to your local clone.
>
> To see which user is accessing github via terminal you could try SSH
>
> `ssh -T git@github.com`
>
> You can see the current configurations, including username, with `git config -l`

`git init` lets you initialize Git in your folder.

`git add Π.χ Readme.md` lets you add the Readme file, while git add . lets you add all files in the present folder.

`git commit` stores the added files. Use -m for message followed by the actual message.

`git commit -m "first commit"`

`git branch` creates a new branch which is a new version of the repository as it appears when added, and -M to move the name to main.

`git remote add origin ...` finally connects the local folder to the repository on GitHub. It is followed by the repository's link.

`git remote add origin https://github.com/pxcompany/gitrepoubser4.git`

`git push -u origin main` pushes the code to GitHub. The -u flag creates a tracking reference for the branch, and origin main puts the code in the main branch.

**Για authentication με https στο gitub**

> Create Personal Access Token on GitHub
> From your GitHub account, go to Settings → Developer Settings → Personal Access Token → Tokens (classic) → Generate New Token (Give your password) → Fillup the form → click Generate token → Copy the generated Token, it will be something like ghp_sFhFsSHhTzMDreGRLjmks4Tzuzgthdvfsrta

**Για authentication με ssh key στο gitub**

Πρώτα, έλεγξε αν έχεις ήδη ένα SSH κλειδί στη δημιουργία του λογαριασμού σου:

`ls -al ~/.ssh`

Αυτή η εντολή θα σου δείξει όλα τα αρχεία στον φάκελο ~/.ssh. Αναζήτησε αρχεία με ονόματα όπως id_rsa και id_rsa.pub. Το .pub είναι το δημόσιο κλειδί, το οποίο πρέπει να προσθέσεις στο GitHub.

**Δημιουργία SSH Κλειδιού (Αν Δεν Υπάρχει)**

`ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`

Προσθήκη του SSH Κλειδιού στον SSH Agent

`eval "$(ssh-agent -s)"`

`ssh-add ~/.ssh/id_rsa`

**Προσθήκη του SSH Κλειδιού στον Λογαριασμό GitHub**

Αντέγραψε το Δημόσιο Κλειδί: `cat ~/.ssh/id_rsa.pub`

**Προσθήκη στο GitHub:**

> Πήγαινε στο GitHub, στις Settings του λογαριασμού σου.
> Πήγαινε στην ενότητα SSH and GPG keys.
> Πάτησε New SSH key, επικόλλησε το δημόσιο κλειδί

**Δοκιμή της Σύνδεσης. Μπορείς να δοκιμάσεις αν το SSH κλειδί δουλεύει με την εντολή:**

`ssh -T git@github.com`

Χρήστος: Το πρόβλημα λύθηκε.

`git status`

> Αυτή η εντολή θα σου δείξει μια λίστα με τα αρχεία που βρίσκονται στο staging area (δηλαδή αυτά που έχεις προσθέσει με git add) καθώς και τα αρχεία που έχουν αλλάξει αλλά δεν έχουν προστεθεί ακόμα.
>
> Τα αρχεία που είναι στο staging area θα εμφανίζονται κάτω από την ενότητα "Changes to be committed".
> Τα αρχεία που έχουν τροποποιηθεί αλλά δεν έχουν προστεθεί στο staging area θα εμφανίζονται κάτω από την ενότητα "Changes not staged for commit".

**Συμπέρασμα (Πέρα από την σύνδεση του GitHub account):**

**Δημιουργία φακέλου:**

`sudo mkdir fileName`

**Αρχικοποίηση του repository (Δημιουργία κρυφού φακέλου .git):**

`git init`

**Χρησιμοποιούμε τον φάκελο για ότι ακριβώς θέλουμε βάζοντας αρχεία μέσα κτλ.(Μόνο τα add θα ανεβαίνουν)**

**Προσθέτουμε στο stage τα αρχεία που θέλουμε να ανεβάσουμε ή αλλάξαμε.**

`git add fileName`

**Κάνουμε commit τις αλλαγές και στέλνουμε ένα μηνυμα μαζί με το -m**

`git commit -m "Πρώτο commit: ...κτλ"`

**Ανέβασμα των αλλαγών στο github:**

`git push -u origin main`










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

