## The tomb

The tomb is just a file containing luks with an ext3 filesystem inside.
There's no password to open the luks layer, only a keyfile.

## The key

The keyfile is itself symmetrically encrypted using `gpg -c`
So, user password open the key and extract another keyfile, which is given to luks.