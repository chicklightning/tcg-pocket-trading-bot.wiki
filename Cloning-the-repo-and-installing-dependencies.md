# Installing dependencies
You will need to install the following major dependencies to get started:
1. [Git](https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Cloning-the-repo-and-installing-dependencies#installing-git)
2. [Node.js](https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Cloning-the-repo-and-installing-dependencies#installing-nodejs)
3. [PostgreSQL](https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Cloning-the-repo-and-installing-dependencies#installing-postgresql)
4. [Discord](https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Cloning-the-repo-and-installing-dependencies#installing-discord)

It's also recommended that you install GitHub Desktop if you're unfamiliar with Git. The section on cloning the repository will assume you are using this program to do this.

## Installing Git
To install Git, you can follow their instructions [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) or go directly to their [Downloads](https://git-scm.com/downloads) page. Use all of the default setup options during installation.

### About Git
Git is used for version control, meaning that it's for tracking all of the changes made to files in a project. It's the backbone technology for GitHub, where this project is hosted. We will be using it to create a local copy of the files in this repository, and to grab changes to the files as the project is updated.

---

## Installing Node.js
To install Node.js, go to their [Downloads](https://nodejs.org/en/download) page. If you're on Windows, I would recommend downloadingtheir Windows installer (.msi). Use all of the default setup options during installation.

### About Node.js
Node.js is the framework used to create this project. It lets us create a project using JavaScript and helps us easily manage our libraries and dependencies.

---

## Installing PostgreSQL
To install PostgreSQL, go to their [Downloads](https://www.postgresql.org/download/) page. Use all of the default setup options during installation EXCEPT do **not** opt to run Stack Builder after installation is finished. **IMPORTANT**: When prompted to create a superuser password, be sure to save this password somewhere. It will ensure you have access to all databases created locally!

### About PostgreSQL
PostgreSQL (also written often as Postgres) is the database system. It's what we use to read and write information to our own database so we can persist data between sessions of the bot running (i.e. if the bot breaks and needs to be restarted, we can still see which users need certain cards without losing data). It helps us query for this information efficiently.

---

## Installing Discord
You probably have Discord installed already, but if you don't, you can download the installer [here](https://discord.com/download).

### About Discord
Discord is a VOIP (Voice Over IP) application that lets users communicate via text messages or voice/video calls. It provides a host of APIs that allow people like me to build bots like this. Bots can then read your messages or command requests and then respond to you via the app.

---

## Installing GitHub Desktop
Go to the [Download](https://desktop.github.com/download/) page. Install with all of the default setup options.

### About GitHub Desktop
This provides a nice user interface for us to clone the repository and update it when necessary instead of needing to use Git commands in the Command terminal.

# After installation
After installing every dependency, it is **highly** recommended that you restart your computer. Many of these programs, when installed, change an environment variable on your computer called "PATH". This allows us to call these programs in the Command terminal from anywhere, rather than using the programs where they are located.

# Cloning the repository
You will need to:
1. Create a GitHub account [here](https://github.com/signup) (if you don't have one)
1. Sign in to this account on GitHub Desktop
1. Go to the main page for this repository [here](https://github.com/chicklightning/tcg-pocket-trading-bot)
1. Under the button "Code", select "Open with GitHub Desktop" (see image below)
1. Choose a place to save the code to your computer that you can easily access later

<img width="683" alt="image" src="https://github.com/user-attachments/assets/6fa94fbb-e613-490e-98d8-1d1e60661749" />

# Next steps
Now you're done setting up the initial dependencies and downloading the bot code! For the next step, go to [Creating your bot in the Discord Developer Portal](https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Creating-your-bot-in-the-Discord-Developer-Portal).