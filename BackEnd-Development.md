### Node.JS και Express.JS 

`sudo apt install nodejs` - Εγκατάσταση του Node.js;

`node -v` - Μας δείχνει την έκδοση που εγκαταστάθηκε ή είχαμε ήδη.

`sudo apt install npm` - Εγκατάσταση npm.

> Το npm (Node Package Manager) είναι ο διαχειριστής πακέτων για το Node.js. Χρησιμοποιείται για τη διαχείριση βιβλιοθηκών και πακέτων που μπορούμε να ενσωματώσουμε στο πρόγραμμά μας, διευκολύνοντας την ανάπτυξη εφαρμογών με έτοιμα πράγματα.

`npm install nodemon -g` - Εγκατάσταση nodemon.

> To nodemon είναι ένα εργαλείο που βοηθά στο develop με node js, κάνει restart το πρόγραμμά μας κάθε φορά που κάνουμε μια αλλαγή.

`nodemon app.js` - Τρέχουμε το αρχείο που θέλουμε με το nodemon μπροστά.









Για να δουλεψει το .env αρχειο θελουμε το

`npm install dotenv` KAI `const dotenv = require('dotenv');`
`dotenv.config();`

Δημιουργια αρχειου .gitignore

γραφουμε μεσα .env για να το παραληψει

_________________________________________________________________________________________________________




* Express is a web application framework for Node.js that is designed for building web applications and API’s.
* EJS is a simple templating language that lets you generate HTML markup with plain JavaScript. PUG is another good alternative that you can use.

`npm install express ejs`

* Run your project by simply doing.

`npm start`