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
```
Redirect /micro-measurements https://www.micro-measurements.com
Redirect /micro-measurements/about-us https://www.micro-measurements.com/about
Redirect /micro-measurements/applications https://www.micro-measurements.com/applications
Redirect /micro-measurements/applications/aluminum https://www.micro-measurements.com/applications/aluminum
Redirect /micro-measurements/applications/composites https://www.micro-measurements.com/applications/composite-content
Redirect /micro-measurements/applications/concrete-rock https://www.micro-measurements.com/applications/concrete
Redirect /micro-measurements/applications/glass https://www.micro-measurements.com/applications/glass
Redirect /micro-measurements/applications/pcb https://www.micro-measurements.com/pcb
Redirect /micro-measurements/applications/steel https://www.micro-measurements.com/applications/steel
Redirect /micro-measurements/applications/structural-health https://www.micro-measurements.com/applications/structural-health
Redirect /micro-measurements/contacts https://www.micro-measurements.com/contact
Redirect /micro-measurements/contact-us https://www.micro-measurements.com/contact
Redirect /micro-measurements/customer-satisfaction https://www.micro-measurements.com/feedback
Redirect /micro-measurements/databooks https://www.micro-measurements.com/knowledge-base/databooks
Redirect /micro-measurements/installation-accessories https://www.micro-measurements.com/accessories
Redirect /micro-measurements/installation-accessories/adhesives https://www.micro-measurements.com/accessories
Redirect /micro-measurements/installation-accessories/application-kits https://www.micro-measurements.com/accessories
Redirect /micro-measurements/installation-accessories/msds-list https://www.micro-measurements.com/safety-data-sheets-sds
Redirect /micro-measurements/installation-accessories/protective-coatings https://www.micro-measurements.com/accessories
Redirect /micro-measurements/installation-accessories/sds-list https://www.micro-measurements.com/safety-data-sheets-sds
...
```
[Configuration manual](https://httpd.apache.org/docs/2.4/rewrite/remapping.html)