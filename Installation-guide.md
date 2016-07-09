### Development Setup
#### Install Node.js
Check [the Node.js download page](https://nodejs.org/en/download) to install it, or use [nvm](https://github.com/creationix/nvm) ([nvm-windows](https://github.com/coreybutler/nvm-windows) for Windows OS) to manage your Node.js versions easy.

#### Dependencies
Installing Grunt and Bower as globals allows us to access them from the CLI. To install them run `npm install -g grunt-cli bower`.

To get the project dependencies run `npm install` and `bower install`.

#### Database configuration
Check [the MongoDB installation guide](https://docs.mongodb.org/manual/installation)

Running `mongo localhost:27017/nodetomation-db environment/nodetomation-db.nosql-js` will add some example data, including an 'admin' user with password 'admin'.

You can use it as it is or make a new configuration based on this one.

#### Install Standard Firmata in your Arduino
If you are not sure if your board already has Standard Firmata on it you can follow [this guide](http://www.instructables.com/id/Arduino-Installing-Standard-Firmata) to install it, skipping the testing step if you want to test it with Nodetomation directly.

### Production Setup
#### OS
Nodetomation will support every [Johnny-Five platform](http://johnny-five.io/platform-support/), but for now we target the [Raspbian](https://www.raspberrypi.org/downloads/raspbian) distribution with just one Arduino board.

[This guide](https://www.raspberrypi.org/documentation/installation) will help you on installing it. You will also want to check [this article](http://elinux.org/RPi_raspi-config#expand_rootfs_-_Expand_root_partition_to_fill_SD_card) to expand your file system to fill the SD card.

Once installed:
- Connect a keyboard/mouse and a wifi dongle and a HDMI screen.
- [Connect your Raspberry Pi to the network](https://www.raspberrypi.org/documentation/configuration/wireless).
- Run `sudo raspi-config`.
- Change the user password.
- Change `Boot options` if you want to change to desktop or console.
- Change `Internationalisation Option` to the proper ones.
- Enable the camera if you have a Raspberry camera and want to use the camera feature (WIP).
- If you want to access the Raspberry remotely through SSH, make you sure SSH is enabled In `Advanced Options`.

#### Install Node.js
Check [this article](https://learn.adafruit.com/node-embedded-development/installing-node-dot-js) to install Node.js in your Raspberry Pi.

#### Install MongoDB
1. `apt-get install git`
2. `git clone https://github.com/svvitale/mongo4pi`
3. `cd mongo4pi`
4. `./install.sh`
5. `cd ..`
6. `rm -rf mongo4pi/`

#### Clone Nodetomation and install its dependencies
1. `cd /opt`
2. `sudo mkdir nodetomation`
3. `chown pi nodetomation` // Replacing `pi` with your username if you want to avoid using the default one
4. `git clone https://github.com/paguillama/nodetomation.git`
5. `cd nodetomation`
6. `git checkout tags/versionNumber` // Replacing `versionNumber` with the version you want to install
7. As Minibian doesn't have the `make` command installed as default and `node-gyp` uses it, run `apt-get install build-essential` to install it if you use this OS.
8. `npm install --production`

#### Pm2 setup
1. Run `npm install pm2 -g` // Probably you have to run it with `sudo`.
2. Change the ecosystem.json file keys to the proper ones. 
3. Just to test if everything is alright try running the application manually with `pm2 start ecosystem.json`.
3. Check [this article](http://pm2.keymetrics.io/docs/usage/startup/) to run the application on every reboot.

#### Authentication setup
Once we checked the application is running with pm2, we have to add our admin user. To do that run `pm2 restart nodetomation -- --add-admin`.

The `--add-admin` parameter will add the admin user only if there are no users in the users storage.

#### Deploy
Check the `environment/deployScript.sh` bash script to deploy new versions of Nodetomation.

#### Port redirection
Instead of giving root permissions to this application to listen at the 80 port, you can [redirect from port 80 to 3000](http://stackoverflow.com/questions/16573668/best-practices-when-running-node-js-with-port-80-ubuntu-linode#16573737)
