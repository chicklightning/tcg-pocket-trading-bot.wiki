# Table of Contents
* [Home][home]
  * [Updating or fixing the wiki][fixwiki]
* [User manual][usermanual]
    * [Slash commands][slashcommands]
      * [/add-cards][addcards]
      * [/remove-cards][removecards]
      * [/get-cards][getcards]
      * [/start-trade][starttrade]
      * [/get-open-trades][gettrades]
      * [/offer-card][offercard]
      * [/complete-trade][completetrade]
      * [/cancel-trade][canceltrade]
      * [/help][help]
* [Set up your own bot][setup]
  * [Introduction][intro]
    * [Risks of running your own bot locally][risks]
  * [Cloning the repo and installing dependencies][clonerepo]
    * [Installing dependencies][installdeps]
    * [After installation][afterinstall]
    * [Cloning the repository][clonerepos]
  * [Creating your bot in the Discord Developer Portal][discorddevportal]
    * [Setting up your bot in Discord][discordbot]
    * [Adding your bot to servers][addbot]
  * [Setting up your PostgreSQL database][postgres]
  * [Setting up your project environment variables][envvariables]
    * [Create .env file][createenv]
    * [Grab Discord token and client ID][discordtoken]
    * [Add Postgres connection information][postgrestoken]
  * [Running the bot locally][runlocal]
    * [Install node_modules][nodemodules]
    * [Create database tables and scrape cards][dbtables]
    * [Register bot commands][registercommands]
    * [Run the bot][runbot]

[home]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki
[fixwiki]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki#updating-or-fixing-the-wiki
[setup]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Set-up-your-own-bot
[intro]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Introduction-to-setting-up-your-own-bot
[risks]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Introduction-to-setting-up-your-own-bot#risks-of-running-your-own-bot-locally
[risksresources]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Introduction-to-setting-up-your-own-bot#resources
[riskssecurity]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Introduction-to-setting-up-your-own-bot#security
[clonerepo]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Cloning-the-repo-and-installing-dependencies
[installdeps]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Cloning-the-repo-and-installing-dependencies#installing-dependencies
[installgit]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Cloning-the-repo-and-installing-dependencies#installing-git
[aboutgit]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Cloning-the-repo-and-installing-dependencies#about-git
[installnode]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Cloning-the-repo-and-installing-dependencies#installing-nodejs
[aboutnode]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Cloning-the-repo-and-installing-dependencies#about-nodejs
[installpostgres]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Cloning-the-repo-and-installing-dependencies#installing-postgresql
[aboutpostgres]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Cloning-the-repo-and-installing-dependencies#about-postgresql
[installdiscord]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Cloning-the-repo-and-installing-dependencies#installing-discord
[aboutdiscord]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Cloning-the-repo-and-installing-dependencies#about-discord
[installgithub]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Cloning-the-repo-and-installing-dependencies#installing-github-for-desktop
[aboutgithub]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Cloning-the-repo-and-installing-dependencies#about-github-for-desktop
[afterinstall]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Cloning-the-repo-and-installing-dependencies#after-installation
[clonerepos]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Cloning-the-repo-and-installing-dependencies#cloning-the-repository
[discorddevportal]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Creating-your-bot-in-the-Discord-Developer-Portal
[discordbot]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Creating-your-bot-in-the-Discord-Developer-Portal#setting-up-your-bot-in-discord
[addbot]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Creating-your-bot-in-the-Discord-Developer-Portal#adding-your-bot-to-servers
[postgres]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Setting-up-your-PostgreSQL-database
[envvariables]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Setting-up-your-project-environment-variables
[createenv]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Setting-up-your-project-environment-variables#create-env-file
[discordtoken]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Setting-up-your-project-environment-variables#grab-discord-token-and-client-id
[postgrestoken]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Setting-up-your-project-environment-variables#add-postgres-connection-information
[runlocal]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Running-the-bot-locally
[nodemodules]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Running-the-bot-locally#install-node_modules
[dbtables]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Running-the-bot-locally#create-database-tables-and-scrape-cards
[registercommands]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Running-the-bot-locally#register-bot-commands
[runbot]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/Running-the-bot-locally#run-the-bot
[usermanual]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/User-manual
[slashcommands]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/User-manual#slash-commands
[addcards]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/User-manual#add-cards
[removecards]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/User-manual#remove-cards
[getcards]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/User-manual#get-cards
[starttrade]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/User-manual#start-trade
[gettrades]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/User-manual#get-open-trades
[offercard]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/User-manual#offer-card
[completetrade]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/User-manual#complete-trade
[canceltrade]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/User-manual#cancel-trade
[help]: https://github.com/chicklightning/tcg-pocket-trading-bot/wiki/User-manual#help