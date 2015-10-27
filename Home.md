<https://github.com/tristanmarsh/monish/wiki/>  
Welcome to the monish wiki!  

## Configuring Wordpress
Wordpress config files found in /.tools/

* Database and Wordpress user root, pw root
* Create and import provided database monish_wp_db.sql
* Ensure development server configured to http://localhost/monish for interoperability with WP install  

### Theme X Registration
Theme.co have employed some pretty clever anti-piracy measures to ensure X is only used once per website. Our product key is currently configured to only work under the *localhost* domain with the following API key: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
We should all be able to develop with it if you're running your web dev env under localhost. A new API key will be needed when we deploy the website to enable updates.


## Configuring CakePHP
cakephp config files found in /dash/.tools/

* Database user root, pw root
* Create and import database monish_cake_db.sql

## Deployment
Remember, the .tools folders must never be deployed. Doing so would allow for people to just download our database, with all of it's unencrypted data, use hash tables to crack passwords and very quickly gain access to the system. Don't be a sucker.

### Properties Index
URL base must be modified to match server. This is due to us not knowing how to output the base URL in CakePHP 3.

Located at /dash/src/properties/index.ctp

    <?php echo "/monish/dash/img/" . $directory . ") center center"; ?>;background-size:cover'; >

'/monish/dash/' must match the location of the system installation relative to the domain.
E.g. If installed at http://monash-ish.com.au/dash/' it would be '/dash/'
