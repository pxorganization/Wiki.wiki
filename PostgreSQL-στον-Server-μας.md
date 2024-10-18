## PostgreSQL σε Docker Container

Πρέπει να δημιουργήσουμε ένα Docker Compose αρχείο που περιλαμβάνει την τελευταία έκδοση του PostgreSQL και volumes για την αποθήκευση των δεδομένων:

`docker-compose.yml`

~~~
services:
  postgres:
    image: postgres:latest  # Χρήση της τελευταίας έκδοσης του PostgreSQL
    container_name: postgres_container
    restart: always  # Επαναφορά του container αν πέσει
    environment:
      POSTGRES_USER: myuser  # username
      POSTGRES_PASSWORD: mypassword  #  password
      POSTGRES_DB: mydatabase  # Δημιουργία αρχικής βάσης δεδομένων
    volumes:
      - pgdata:/var/lib/postgresql/data  # Χρήση volume για αποθήκευση δεδομένων
    ports:
      - "5432:5432"  # Map τοπική πόρτα 5432 με την πόρτα του container

volumes:
  pgdata:
    driver: local  # Αποθήκευση τοπικά στο σύστημά σου

~~~

Δημιουργούμε ένα volume (pgdata) για να αποθηκεύουμε μόνιμα τα δεδομένα της βάσης στον φάκελο `/var/lib/postgresql/data`

Τρέχουμε `docker-compose up -d` στον φάκελο που φτιάξαμε το αρχείο.

***

## Tips
Postgres came up with another authentication that we can use to replace md5 called scram-sha-256. This is the most secure cryptographic hashed function which prevents password sniffing and supports storing passwords.

How we can check which encryption method we are using?

`show password_encryption ;`

**Για δημιουργια id φροντίζουμε να έχει: NOT NULL, SERIAL , PRIMARY KEY**

~~~
users table:
id (primary key)
username
άλλα πεδία...

api_keys table:
id (primary key)
user_id (foreign key που αναφέρεται στον πίνακα users στο id)
api_key
created_at
expires_at

Για να επιλέξεις τον χρήστη με το id = 3 και να εκτυπώσεις το API key του, μπορείς να χρησιμοποιήσεις το παρακάτω query:

SELECT users.id, users.email, apikeys.api_key, apikeys.created_at
FROM users
JOIN apikeys ON users.id = apikeys.user_id
WHERE users.id = 3;
~~~

***

~~~
Δημιουργία Αυτόνομου Sequence
Για να διορθώσουμε αυτό το ζήτημα, πρέπει να βεβαιωθούμε ότι ο πίνακας api_keys χρησιμοποιεί το δικό του, ξεχωριστό sequence για τη δημιουργία των id. Παρακάτω είναι τα βήματα για να το κάνεις αυτό μέσα από το pgAdmin ή μέσω SQL.

Βήμα 1: Δημιουργία Νέου Sequence
Αρχικά, θα πρέπει να δημιουργήσεις ένα νέο sequence το οποίο θα χρησιμοποιηθεί αποκλειστικά από τον πίνακα api_keys.

sql
Copy code
CREATE SEQUENCE api_keys_id_seq
    START WITH 1
    INCREMENT BY 1
    OWNED BY api_keys.id;
Αυτό το sequence θα ξεκινάει από το 1 και θα αυξάνεται κατά 1 για κάθε νέα εγγραφή στον πίνακα api_keys.

Βήμα 2: Σύνδεση του Sequence με τον Πίνακα api_keys
Τώρα, πρέπει να βεβαιωθείς ότι η στήλη id στον πίνακα api_keys χρησιμοποιεί το νέο sequence που δημιούργησες:

sql
Copy code
ALTER TABLE api_keys ALTER COLUMN id SET DEFAULT nextval('api_keys_id_seq');
Αυτό το βήμα διασφαλίζει ότι κάθε φορά που εισάγεται μια νέα εγγραφή στον πίνακα api_keys, η στήλη id θα χρησιμοποιεί το νέο sequence.

Βήμα 3: Έλεγχος και Διόρθωση της Ακολουθίας
Αν υπάρχουν ήδη εγγραφές στον πίνακα api_keys, πρέπει να διασφαλίσεις ότι το sequence ξεκινά από τον σωστό αριθμό. Μπορείς να ενημερώσεις το sequence ώστε να συνεχίσει από τον επόμενο αριθμό που είναι διαθέσιμος στον πίνακα:

sql
Copy code
SELECT setval('api_keys_id_seq', (SELECT MAX(id) FROM api_keys));
Αυτό το query θα ενημερώσει το sequence να ξεκινήσει από τον μεγαλύτερο αριθμό id που υπάρχει ήδη στον πίνακα api_keys.

Έλεγχος στο pgAdmin
Μπορείς επίσης να κάνεις τα παραπάνω βήματα μέσα από το pgAdmin:

Πήγαινε στην καρτέλα "Sequences" και δημιούργησε ένα νέο sequence όπως περιγράφηκε παραπάνω.
Στη συνέχεια, επεξεργάσου τον πίνακα api_keys και βεβαιώσου ότι η στήλη id χρησιμοποιεί το νέο sequence.
~~~

~~~
Στο pgAdmin, η καρτέλα για τα sequences μπορεί να βρεθεί μέσα στη δομή της βάσης δεδομένων που χρησιμοποιείς. Ακολουθήστε τα παρακάτω βήματα για να τη βρεις:

Άνοιξε το pgAdmin και συνδέσου στον server όπου είναι αποθηκευμένη η βάση δεδομένων σου.

Στο αριστερό μενού, βρες το Database που χρησιμοποιείς. Συνήθως, θα έχεις μια δομή σαν την εξής:

Servers
Your Server Name
Databases
Your Database Name
Κάνε κλικ στο όνομα της βάσης δεδομένων που χρησιμοποιείς για να επεκτείνεις τη δομή της.

Στη συνέχεια, βρες και κάνε κλικ στο φάκελο που λέει Schemas. Από προεπιλογή, το κύριο schema είναι το public.

Κάνε κλικ στο schema public για να δεις περισσότερες επιλογές.

Μέσα στο schema public, θα δεις έναν φάκελο που λέει Sequences. Αυτός ο φάκελος περιέχει όλα τα sequences που έχουν δημιουργηθεί για αυτή τη βάση δεδομένων.

Κάνε δεξί κλικ στον φάκελο Sequences και επίλεξε Create > Sequence για να δημιουργήσεις ένα νέο sequence ή κάνε κλικ σε ένα υπάρχον sequence για να το επεξεργαστείς.
~~~