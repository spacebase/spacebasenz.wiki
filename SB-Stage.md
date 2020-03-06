URL: [sbstage](http://173.230.130.155)

In my  ~/.ssh/config
```
Host sbstage
    ForwardAgent yes
    ServerAliveInterval 60
    Hostname 173.230.130.155
    Port 22
    User rsb
    Identityfile ~/.ssh/id_rsa
```