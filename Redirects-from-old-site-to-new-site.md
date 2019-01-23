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

General redirects:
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
Redirect /micro-measurements/instruments https://www.micro-measurements.com/instruments
RedirectMatch /micro-measurements/instruments/(.*) https://www.micro-measurements.com/instruments
Redirect /micro-measurements/photo-stress-plus https://www.micro-measurements.com/photostress
RedirectMatch /micro-measurements/photo-stress-plus/(.*) https://www.micro-measurements.com/photostress
Redirect /micro-measurements/press https://www.micro-measurements.com/news
RedirectMatch /micro-measurements/press/2011/(.*) https://www.micro-measurements.com/news
RedirectMatch /micro-measurements/press/2012/(.*) https://www.micro-measurements.com/news
RedirectMatch /micro-measurements/press/2013/(.*) https://www.micro-measurements.com/news
RedirectMatch /micro-measurements/press/2014/(.*) https://www.micro-measurements.com/news
RedirectMatch /micro-measurements/press/2015/(.*) https://www.micro-measurements.com/news
RedirectMatch /micro-measurements/press/2016/(.*) https://www.micro-measurements.com/news
Redirect /micro-measurements/press/2017/advanced-sensors-technology-strain-gages/en https://www.micro-measurements.com/press/micro-measurements-announces-successful-integration-advanced-sensors-technology-strain-gage
Redirect /micro-measurements/press/2017/Global-Market-Introduction-of-Free-Filament-Wire-Strain-Gages-and-Ceramic-Cements-for-Extreme-High-Temperature-Environments/en https://www.micro-measurements.com/press/micro-measurements®-announces-global-market-introduction-free-filament-wire-strain-gages-and
Redirect /micro-measurements/press/2017/miniature-lightweight-hybrid-sensors-for-force-displacement-pressure-strain-acceleration-measurements/en https://www.micro-measurements.com/press/micro-measurements-introduces-miniature-lightweight-hybrid-sensors-force-displacement-pressure
Redirect /micro-measurements/press/2017/Pre-attached-Teflon-Leadwire-Option-for-High-Temperature-Experimental-Stress-Analysis/en https://www.micro-measurements.com//press/micro-measurements®-introduces-pre-attached-teflon-leadwire-option-high-temperature
Redirect /micro-measurements/press/2017/Quick-Turn-Program/en https://www.micro-measurements.com/press/micro-measurements-introduces-worldwide-quick-turn-program
Redirect /micro-measurements/press/2017/s5060-multi-grid-transducer-class-strain-gage-in-advanced-sensors-technology/en https://www.micro-measurements.com/press/micro-measurements-introduces-transducer-class-multi-grid-strain-sensors-multi-axis-force
Redirect /micro-measurements/press/2017/S5198-miniature-planar-rosette-strain-gage-pattern-for-PCB-testing/en https://www.micro-measurements.com/press/micro-measurements-announces-global-market-introduction-miniature-planar-rosette-strain-gage
Redirect /micro-measurements/quality-assurance https://www.micro-measurements.com/knowledge-base/document-library#qual-link
Redirect /micro-measurements/related https://www.micro-measurements.com/resources
Redirect /micro-measurements/stress-analysis-strain-gages https://www.micro-measurements.com/stress-analysis
Redirect /micro-measurements/stress-analysis-strain-gages/all-linear-patterns https://www.micro-measurements.com/pca/stress-analysis-gages/linear_patterns
Redirect /micro-measurements/stress-analysis-strain-gages/all-rectangular-rosette https://www.micro-measurements.com/pca/stress-analysis-gages/rectangular_rosettes
Redirect /micro-measurements/stress-analysis-strain-gages/all-shear-torque-rosettes https://www.micro-measurements.com//pca/stress-analysis-gages/shear_torque_rosettes
Redirect /micro-measurements/stress-analysis-strain-gages/all-tee-rosettes https://www.micro-measurements.com/pca/stress-analysis-gages/tee_rosettes
Redirect /micro-measurements/stress-analysis-strain-gages/appnotes-list https://www.micro-measurements.com/knowledge-base/document-library
Redirect /micro-measurements/stress-analysis-strain-gages/c2a-l2a https://www.micro-measurements.com/gages/l2a-c2a
Redirect /micro-measurements/stress-analysis-strain-gages/calculator-list https://www.micro-measurements.com/calculators
RedirectMatch /micro-measurements/stress-analysis-strain-gages/calculators/ta/(.*) https://www.micro-measurements.com/calculators
RedirectMatch /micro-measurements/stress-analysis-strain-gages/calculators/tn/(.*) https://www.micro-measurements.com/document-library
Redirect /micro-measurements/stress-analysis-strain-gages/crack https://www.micro-measurements.com/special-use-sensors
Redirect /micro-measurements/stress-analysis-strain-gages/delta-rosettes https://www.micro-measurements.com/delta-rosette
Redirect /micro-measurements/stress-analysis-strain-gages/displacement https://www.micro-measurements.com/special-use-sensors
Redirect /micro-measurements/stress-analysis-strain-gages/high-temperature https://www.micro-measurements.com/products/high-temperature
RedirectMatch /micro-measurements/stress-analysis-strain-gages/high-temperature/(.*) https://www.micro-measurements.com/products/high-temperature
Redirect /micro-measurements/stress-analysis-strain-gages/knowledge-base-list https://www.micro-measurements.com/resources
Redirect /micro-measurements/stress-analysis-strain-gages/linear-pt015-pt032 https://www.micro-measurements.com/stress-analysis
Redirect /micro-measurements/stress-analysis-strain-gages/linear-pt060-pt062 https://www.micro-measurements.com/stress-analysis
Redirect /micro-measurements/stress-analysis-strain-gages/linear-pt125-pt187 https://www.micro-measurements.com/stress-analysis
Redirect /micro-measurements/stress-analysis-strain-gages/linear-pt250-2 https://www.micro-measurements.com/stress-analysis
Redirect /micro-measurements/stress-analysis-strain-gages/Option-SP35-for-CEA-and-WK https://www.micro-measurements.com/stress-analysis
Redirect /micro-measurements/stress-analysis-strain-gages/other-linear-patterns https://www.micro-measurements.com/stress-analysis
Redirect /micro-measurements/stress-analysis-strain-gages/other-rectangular-rosettes https://www.micro-measurements.com/stress-analysis
Redirect /micro-measurements/stress-analysis-strain-gages/other-rosettes https://www.micro-measurements.com/stress-analysis
Redirect /micro-measurements/stress-analysis-strain-gages/other-tee-rosettes https://www.micro-measurements.com/stress-analysis
Redirect /micro-measurements/stress-analysis-strain-gages/pressure https://www.micro-measurements.com/stress-analysis
Redirect /micro-measurements/stress-analysis-strain-gages/rectangular-rosette-0.014to0.030 https://www.micro-measurements.com/stress-analysis
Redirect /micro-measurements/stress-analysis-strain-gages/rectangular-rosette-0.031to0.062 https://www.micro-measurements.com/stress-analysis
Redirect /micro-measurements/stress-analysis-strain-gages/rectangular-rosette-0.120to0.250 https://www.micro-measurements.com/stress-analysis
Redirect /micro-measurements/stress-analysis-strain-gages/residual-stress https://www.micro-measurements.com/special-use-sensors
Redirect /micro-measurements/stress-analysis-strain-gages/Rosettes-pt062 https://www.micro-measurements.com/stress-analysis
Redirect /micro-measurements/stress-analysis-strain-gages/Rosettes-pt120-pt250 https://www.micro-measurements.com/stress-analysis
Redirect /micro-measurements/stress-analysis-strain-gages/technotes-list https://www.micro-measurements.com/document-library
Redirect /micro-measurements/stress-analysis-strain-gages/tee-rosette-0.050to0.062 https://www.micro-measurements.com/stress-analysis
Redirect /micro-measurements/stress-analysis-strain-gages/tee-rosette-0.120to0.250 https://www.micro-measurements.com/stress-analysis
Redirect /micro-measurements/stress-analysis-strain-gages/temperature-rtd https://www.micro-measurements.com/products
Redirect /micro-measurements/stress-analysis-strain-gages/weldable https://www.micro-measurements.com/gages/high-temperature

Redirect /micro-measurements/superstock https://www.micro-measurements.com/super-stock
Redirect /micro-measurements/training-programs https://www.micro-measurements.com/training
RedirectMatch /micro-measurements/training-programs/(.*) https://www.micro-measurements.com/training
Redirect /micro-measurements/transducer-class-strain-gages https://www.micro-measurements.com/transducer-class
RedirectMatch /micro-measurements/transducer-class-strain-gages/(.*) https://www.micro-measurements.com/transducer-class
Redirect /micro-measurements/university https://www.micro-measurements.com/educators
RedirectMatch /micro-measurements/university/(.*) https://www.micro-measurements.com/educators
Redirect /micro-measurements/videos https://www.micro-measurements.com/videos
```
[Configuration manual](https://httpd.apache.org/docs/2.4/rewrite/remapping.html)