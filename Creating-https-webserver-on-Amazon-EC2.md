## Summary

Guide to setting up an Amazon EC2 server running a secure webserver.

## Steps

* Create EC2 instance.  This version used when writing this doc.
 ![ami](https://github.com/stevekay/misc-notes/blob/master/ami.PNG)
 ```ShellSession
 # uname -a
 Linux ip-172-31-44-99 4.4.35-33.55.amzn1.x86_64 #1 SMP Tue Dec 6 20:30:04 UTC 2016 x86_64 x86_64 x86_64 GNU/Linux
 ```

* Set security group to permit inbound ssh (from your ISP's subnet), plus inbound http+https from anywhere.

 Ports | Protocol | Source | launch-wizard-3
 :---: | :------: | :----: | :-------------:
 80 | tcp | 0.0.0.0/0 | ✔
 22 | tcp | 150.160.170.0/24 | ✔
 443 | tcp | 0.0.0.0/0 | ✔

* Ensure your domain 'A' record points at the public IP of your EC2 instance.

 ```ShellSession
 # getent hosts www.mydomain.co.uk 
 12.34.56.78 www.mydomain.co.uk
 # curl -w "\n" http://169.254.169.254/latest/meta-data/public-ipv4
 12.34.56.78
 #
 ```

* Install httpd, mod_ssl and git.

 ```ShellSession
 # yum install -q -y httpd mod_ssl git
 #
 ```

* Install Let's Encrypt

 ```ShellSession
 # git clone https://github.com/letsencrypt/letsencrypt /opt/letsencrypt
 #
 ```

* Configure Let's Encrypt

 ```ShellSession 
 # /opt/letsencrypt/letsencrypt-auto --debug \
     --domains www.mydomain.co.uk \
     --email myname@myemail.co.uk
 Bootstrapping dependencies via Amazon Linux...
 yum is /usr/bin/yum
 Loaded plugins: priorities, update-motd, upgrade-helper
 ...
 #
 ```

* When prompted `We were unable to find a vhost with a ServerName or Address of www.mydomain.co.uk`, just select the ssl.conf line, twice.

* When prompted `Please choose whether HTTPS access is required or optional`, select `Secure` to force http connections to redirect to https.

* When prompted `Congratulations! You have successfully enabled https://www.mydomain.co.uk`, select `OK`.

* Optionally test the configuration by pointing browser at https://www.ssllabs.com/ssltest/analyze.html?d=www.mydomain.co.uk

* Optionally further test the configuration by pointing browser at https://www.mydomain.co.uk

## Links

URL | Title
--- | -----
[https://letsencrypt.org/](https://letsencrypt.org/) | Let's Encrypt 
[https://aws.amazon.com/console/](https://aws.amazon.com/console/) | Amazon Web Services console

