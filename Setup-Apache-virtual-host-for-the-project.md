source: `https://www.digitalocean.com/community/tutorials/how-to-set-up-apache-virtual-hosts-on-ubuntu-14-04-lts`
## Clone the github repo
In `/home/vagrant/src` run:

`git clone https://github.com/sil-student-projects/realtimelexicon.git`

***

## Create a symbolic link to your local repo
In `/var/www/virtual` run:

`sudo ln -s /home/vagrant/src/realtimelexicon realtimelexicon_local`

## Create a virtual host file
Create a new file:

`sudo nano /etc/apache2/sites-available/realtimelexicon_local.conf` 

Add the following content:
```
<Virtualhost *:80>
    ServerName realtimelexicon.local
    ServerAdmin admin@realtimelexicon.org

    DocumentRoot /var/www/virtual/realtimelexicon_local

    # Possible values include: debug, info, notice, warn, error, crit,
    # alert, emerg.
    LogLevel debug

    ErrorLog ${APACHE_LOG_DIR}/realtimelexicon_local_error.log
    CustomLog ${APACHE_LOG_DIR}/realtimelexicon_local_access.log combined

</VirtualHost>
```

## Enable the virtual host file
`sudo a2ensite realtimelexicon_local.conf`

`sudo service apache2 reload`

## Setup local hosts file
Open the hosts file:

`sudo nano /etc/hosts`

Append the following to the file:

`127.0.0.1    realtimelexicon.local`

## Test
Go to `http://realtimelexicon.local/`