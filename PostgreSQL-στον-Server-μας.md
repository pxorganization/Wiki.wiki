**PostgreSQL στον Server μας**

## PostgreSQL σε Docker Container





























Postgres came up with another authentication that we can use to replace md5 called scram-sha-256. This is the most secure cryptographic hashed function which prevents password sniffing and supports storing passwords.

How we can check which encryption method we are using?

`show password_encryption ;`

**Για δημιουργια id φροντίζουμε να έχει: NOT NULL, SERIAL , PRIMARY KEY**