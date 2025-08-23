_(don't confuse this with the "Development" page)_

> [!IMPORTANT]
> tl;dr:
>
> To deploy:
> - Press "Actions" at the top bar.
> - On the left click "Compile and deploy to server".
> - At the top of the list of previous workflow runs, click on the "Run workflow" button.
> - In the dropdown that appears, click the green "Run workflow" button.
> - Wait for the new workflow to appear and finish.
> - Restart the Node.js app in cPanel, just in case (sometimes it will still run old code for some reason).
> - The first time the page loads might take a while.

In most situations, when you want to deploy a project to cPanel, you:
- log into cPanel
- press the "Git Version Control" button
- pull the Github repository
- press "Deploy HEAD commit"

The last step actually requires you to write a `.cpanel.yml` file, which is mostly just a YAML file listing down some Linux commands to copy files from your cloned repo (usually `repositories/project_website`) over to your deployment location (usually `domains/project_website`).

However, this repo doesn't actually contain a `.cpanel.yml`. This is because we are dealing with TypeScript and we have to compile the files before we get the server to use the resulting JS code.

The way this is done is rather cumbersome, but I've automated all of it so you can deploy with a button click.

# Github Actions
Remember that `.cpanel.yml` is a list of commands that tell cPanel how to deploy your repository. Github has Github Actions, which is a similar concept: you can specify a list of commands and it will do whatever you tell it to. More specifically, it allocates a random computer (server) they own temporarily to run the scripts you wrote.

## Usage
To use it, click on the "Actions" button on the top, then on the left click "Compile and deploy to server". Now at the top of the list there's a "Run workflow" button, click it and press the green "Run workflow" button.

## How it works.

In this case I told it to:
- set up Node.js 18
- compile the TypeScript and SCSS code
- delete all unneeded files, including the original TypeScript and SCSS source files (this means files like .gitignore and flake.nix are not deployed)
- copy the files to the server via SSH.

SSH, or Secure SHell, is basically a way you can get terminal access to a remote server on your own computer. In this case, I give the allocated server access to the cPanel server and tell it to copy the files over.

To set up SSH, you need to get cPanel to make a new pair of _keys_. Keys come in pairs: the _public_ key and the _private_ key. The server holds the public key while the machine trying to access the server holds the private one.

Once done, we can tell an SSH client (like the built-in `ssh` command in Linux or macOS, or PuTTY for Windows) to use the private key to access the cPanel server. We need to tell it the following things:
- `SSH_HOST`, the domain name or IP address of the server
- `SSH_USERNAME`, the user you log in as on the cPanel terminal
- `SSH_PRIVATE_KEY`, the generated private key
- `SSH_PASSPHRASE`, an additional passphrase used when generating the public and private keys and is needed for authentication
- `SSH_SERVER_DEPLOYMENT_PATH`, the directory to copy to on the cPanel server

The usual syntax to use your terminal to access the cPanel terminal is `ssh -i ~/.ssh/your_secret_key_file username@ip_address` on Linux (and probably also macOS), assuming you downloaded the private key and saved it to `~/.ssh/your_secret_key_file`.

All of these variables are used by the Github Actions script (in `.github/workflows/` by the way) and are stored as secrets under Settings > Secrets and variables > Actions secrets. This means that you can only change them, not view them.