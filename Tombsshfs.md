#Tomb and sshfs
##Abstract

If you want to use a remote server to store your personal data safely on a tomb, sshfs can help you.
Indeed, an ssh server is one of the most common services present in a server and sshfs allows you to mount easily the remote filesystem on your pc via ssh.

In this way it's easy to sync between different PC the same tomb implementing a dropbox-like cloud.

Respect dropbox this method is more efficent in terms of bandwidth optimization.

One limit is that you can use your tomb allways with one read-write access per time. 

##HOWTO

Just copy your tomb on the remote server via scp:

`scp /path/to/yourthings.tomb user@remote.host:/`

Install Sshfs on your system, for example if you use debian do:

`sudo apt-get install sshfs`

Now you are ready to mount locally the remote file system:

`sshfs -o allow_root user@remote.host:/ /local/mountpoint/`

It's important to add the `-o allow_root` option because otherwise root will not have permissions to read in the remote filesystem.

Last but not least open your tomb:

`tomb open /local/mountpoint/yourthings.tomb /path/to/key`

That's all folks!
