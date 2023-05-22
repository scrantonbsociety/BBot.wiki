## Notes
This guide serves as setup instructions for setting up your own development environment on a windows machine to make it easier to contribute to the project

Instructions for setting up docker desktop and installing psql on your system will likely be different if you are on linux or macos.

These steps are in the order that you should complete them in although some steps may be able to be completed in a different order.

Depending on what you already have installed on your system you might be able to skip certain steps

It is also possible to setup your development environment without the use of docker however I found it the most continent way to complete the project
## Table of Contents
 - [Setup Docker Desktop](#Setup-Docker-Desktop)
 - [Setup PSQL](#setup-psql)
 - [Setup Python](#setup-python)
 - [Setup Github Desktop](#setup-github-desktop)
 - [Cloning the repository](#cloning-the-repository)
 - [Setup VScode](#Setup-VScode)
 - [Install Pip Requirements](#install-pip-requirements)
 - [Getting discord bot token](#getting-discord-bot-token)
 - [Running Postgres Server](#running-postgres-server)
 - [Adding the bot to your Server](#adding-the-bot-to-your-server)
 - [Getting your discord user ID](#getting-discord-bot-token)
 - [Configuring the Bot](#configuring-the-bot)
 - [Running the bot](#running-the-bot)

 # Setup Docker Desktop
 - Ensure you have WSL installed on your system.  If you don't have WSL installed follow [this](https://learn.microsoft.com/en-us/windows/wsl/install) guide
 - Download docker desktop from [this](https://www.docker.com/products/docker-desktop/) link
 - Run the exe file and follow the prompt.
   - If it asks you for an account you don't need to provide one
   - It may ask if you would like to run docker desktop on startup. You can disable this if you like
 - Verify docker desktop is functioning by running the ```docker``` from command line
 - You should see a list of all the command line arguments for the docker program
   - if you get something like ```error connecting to docker``` then search for docker desktop on the start menu and run it.
# Setup PSQL
 - Download the postgres installer from [this](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads) link
 - When you get to the select components tab deselect everything except the psql client tools
 - Make note of the installation directory it is usually located at ```C:\Program Files\PostgreSQL\15```
 - Attempt to run the psql command from command prompt.  It should attempt to connect to the local server and eventually timeout
    - If you get ```command not found``` you need to add psql to your path
    - Navigate to the bin folder in file explorer your installation path.  It should be at ```C:\Program Files\PostgresSQL\15\bin```
    - This folder should contain a lot of different programs.  Confirm that the ```psql.exe``` program is in the folder
    - Copy the path from the top of the file explorer window and save it for later
    - Search in the start menu for ```edit the system environment variables```
    - Click the ```environment variables``` option from the menu
    - Locate the ```system variables``` list and click on the path option
    - Click the edit button below the ```system variables``` list
    - Click add and paste in the saved bin folder path from earlier.
    - Click save done and apply.
    - Confirm that you are able to run the ```psql``` command from a new cmd window 
      - **If you already have cmd open close it and open it again** 
      - **If you are using cmd through vscode close vscode and open it again**
# Setup Python
 - Download python from [this](https://www.python.org/downloads/) link
 - Go through the python installation program making sure to check ```install python to system path``` so that python is accessible from the terminal
 - Check to make sure you can run python from the command line terminal.  If it opens the microsoft store or gives a command not found error go through the installer again making sure to select the ```install python to system path``` option
# Setup Github Desktop
 - Use [this](https://desktop.github.com/) link to download the github desktop installer
 - Go through the installation steps to install github desktop on your machine
 - Open github desktop and login with your github account
# Cloning the Repository
 - Locate the folder on your system that you want to install the system to. You do not need to create a project folder as it will be created for you.
 - Once inside the folder open up a new command prompt window and type ```cd {path name}```.
    - Command prompt can be opened by searching ```cmd``` on your start menu
    - You can get the path name by opening file explorer and clicking on the path at the top of the file explorer window. It should then copy the text and allow you to copy and paste it into command prompt
    - If the directory you are trying to switch to is located on another drive you may need to run ```{drive letter name}:``` **Ex:** ```Z:```
  - Then execute ```git clone {repo link}``` inside the command prompt window
    - In most cases this will be ```git clone https://github.com/scrantonbsociety/BBot.git```
  - **IMPORTANT**: Change your default branch to the one you will be developing code for
    - Execute ```git checkout {branch name}```
      - **Ex:** ```git checkout dev```
# Setup VScode
 - If you have not already download vscode from [this](https://code.visualstudio.com/download) link
 - Launch vscode and click open folder and locate the project directory
 - Then select the terminal option from above and click new terminal
 - By default the terminal opened will be in powershell
   - You can change this by following the solution outlined in [this](https://stackoverflow.com/questions/72237050/change-default-terminal-in-vs-code-to-cmd) stack overflow post
# Install Pip Requirements
 - Execute ```pip install -r requirements.txt``` from inside the project repository
# Getting discord bot token
 - Click [this](https://discord.com/developers) to access the discord developer panel
 - Click New Application in the upper left corner
 - Click the copy button under ```Application ID``` and keep it in a safe place. You will need this later.
 - Click ```Bot``` from the left side panel
 - Click reset token button next to the bot icon and copy the bot token to a safe location. You will need it later
   - If you would like here is where you would change the bot icon
 - Scroll down to ```Privileged Gateway Intents``` and enable ```Preciense Intent``` ```Server Message Intent``` and ```Message Content Intent```
 - Click the save changes button at the bottom of the screen
# Running Postgres Server
 - Open terminal inside the project directory
 - Open the postgres directory inside terminal
   - You can use the built in terminal inside vscode
   - To change to the postgres directory when you are inside the project directory type ```cd postgres```
 - Once inside the postgres directory run the ```start.bat``` file
   - It should download the postgres server automatically if you do not already have it installed
   - If you get an error like ```unable to connect to docker daemon``` search for the docker desktop application in your start menu and run it from there.
 - Then run the ```connect.bat``` file and confirm that you can connect to the server
 - **Notes and useful info:**
   - The server must be running before you start the bot. Otherwise the bot will throw a connection error
   - You should stop the server when you are not using it.
     - To stop the server press ```ctrl c ``` when inside the terminal running the server
     - If you close the terminal while the server is running the server will continue to run in the background. To stop the server you would have to enter the docker desktop application and stop the server.
# Adding the bot to your server
 - Find or create a discord server that you would like to use for testing your bot
   - You must have admin permissions and thus the ability to add discord bots
 - Replace your bot ID with the bot ID from earlier in the URL below
 ```
 https://discord.com/oauth2/authorize?client_id=INSERT_CLIENT_ID_HERE&scope=bot&permissions=1099511627775
 ```
  - Copy the URL into the browser
  - Select the server you would like to invite from the dropdown and click add
  - Confirm that the bot has joined the discord server
  - Create a "work" channel and copy the channel ID. Keep this value in a safe place as you will need it for later.
    - If you do not see the copy channel ID option you need to enable developer mode in your discord settings
      - To do this click the cog under your discord username and click the advanced option from the sidebar
      - Then click the enable developer options
      - Now you should be able to see the copy channelID option
# Getting your discord user ID
 - Locate your name in any server
 - Right click and select copyID
 - Keep this value in a safe place you will need it for later.
# Configuring the bot
 - Copy the ```auth.config``` file from the postgres directory into the root project directory
 - Replace ```"PUT DISCORD BOT TOKEN HERE"``` with your discord bot token from the guide. (make sure you include the quotes)
 - Make a copy of the ```bot.configexample``` from the root of the project directory and rename it to ```bot.config```
 - Add your own work channel ID to the work channels list inside the config file
   - If you do not want to specify a work channel remove the text between the 2 square brackets so that it is just an empty list
     - **Ex:** ```"workChannels":[]```
 - Add your discord account ID to the owners list to give yourself owners permission
   - If you do not want to specify a bot owner (although it is recommended that you do) you can also make the list empty
# Running the bot
 - First ensure that you have the postgresql server running
   - If it is not running run the ```start.bat``` file from inside the postgres directory
 - Run the command ```python bot.py``` from within the project directory
   - Confirm that the bot is able to connect to discord successfully and that it is shown as online inside the server directory
 - Sync the discord bot commands with the client
   - If you have not ran a sync yet you need to run the ```.forcesync``` command
   - If you have ran the bot previously you can run the ```/sync``` command
   - Both of these commands require that you are the bot owner so if you have not listed yourself as a bot owner you should do that
 - Press ```ctrl R``` when you have your discord client open to restart it and reload the discord client and reload the discord commands
 - Run a test command like ```/ping``` to verify that the discord bot is functioning
 - **Congratulations!** You have successfully configured and ran the discord bot