Assuming you're running the [standard TS dev environment](https://github.com/thinkshout/ts_recipes/tree/master/brew-lamp-dev-envt), this will get you set up with an ssl certificate for a single project. Replace PROJECTNAME with the name of your project - the site will be at https://PROJECTNAME.dev

```
(export USERHOME=$(dscl . -read /Users/`whoami` NFSHomeDirectory | awk -F"\: " '{print $2}') ; cat > ~/Sites/ssl/PROJECTNAME-ssl-shared-cert.inc <<EOF
SSLEngine On
SSLProtocol all -SSLv2 -SSLv3
SSLCipherSuite ALL:!ADH:!EXPORT:!SSLv2:RC4+RSA:+HIGH:+MEDIUM:+LOW
SSLCertificateFile "${USERHOME}/Sites/ssl/PROJECTNAME-selfsigned.crt"
SSLCertificateKeyFile "${USERHOME}/Sites/ssl/PROJECTNAME-private.key"
EOF
)
```

```
openssl req \
  -new \
  -newkey rsa:2048 \
  -days 3650 \
  -nodes \
  -x509 \
  -subj "/C=US/ST=State/L=City/O=Organization/OU=$(whoami)/CN=PROJECTNAME.dev" \
  -keyout ~/Sites/ssl/PROJECTNAME-private.key \
  -out ~/Sites/ssl/PROJECTNAME-selfsigned.crt
```

Then edit `~/Sites/httpd-vhosts.conf` - put this block of code BEFORE the Automatic VirtualHosts. Here, USERNAME is the name of your local user account:

```
<VirtualHost *:8443>
  ServerName PROJECTNAME.dev
  Include "/Users/USERNAME/Sites/ssl/PROJECTNAME-ssl-shared-cert.inc"
  CustomLog "/Users/USERNAME/Sites/logs/PROJECTNAME.dev-access_log" combined
  ErrorLog "/Users/USERNAME/Sites/logs/PROJECTNAME.dev-error_log"
  DocumentRoot "/Users/USERNAME/Sites/PROJECTNAME"
</VirtualHost>
```