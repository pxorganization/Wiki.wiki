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




Για να δουλεψει το .env αρχειο θελουμε το

`npm install dotenv` KAI `const dotenv = require('dotenv');`
`dotenv.config();`

Δημιουργια αρχειου .gitignore

γραφουμε μεσα .env για να το παραληψει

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
