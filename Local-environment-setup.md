
1. Onboarding: Create a user on gitlab and platform.sh and make sure someone adds you to both projects with the right permissions. Upload a SSH public key to both your platform and gitlab accounts so platform and gitlab will recognise your client.

2. Install these if you don't have them already...
* 	Composer (via [homebrew](https://brew.sh/) if you area using a Mac) 
* 	Docker Desktop (latest stable)
* 	Lando (v3 beta or more recent stable)
* 	[Platform CLI](https://docs.platform.sh/gettingstarted/cli.html)

2a. You may need to add the current user to the docker group to allow access to the docker files and sockets. run `sudo usermod -a -G docker $USER`.

3. Clone this repo `git clone git@gitlab.com:spacebase/spacebase.git`

4. Execute `lando start` from the directory in which the spacebase code was installed (default is 'spacebase'). This looks to your .lando.yml file to build and start the docker containers that make up the project. If you get a port conflict error with an existing web server, stop or reconfigure any other local web servers first (eg `sudo service apache2 stop`).

5. Set the platform project with: 

        `platform project:set-remote ensz4qdpjmziw`

This tells the platform cli tool which project to associate with.  You can't checkout with platform until you set the project.

6. Get whoever added you to the project to force a environment redeploy to propagate those permissions to the dev environment.
	
	https://docs.platform.sh/development/troubleshoot.html#force-a-redeploy
	
	`platform environment:checkout dev`
	`platform redeploy`

7. Log into platform via lando with:

`lando platform auth:login`

Logging in with your platform.sh password should work.

8. Build project dependencies with:
 
`lando platform build` 

With all the containers created, that command to platform will use the build flavor in the .platform.app.yml file to install and update the dependencies. In our case its set to composer so this will run a composer install.

At this point you should get a status message showing you all your services have been built with the URLs they exist at. If you want more information on your local environment you can run the `lando info` command which gives details on each service. You can now access the site at the URL listed in lando info. Since you are installing this for the first time, your site will not have a database yet so you should be brought to a install screen. Go ahead and install drupal using the defaults, you will overwrite this info when you import the database.

9. Download a copy of the database:

	Verify you have access with `ssh ensz4qdpjmziw-dev-54ta5gq--app@ssh.us.platform.sh`

	Then, from the project root directory run:

	`platform db:dump -f database.sql.gz --environment dev --gzip -y`

	If you have any problems with that command, then have a look at:

	https://docs.platform.sh/development/ssh.html

	Then, import the database from the directory you downloaded it to:

	`lando db-import database.sql.gz`

10. Link your local platform CLI with the remote dev environment:

 `platform environment:checkout dev`

11. Download the files from platform to your local:

`platform mount:download -m web/sites/default/files`

If you can't download those files via the platform CLI, then something is wrong with your config thus far.

A manual alternative to downloading files is:

`rsync -az $(platform ssh --pipe):web/sites/default/files/ ./web/sites/default/files/`





