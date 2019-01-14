### Redirects will be performed by Apache web server.

### www.micro-measurements.com => www.micro-measurements.com:

- For non SSL (DEV, STG), at `httpd.conf`:
```
<VirtualHost *:80>
  ServerName dev.micro-measurements.com
  DocumentRoot /var/www/html/mm_latest/

  RewriteEngine on

  Redirect "/applications/pcb" "/pcb"
  RedirectMatch "/instruments/1300-list(.*)" "/instruments"
  RedirectMatch "/instruments/2300-list(.*)" "/instruments"
  RedirectMatch "/instruments/700-list(.*)" "/instruments"
  RedirectMatch "/instruments/d4(.*)" "/instruments"
  RedirectMatch "/instruments/ps3-list(.*)" "/instruments"
  RedirectMatch "/instruments/rs-200-list(.*)" "/instruments"
  RedirectMatch "/instruments/strain-smart-list(.*)" "/instruments"
  RedirectMatch "/instruments/system-7000-list(.*)" "/instruments"
  RedirectMatch "/instruments/system-8000(.*)" "/instruments"
  Redirect "/superstock" "/super-stock"
  Redirect "/training-programs" "/training"
  RedirectMatch "/transducer-class-strain-gages(.*)" "/transducer-class"
  Redirect "/university" "/educators"
</VirtualHost>
```

- For SSL (PROD), at `ssl.conf`:
```
<VirtualHost *:443>
  SSLEngine On
  SSLCertificateFile /etc/pki/tls/certs/bundle.crt
  SSLCertificateKeyFile /etc/pki/tls/private/strainblog.key


  ServerName ng.micro-measurements.com
  DocumentRoot /var/www/html/mm/

  RewriteEngine on
  Redirect "/applications/pcb" "/pcb"
  RedirectMatch "/instruments/1300-list(.*)" "/instruments"
  RedirectMatch "/instruments/2300-list(.*)" "/instruments"
  RedirectMatch "/instruments/700-list(.*)" "/instruments"
  RedirectMatch "/instruments/d4(.*)" "/instruments"
  RedirectMatch "/instruments/ps3-list(.*)" "/instruments"
  RedirectMatch "/instruments/rs-200-list(.*)" "/instruments"
  RedirectMatch "/instruments/strain-smart-list(.*)" "/instruments"
  RedirectMatch "/instruments/system-7000(.*)" "/instruments"
  RedirectMatch "/instruments/system-8000(.*)" "/instruments"
  Redirect "/superstock" "/super-stock"
  Redirect "/training-programs" "/training"
  RedirectMatch "/transducer-class-strain-gages(.*)" "/transducer-class"
  Redirect "/university" "/educators"
</VirtualHost>
```

### www.vishaypg.com/micro-measurements/ => www.micro-measurements.com

...

[Configuration manual](https://httpd.apache.org/docs/2.4/rewrite/remapping.html)