![Tomb model scheme](http://img208.imageshack.us/img208/448/tombmodel.th.jpg)

Uploaded with <a target='_blank' href='http://imageshack.us'>ImageShack.us</a>

### The tomb

The tomb is just a file containing luks with an ext3 filesystem inside.
The only way to open the luks device is through a keyfile to be used as key material. Let's call this file LuksKey.

### The key

LuksKey is itself symmetrically encrypted using `gpg -c` using user passphrase

## Procedure

### Creating
A random file is created. It's added to luks as a keyfile. It's then encrypted with `gpg -c`: this is the tombkey

### Opening

the tombkey is decripted using gpg -d; the password is provided by the user.
The output of gpg is LuksKey; it is passed to luks as --key-file