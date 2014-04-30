# Home (Preview)

Welcome to the pgp-zimlet wiki!
Currently the PGP Zimlet for Zimbra runs in dev mode, this because I still have to analyze the Zimbra Javascript optimizer (That breaks openpgp.js).

## To install
`
su zimbra 
cd /opt/zimbra/zimlets-deployed/ 
mkdir _dev 
cd _dev 
mkdir tk_barrydegraaff_zimbra_openpgp 
cd tk_barrydegraaff_zimbra_openpgp 
wget https://raw.githubusercontent.com/barrydegraaff/pgp-zimlet/master/test/tk_barrydegraaff_zimbra_openpgp/tk_barrydegraaff_zimbra_openpgp.xml
`