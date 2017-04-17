# LOEP Installation

 1. <a href="#requirements">Previous requirements </a>
     1. <a href="#sshkeys">Generate SSH keys for GitHub</a>
 2. <a href="#development_install">Installation for development</a>
     1. <a href="#packages">Required packages</a>
     2. <a href="#set_up_loep">Set up the LOEP instance</a>
     3. <a href="#database">Database</a>
     4. <a href="#populate">Populate the database</a>
     5. <a href="#development_server">Start server</a>

**********************************************************************


## <a name="requirements">Previous requirements</a>

* A computer with:
  * **Ubuntu 14.04** (also works with Ubuntu 12.04)
  * Internet connection  

Install **ruby2.x**  and **git**:

```bash
sudo apt-get install git-core
sudo apt-add-repository ppa:brightbox/ruby-ng
sudo apt-get update
sudo apt-get install ruby2.2
```

## <a name="sshkeys">Generate SSH keys for GitHub</a>  

To access to GitHub repositories via git you need to generate public and private keys. If you have already generated SSH keys for Github, you can skip this step.   
To generate the ssh keys, you can check the [official github guide](https://help.github.com/articles/generating-ssh-keys/), or follow the next instructions.  

Execute the following command:

```bash
ssh-keygen
```
Accept the default name it proposes and do not introduce password (if you introduce one you will have to introduce it every time you access the repository).

In /home/_{your_user}_/.ssh there will be two files: id_rsa and id_rsa.pub.  
Now you have to add the public key (the one in id_rsa.pub) to your GitHub account.  
To do that, go to _Settings -> SSH keys -> Add SSH Key_ in your account, and save your public key.  

To check that it has been added correctly execute the following command:  
```bash
ssh git@github.com
```  
If everything works fine, this command will print a message like "You've successfully authenticated".  

&nbsp;    
&nbsp;    

## <a name="development_install">Installation for development</a>

First off, you have to download the source code from git.  
Go to your workspace folder and execute the following command to clone the LOEP repository:  

```bash
git clone git@github.com:agordillo/LOEP.git
```  

&nbsp;    

##<a name="packages">Required packages</a>

The following packages should be installed.  
```bash
sudo apt-get install ruby2.2-dev libxml2-dev libxslt-dev libmysqlclient-dev libsqlite3-dev libpq-dev nodejs
```

Now enter in the folder LOEP and execute the following commands:  
```bash
cd LOEP  
gem install bundler  
bundle install
```   
 
 
&nbsp;   

##<a name="set_up_loep">Set up the LOEP instance</a>
To start the LOEP application you need to set up the LOEP instance.  
First off, you must copy the file **/config/application_config.yml.example** to config/application_config.yml.  

```bash
cp config/application_config.yml.example config/application_config.yml
``` 

This file will look something like this:  

```xml
#Copy this file to application_config.yml
#Configure here all the variables of your LOEP instance.

development:
  domain: "localhost:8080"
  mail:
    no_reply_mail: "no-reply@loep.global.dit.upm.es"
    main_mail: "no-reply@loep.global.dit.upm.es"
    # Type can be "SENDMAIL" or "SMTP" (default)
    type: "SMTP"
    #  gmail_credentials:
    #    username: ""
    #    password: ""
  # Your secret key for verifying the integrity of signed cookies.
  # If you change this key, all old signed cookies will become invalid!
  # Make sure the secret is at least 30 characters and all random,
  # no regular words or you'll be exposed to dictionary attacks.
  # This token is also used as secret key for Devise to generate the random tokens.
  # Execute 'bundle exec rake secret' to generate a new secret_token and copy it here
  secret_token: ""
  # Uncomment to enable recaptcha. Get your own keys from https://www.google.com/recaptcha
  # recaptcha:
  #   public_key: ""
  #   private_key: ""
  surveys: "false"
  evmethods: ["LORI v1.5","LOEM","WBLT-S","WBLT-T","Metadata Quality"]
  metrics: ["LORI Arithmetic Mean","LORI WAM CW","LOEM Arithmetic Mean","WBLT-S Arithmetic Mean","WBLT-T Arithmetic Mean","LOM Metadata Quality Metric","LOM Completeness Metadata Quality Metric"]
  allow_external_evaluations: ["WBLT-S","WBLT-T"]
  #Register Policy valid values ["FREE","INVITATION_ONLY","HYBRID"]
  register_policy: "FREE"
  #Default role can be any LOEP role ["User","Reviewer",...]
  default_role: "User"
```  

To set up a LOEP instance for development you just need to fill one option: _secret_token_.  
Execute the command 'bundle exec rake secret' and use the token as the value of the _secret_token_ option.  
If you are interested in the different options that can be specified in the application_config.yml file to customize and set up a LOEP instance, you can check the [Setting up a LOEP instance](#) section.  
 

&nbsp;   
  
##<a name="database">Database with MySQL</a>
LOEP uses MySQL as database management system.  
First off, you should install mysql and the mysql ruby library.
```bash
sudo apt-get install mysql-server libdbd-mysql-ruby
```  

Enter in mysql:  
```bash
mysql -u root -p (it will ask for the root password of the database)
```  

To create the database for development (loep_development) execute the following sentences in the mysql console:
```bash
create database loep_development;
```

If we do not use the root user we will have to give access rights for the user that will access the database. Replacing "user" by your user:
```bash
grant all privileges on loep_development.*
to "user"@"localhost"
identified by ""
with grant option;
```  

Exit mysql
```bash
quit;
```

Copy the file **/config/database.yml.example** to config/database.yml.  
```bash
cp config/database.yml.example config/database.yml
```

The config/database.yml file will look like this:
```xml
development:
  adapter: mysql2
  database: loep_development
  username: root
  password:
  socket: /var/run/mysqld/mysqld.sock
``` 

Now, edit the file to fit your configuration.  
Check that the username corresponds to the user that you have configured (either root or your user) and enter the password (if any).  


##<a name="database_migrations">Set up the database</a>
Load the database scheme and apply the database migrations executing the following commands:  

```bash
bundle exec rake db:schema:load
bundle exec rake db:migrate
```  

##<a name="populate">Populate the database</a>
  
You must execute the following command in order to populate the database with essential data. 

```bash
bundle exec rake db:populate:install
```  

After this, your local LOEP instance will be ready for development.  
The database will be almost empty. It will only store two users: one reviewer called 'demo' and one administrator called 'admin'.  
The crendentials for the reviewer will be: email 'reviewer@loep.com'  and password 'demonstration'.  
The credentials for the admin user will be: email 'admin@loep.com' and password 'demonstration'.  

Optionally, you may populate the database with random data by executing the following command:  

```bash
 bundle exec rake db:populate:reload
```  


&nbsp;  


##<a name="development_server">Start local server for development</a>

Start the server executing:  

```bash
rails s -p 8080
```  

Check that it is working with a web browser (preferably Firefox or Chrome).  
Open <a href="http://localhost:8080">http://localhost:8080</a>.  
Remember that you can log in using the 'demo' user (email 'reviewer@loep.com' and password 'demonstration') or the 'admin' user (email 'admin@loep.com' and password 'demonstration').  
  

[[/images/LOEPFrontpage_min.png]]    