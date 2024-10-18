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
