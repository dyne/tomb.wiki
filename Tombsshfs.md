#Tomb and sshfs
##Abstract

If you want to use a remote server to store your personal data safely on a tomb, sshfs can help you.
Indeed, an ssh server is one of the most common services present in a server and sshfs allows you to mount easily the remote filesystem on your pc via ssh.

##HOWTO

Just copy your tomb on the remote server via scp:

<code>
scp /path/to/yourthings.tomb user@remote.host:/
</code>

Install Sshfs on your system, for example if you use debian do:

`sudo apt-get install sshfs`

Now you are ready to mount locally the remote file system:

`sshfs -o allow_root user@remote.host:/ /local/mountpoint/`

It's important to add the `-o allow_root` option because otherwise root will not have permissions to read in the remote filesystem.

Last but not least open your tomb:

`tomb open /local/mountpoint/yourthings.tomb /path/to/key`

That's all folks!
