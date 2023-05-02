## Notes
This guide serves as setup instructions for setting up your own development environment on a windows machine to make it easier to contribute to the project

Instructions for setting up docker desktop and installing psql on your system will likely be different if you are on linux or macos.

These steps are in the order that you should complete them in although some steps may be able to be completed in a different order.

Depending on what you already have installed on your system you might be able to skip certain steps

It is also possible to setup your development environment without the use of docker however I found it the most continent way to complete the project
## Table of Contents
 - [Setup Docker Desktop](#Setup-Docker-Desktop)
 - [Setup PSQL](#setup-psql)
 - Setup Python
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
 - Verify docker desktop is functioning by running the following command from command line
 ```
docker
```
 - You should see the help command
   - if you get something like ```error connecting to docker``` then search for docker desktop on the start menu and run it.
# Setup PSQL
