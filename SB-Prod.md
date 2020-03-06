URL: [sbprod](http://23.239.17.62)

In my  ~/.ssh/config
```
Host sbprod
    ForwardAgent yes
    ServerAliveInterval 60
    Hostname 23.239.17.62
    Port 22
    User rsb
    Identityfile ~/.ssh/id_rsa
```

Details 20180114:
composer already running
installing Drush8: composer global require drush/drush:dev-master 
(see https://www.chapterthree.com/blog/installing-drush-8 ... and it misses a step, so http://docs.drush.org/en/master/install/
wrapper:
wget -O drush.phar https://github.com/drush-ops/drush-launcher/releases/download/0.5.1/drush.phar
chmod +x drush.phar
sudo mv drush.phar /usr/local/bin/drush