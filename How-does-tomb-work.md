## The tomb

The tomb is just a file containing luks with an ext3 filesystem inside.
The only way to open the luks device is through a keyfile to be used as key material. Let's call this file LuksKey.

## The key

LuksKey is itself symmetrically encrypted using `gpg -c`
So, user password open the key and extract another keyfile, which is given to luks.