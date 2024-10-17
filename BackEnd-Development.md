### Node.JS 

**Ο κώδικας Node.js που τρέχει στον σέρβερ δεν είναι ορατός στους χρήστες. Οι χρήστες αλληλοεπιδρούν μόνο με την απόκριση που παράγει ο σέρβερ, όπως HTML, CSS, JavaScript ή JSON, όταν κάνουν αιτήσεις. Ο ίδιος ο κώδικας παραμένει στον σέρβερ και δεν αποστέλλεται ποτέ στους χρήστες.**

`sudo apt install nodejs` - Εγκατάσταση του Node.js;

`node -v` - Μας δείχνει την έκδοση που εγκαταστάθηκε ή είχαμε ήδη.

`sudo apt install npm` - Εγκατάσταση npm.

> Το npm (Node Package Manager) είναι ο διαχειριστής πακέτων για το Node.js. Χρησιμοποιείται για τη διαχείριση βιβλιοθηκών και πακέτων που μπορούμε να ενσωματώσουμε στο πρόγραμμά μας, διευκολύνοντας την ανάπτυξη εφαρμογών με έτοιμα πράγματα.

`npm install nodemon -g` - Εγκατάσταση nodemon.

> To nodemon είναι ένα εργαλείο που βοηθά στο develop με node js, κάνει restart το πρόγραμμά μας κάθε φορά που κάνουμε μια αλλαγή.

`nodemon app.js` - Τρέχουμε το αρχείο που θέλουμε με το nodemon μπροστά.

**Όταν θέλουμε να αναπτύξουμε ένα πρόγραμμα ξεκινάμε δημιουργώντας το package.json αρχείο που περιέχει όλες τις εξαρτήσεις μας.**

`npm init` - Δημιουργία και αρχικοποίηση.

***

### Express.JS

> Η express είναι ένα framework για το nodejs που έχει σχεδιαστεί για να αναπτύσσονται web εφαρμογές και APIs.

`npm install express`

**Η ιδέα σε ένα εντελώς αυτόνομο web app με το expressjs είναι να οριστούν τα paths για την κάθε σελίδα και αρχείο στο main αρχείο.**

Πχ σαν σχέδιο:
~~~
my-web-app/
├── public/
│   ├── css/
│   ├── js/
│   └── images/
├── views/
│   ├── index.html
│   ├── about.html
└── app.js
~~~

Στο index.js αρχείο μας ορίζουμε τα routes.

~~~
const express = require('express');
const path = require('path');
const app = express();
const PORT = 3000;

// Ορισμός του φακέλου με τα στατικά αρχεία
app.use(express.static(path.join(__dirname, 'public')));

// Ορισμός των routes για τις σελίδες
app.get('/', (req, res) => {
    res.sendFile(path.join(__dirname, 'views', 'index.html'));
});

app.get('/about', (req, res) => {
    res.sendFile(path.join(__dirname, 'views', 'about.html'));
});

//Πχ συνέχεια του κώδικα
// API endpoint για λήψη δεδομένων
app.get('/api/data', (req, res) => {
    const data = {
        message: 'Hello from the API',
        timestamp: new Date(),
    };
    res.json(data);
});

// Εκκίνηση του server
app.listen(PORT, () => {
    console.log(`Server is running on http://localhost:${PORT}`);
});
~~~

***

### Electron JS

**Το Electron είναι ένα framework που μας επιτρέπει να δημιουργούμε Desktop apps χρησιμοποιώντας το Node.js και το Chromium (μηχανή περιήγησης).**

**Το desktop app με το Electron δεν απαιτεί σύνδεση στο διαδίκτυο για να λειτουργήσει, εκτός αν η λογική της εφαρμογής εξαρτάται από διαδικτυακές υπηρεσίες ή API.**

Πώς δουλεύει το Electron:

> Node.js: Χρησιμοποιείται για τη λογική της εφαρμογής και την αλληλεπίδραση με το σύστημα του χρήστη.
>
> Chromium: Χρησιμοποιείται για την εμφάνιση της διεπαφής χρήστη (UI), ώστε να μπορούμε να δημιουργήσουμε με HTML και CSS.

`npm install electron` -  Εγκατάσταση electron.

**Η εφαρμογή μας θα πρέπει να αποτελείται από ένα βασικό αρχείο το index.js ή main.js η app.js όπου εκεί θα βρίσκεται ο βασικός κώδικας μας.**

Το αρχείο index.js θα δημιουργήσει το κύριο παράθυρο της εφαρμογής και θα εκκινεί με το index.html:

~~~
const { app, BrowserWindow, ipcMain } = require('electron');
const path = require('path');

function createWindow() {
  const mainWindow = new BrowserWindow({
    width: 800,
    height: 600,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      nodeIntegration: true,
      contextIsolation: false
    }
  });

  mainWindow.loadFile('index.html');
}

app.whenReady().then(() => {
  createWindow();

  app.on('activate', () => {
    if (BrowserWindow.getAllWindows().length === 0) createWindow();
  });
});

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') app.quit();
});
~~~

Για να τρέξουμε την εφαρμογή πρέπει στο αρχείο package.json να προσθέσουμε που θα εκκινήσει.

~~~
"scripts": {
  "start": "electron ."
}
~~~

`npm start` - Τρέχουμε το desktop application

#### Export και packaging

**Εγκατάσταση του Electron Forge Το Electron Forge είναι ένα εργαλείο που αναλαμβάνει τη διαδικασία πακεταρίσματος της εφαρμογής**

~~~
`npm install --save-dev @electron-forge/cli`
`npx electron-forge import`
~~~

> Στο package.json θα πρέπει να προσθέσουμε author και description για να μπορεί να πακεταριστεί.

`npm run make` - Δημιουργεί τον φάκελο out που βρίσκεται η εφαρμογή και το .exe.

### Διάφορες χρήσιμες βιβλιοθήκες

**dotenv**

Δημιουργία enviroment variables που να μην είναι εμφανείς στον κώδικα μας και στο deploy.

Δημιουργούμε ένα αρχείο .env.

Για να δουλέψει το .env αρχείο στον κώδικα μας πρέπει να εγκαταστήσουμε την βιβλιοθήκη:

`npm install dotenv`

Μέσα στον κώδικα μας πρέπει να συμπεριλάβουμε την αρχικοποίηση.

~~~
`const dotenv = require('dotenv');`
`dotenv.config();`
~~~

Μέσα στο αρχείο μπορούμε να γράφουμε τώρα τις μεταβλητές μας πχ:

~~~
PORT=1234
API_KEY=123456789
~~~

Στον κώδικα μας οι μεταβλητές αυτές είναι διαθέσιμες:

~~~
process.env.PORT
process.env.API_KEY
~~~

**Δημιουργία αρχείου .gitignore**

Το αρχείο .gitignore ορίζει ποια αρχεία θα παραληφθούν από τα push μέσω του GIT.

Γράφουμε απλά μέσα πχ .env για να το παραλήψει.