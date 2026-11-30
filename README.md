# SQL-NBA-POSTGRESQL

Create nba database using nba_api

## Packages

All needed packages are in file called *requirements.txt*. Use the following command to install:

`pip install -r requirements.txt`

## Create .env file

Create a file called `.env` at the project root. Paste and fill these variables:

```
POSTGRESQL_HOST=
POSTGRESQL_PORT=5432
POSTGRESQL_DATABASE=
POSTGRESQL_USERNAME=
POSTGRESQL_PASSWORD=
POSTGRESQL_SCHEMA=nba
```

## Students : import nba data

> This section describes how to import the NBA dataset into your own PostgreSQL database.

You will first set up your development environment, configure your database connection, and ensure that the required PostgreSQL tools are available. Then, you will run an import script to restore the NBA database and verify that the `nba` schema has been successfully created.

Let's start by cloning the code repository in VSCode:

- [ ] Open a *Vscode-python* service
- [ ] Open a terminal
  - `≡` ➡️ Terminal ➡️ New (shortcut: CTRL + ù)
- [ ] Clone this repository using *https*
- [ ] Open Folder of the cloned repository
  - `≡` ➡️ File ➡️ Open Folder (or using command: )`code-server SQL-NBA-POSTGRESQL`

Let's configure the system to install the necessary tools and connect to the database:

- [ ] Install needed packages
- [ ] Create and fill in `.env` file
- [ ] Check pg_restore version : `pg_restore --version`
  - It must be 17 or higher
  - If not: `sudo apt update` and `sudo apt install postgresql-client-17`

The configuration is complete; it's time to run the script to load the data :

- [ ] Run script `5_import_for_students.py`
- [ ] Check using cloudBeaver that the nba schema has been created in your database 

```mermaid
sequenceDiagram
    autonumber
    actor Etudiant
    participant VSCode
    participant S3
    participant PostgreSQL
    participant CloudBeaver

    Etudiant->>VSCode: Lance 5_import_for_students.py

    Note over VSCode: Script Python

    VSCode->>S3: Téléchargement de nba.dump
    S3-->>VSCode: Retour du dump
    Note over VSCode: Enregistrement local dans data/nba.dump

    VSCode->>PostgreSQL: Connexion à la base (en utilisant fichier .env)
    VSCode->>PostgreSQL: DROP puis CREATE SCHEMA nba
    Note over PostgreSQL: Schéma créé

    Note over VSCode: Exécution de pg_restore
    VSCode->>PostgreSQL: Restauration du dump
    Note over PostgreSQL: Tables crées
    PostgreSQL-->>VSCode: Fin de la restauration

    VSCode-->>Etudiant: Import terminé

    CloudBeaver->>PostgreSQL: Consultation du schéma
    PostgreSQL-->>CloudBeaver: Tables et données
```


## Teacher

1. Call nba_api to obtain the data, convert it to df, then insert it into the database.
2. Post processing to fix some issues
3. Generate a dump file
4. Upload this dump file to S3


### :construction: Using api

Objective : 

- Create and launch an api
- Students can use the `restore` endpoint with a body containing the database connection information 


run: `uvicorn src.wip.import_for_students_api:app --host 0.0.0.0 --port 5000`


call:

```
curl -X POST http://localhost:8000/restore \
  -H "Content-Type: application/json" \
  -d '{
    "PG_HOST": "postgresql-xxxxxx.user-yyyyy",
    "PG_PORT": 5432,
    "PG_DB": "defaultdb",
    "PG_USER": "admin",
    "PG_PASSWORD": "mypassword"
  }'
```