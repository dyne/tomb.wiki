== How to use our GIT setup ==

''You need to read these instructions only if you have a development account, anonymous read-only access is granted at the url git://code.dyne.org''

In case you have a developer account then you already exchanged your ssh public key

Next step is to check out the code over a secure connection, which in our case listens on port '''2222''', therefore add this entry into your '''.ssh/config''' (create the file if needed)

{{{
Host code.dyne.org
        Compression yes
        Port    2222
        User    git
}}}

Then proceed cloning the repository

{{{
git clone git@code.dyne.org:projectname.git
}}}

note that the above git url differs in syntax from the anonymous url, especially with the use of colon before projectname.git

'''Remember that all your commits will be publicly exposed online''', forever archived and associated with the username you are using,
therefore think twice and check your '''.gitconfig''' file:
{{{
[user]
        name = Public name or nick
        email = never@published.by.us
}}}
Where you can setup whatever name you want, we have no particular requirements, just make sure it is actually appearing what you want to appear.

Official codebase lives at ''git.dyne.org'' so when you '''pull''' you have to use '''git pull --rebase'''.
To simplify this task we strongly suggest you to define the following alias:
{{{

$ git config --global alias.up "pull --rebase"

}}}
