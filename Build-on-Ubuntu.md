Here the steps to build on Ubuntu:

## Requirements ##

# installing nodejs and gyp utility to build extensions
- Install NodeJS: `sudo apt-get install nodejs npm`
- Install Node-gyp: `sudo npm install node-gyp -g`
- Install Mocha: `sudo npm install mocha -g`
- Install Cmake: `sudo apt-get install cmake cmake-curses-gui g++ build-essential`

# ------------------------------------
git clone --recursive https://github.com/erossignon/node-occ.git
cd node-occ
sh prepare_build.sh
npm install
node-gyp configure
node-gyp build
mocha

cd sample
npm install
node app.js