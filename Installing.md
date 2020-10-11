# Installing TDUF

This article is intended to users, not developers.

## Pre-requisites
- Machine: Multicore processor, at least 4Gb of RAM. (For information TDUF runs at reasonable speed on a '2009 laptop).
- Operating System: 64-bit Windows 7 and newer, 64-bit Linux (Ubuntu, Mint...)
- TDUF relies on TDUMT, so the latter must be able to run without errors on Windows (Linux will require *mono-complete* package to be installed)
- Java Runtime Environment, see below.

### Java
JREs 8 to 10 are supported, they need to include JavaFX packages. More recent versions don't bring all the required components - so use them at your own risk and don't report errors.

Either you'll install JRE from Oracle web site, either you may drop a portable Java zip specially crafted for TDUF:

- For Windows: https://bit.ly/2yOta0C
- And Linux: https://bit.ly/3dfBRzL

Official download only requires to run install and all will be set up for you; concerning portable distributions, you'll have to extract archive to **(tduf directory)\tools\jre** directory to be taken into account.

## Install steps
1. Extract downloaded zip archive to location of your choice
2. You're good to go!