# Building OpenPGP.js
We use a non-minified version that is build from source using dist/openpgp.js this is done so we can track changes of OpenPGP.js in our own Github and avoid issues with Zimbra Javascript optimizer:

To build new version (you should not need to do this):
npm install && npm test


# GPG-CLI Integration:

If you created the Key-pair with the Zimlet (which you have to do coz the one created with gpg did not work)

    save your private key in a file and
    gpg --import file....
    copy pub-key also in a file and
    gpg --allow-non-selfsigned-uid --import file...
    than sign your own key and maybe make him primary and finally upload it to a key server.
    adjust add setings with gpg --edit-key <id>

# Create distribution lists with active pgp-zimlet users

    zmprov cddl pgp-zimlet-users@domain.com memberURL 'ldap:///??sub?(&(objectClass=zimbraAccount)(zimbraAccountStatus=active)(zimbraZimletUserProperties=tk_barrydegraaff_zimbra_openpgp:zimbra_openpgp_options*))' zimbraIsACLGroup FALSE
