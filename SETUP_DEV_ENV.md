# Quick Setup

A step by step guide to setup the dev environment.

OS: Ubuntu 24.04.4 LTS



## step 1: configure

Configure settings for the application and clients inside the `src/CoreIdentityServer/Config.cs` file.

And set the ASPNETCORE_ENVIRONMENT (& applicationUrl for Development environment only) in the `src/CoreIdentityServer/Properties/launchSettings.json` file.

These files are included in version control and it isn't necessary to change them unless you need to change the application or client settings.



## step 2: application secrets

Create new file `appsettings.[environment].json` according to your environment i.e., development, test or production. This new file should be based on the appsettings.json file and populate the key-values from protected sources. 

* Note: Any `appsettings.[environment].json` file must never be included in the source control. They contain critical information and secrets.



## step 3: signing key management

Download the RSA private key from protected source for the appropirate environment, rename it to remove the .txt extension and place it in `src/CoreIdentityServer/keys` directory.

* Note: The contents of this directory are git ignored. The highest level of security and awareness must be maitained dealing with this key. Information on how to create this key is in the confidential source record.



## step 4: install docker

Docker version: 5:29.7.1-1~ubuntu.24.04~noble

Run command `sudo bash .devcontainer/scripts/install/install_docker.sh` to install docker, add current user to the docker group and apply the change immediately.

Run `docker --version` to check if docker is installed.

Then verify that Docker is running with command
`sudo systemctl status docker`

If Docker is not running, start it manually:
`sudo systemctl start docker`

You can also run a hello-world container to verify installation with command

`sudo docker run hello-world`



## step 5: install devcontainers cli

Run command `sudo bash .devcontainer/scripts/install/install_devcontainer.sh` to install devcontainer.

Then run `source ~/.bashrc` to update the current terminal's $PATH and activate the devcontainer CLI.



## step 6: setup devcontainer env variables

Run the bash script generate_env_variables.sh with sudo.

`sudo bash .devcontainer/scripts/generate/generate_env_variables.sh`

This file must remain owned by the root user for read, write and execute permission
and the current user-group for read and write permission.

Running this file creates a `.env` file with the required information from the
`appsettings.Development.json` file.

Note, these two files should not be included in version control.



## step 7: setup pgadmin4 server connections

Run the bash script generate_pgadmin4_server_connections.sh with sudo.

`sudo bash .devcontainer/scripts/generate/generate_pgadmin4_server_connections.sh`

This file must remain owned by the root user for read, write and execute permission
and the current user-group for read and write permission.

Running this file creates a `servers.json` file with the required information from the
`appsettings.Development.json` file.

Note, these two files should not be included in version control.



## step 8: setup docker secrets

Run the bash script generate_secrets.sh with sudo.

`sudo bash .devcontainer/scripts/generate/generate_secrets.sh`

This file must remain owned by the root user for read, write and execute permission
and the current user-group for read and write permission.

Running this file creates docker secret files in the `.devcontainer/secrets` directory
with the required secrets from the `appsettings.Development.json` file.

Note, the contents of the directory `.devcontainer/secrets/` should not be included in version control.



## step 9: check interpolation of env variables

Run `docker compose config` inside the `.devcontainer` directory
and inspect the config to see if the environment variables are
interpolated correctly.



## step 10: devcontainer cli usage

Once you have setup the vscode devcontainer extension, and you have installed the devcontainer cli, run `devcontainer --help` to view all commands.

Create and run dev container: `devcontainer up`

Create and run dev container after deleting existing contianer: `devcontainer up --remove-existing-container`

Then attach to the container from the workspace directory in vscode.

Alternatively, you can also use "Reopen in container" from vscode.
