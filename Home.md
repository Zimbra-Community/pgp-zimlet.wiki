# Sysadm read-me:

README.md in https://raw.githubusercontent.com/barrydegraaff/pgp-zimlet/master/README.md[https://raw.githubusercontent.com/barrydegraaff/pgp-zimlet/master/README.md]

***

# Dev read-me:

git clone this project then copy paste the source files to /opt/zimbra.zimlets-deployed/_dev/tk_barrydegraaff_zimbra_openpgp/

The zip file contains files that have '_dev/' removed from them, so you cannot unzip en paste to _dev.

OpenPGP.js
We use a non-minified version that is build from source using dist/openpgp.js:

To build new version:
npm install && npm test
