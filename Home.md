# how to install nodejs on ubunut 14.04
Find a good way to reinstall nodejs on ubunut 14.04 from * http://www.hostingadvice.com/how-to/install-nodejs-ubuntu-14-04/
# Thanks for Jacob Nicholson,it helped me a lot!!!
Node.js, a JavaScript-based platform, is an increasingly popular, lightweight, and efficient option for developers. It allows coders to use JavaScript on both the front-end and the back-end thanks to Google’s awesome V8 engine.
## Before You Get Started: Remove Old Node Package to Avoid Conflicts
On Ubuntu, the Node.js package has a similar name to the older version, Node. The latter is an amateur packet radio program you can more than likely remove.

If you already have Node installed, you might want to remove it. Some Node.js tools might execute Node.js as Node instead of Node.js, causing conflicts.

You can look for and remove the Node package by executing these commands in a terminal. To access a terminal, navigate through the desktop menu:
Applications → Accessories → Terminal

Run this command and if it says install in the right column, Node is on your system:
     
$ dpkg --get-selections | grep node
    
 ax25-node                                       install

 node                                            install

If you found the old Node package installed, run this command to completely remove it:

$sudo apt-get remove --purge node

## Install Node.js with Standard Binary Packages
Go to the official Node.js download page and download either the 32-bit or 64-bit Linux binary file, depending on your system type.

You can determine the CPU architecture of your server with these commands:_****_
  
  * $ getconf LONG_BIT

    64
   
 * $ uname -p

x86_64

You can download the file from the browser or from the console. The latter is shown below (Note: the specific Node.js version might be different for you):
  
  $sudo wget https://nodejs.org/dist/v4.4.4/node-v4.4.4-linux-x64.tar.xz

To make sure you can unpack the file, install xz-utils:

$sudo apt-get install xz-utils

Next, execute the following command to install the Node.js binary package in /usr/local/:
    
$ sudo tar -C /usr/local --strip-components 1 -xJf node-v4.4.4-linux.x64.tar.xz

You should now have both Node.js and npm installed in /usr/local/bin. You can check this with:
    
$_ls -l /usr/local/bin/node_

$_ls -l /usr/local/bin/npm_