Now it's time for us to set up a local Postgres database so we can store user data, cards and trades.

1. Open pgAdmin 4 (this is the user interface that lets us interact with locally-stored databases)
1. Set a master password
    - **IMPORTANT**: Like your superuser password, be sure to save this somewhere so you can access it again later if needed.
1. Enter the superuser password to connect to your PostgreSQL server when prompted; opt to save the password and press "Ok"
1. Right-click the line "Databases" and select "Create" then "Database..."
    - <img width="220" alt="image" src="https://github.com/user-attachments/assets/ee755ab7-7022-4b7f-bdc4-688278306e53" />
1. Name the database "tcg-pocket-dev", like the name in the screenshot above
    - You can choose a different owner for this database other than "postgres" if you want; I created a new owner with a different password and assigned that owner to this database. But this is not necessary.
1. Select "Save"

You have now set up your database that our bot will connect to!

# Next steps
Next, you will want to [set up your environment variables for the project](https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Setting-up-your-PostgreSQL-database).
