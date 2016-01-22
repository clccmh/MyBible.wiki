

scp uses the SSH protocol to copy files across system by extending the syntax of cp.

Copy something from this system to some other system:

`$ scp /path/to/local/file username@hostname:/path/to/remote/file`


Copy something from some system to some other system:

`$ scp username1@hostname1:/path/to/file username2@hostname2:/path/to/other/file`


Copy something from another system to this system:

`$ scp username@hostname:/path/to/remote/file /path/to/local/file`


---


scp is certainly the way to go, but for completeness you can also do:

`$ ssh host 'cat /path/on/remote' > /path/on/local`

or

`$ cat /path/on/local | ssh host 'cat > /path/on/remote'`

And to proxy between two hosts:

`$ ssh host1 'cat /path/on/host1' | ssh host2 'cat > /path/on/host2'`


