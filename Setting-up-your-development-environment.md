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
 - Setup Github Desktop
 - Cloning the repository
 - Install Pip Requirements
 - Getting bot token
 - Modifying config files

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
    - Confirm that you are able to run the ```psql``` command from a new bash window 
      - **If you already have bash open close it and open it again** 
      - **If you are using bash through vscode close vscode and open it again**
# Setup Python
 - Download python from [this](https://www.python.org/downloads/) link
 - Go through the python installation program making sure to check ```install python to system path``` so that python is accessible from the terminal
 - Check to make sure you can run python from the command line terminal.  If it opens the microsoft store or gives a command not found error go through the installer again making sure to select the ```install python to system path``` option
