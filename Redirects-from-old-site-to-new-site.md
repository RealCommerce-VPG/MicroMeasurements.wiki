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

Products redirects (automatically generated - 107 out of 188):
```
Redirect /micro-measurements/list/product-11015 https://www.micro-measurements.com/pca/detail/5c47d650a8c3be23f8005f42
Redirect /micro-measurements/list/product-11016 https://www.micro-measurements.com/pca/detail/5c47d653a8c3be23f8005f4c
Redirect /micro-measurements/list/product-11017 https://www.micro-measurements.com/pca/detail/5c47d652a8c3be23f8005f4b
Redirect /micro-measurements/list/product-11018 https://www.micro-measurements.com/pca/detail/5c47d652a8c3be23f8005f47
Redirect /micro-measurements/list/product-11019 https://www.micro-measurements.com/pca/detail/5c47d61ba8c3be23f8005e6e
Redirect /micro-measurements/list/product-11020 https://www.micro-measurements.com/pca/detail/5c47d61ba8c3be23f8005e6f
Redirect /micro-measurements/list/product-11034 https://www.micro-measurements.com/pca/detail/5c47d614a8c3be23f8005e54
Redirect /micro-measurements/list/product-11068 https://www.micro-measurements.com/pca/detail/5c47d1eaa8c3be23f8005d29
Redirect /micro-measurements/list/product-11069 https://www.micro-measurements.com/pca/detail/5c47d258a8c3be23f8005d67
Redirect /micro-measurements/list/product-11070 https://www.micro-measurements.com/pca/detail/5c47d230a8c3be23f8005d62
Redirect /micro-measurements/list/product-11071 https://www.micro-measurements.com/pca/detail/5c47d1eaa8c3be23f8005d2b
Redirect /micro-measurements/list/product-11072 https://www.micro-measurements.com/pca/detail/5c47d1eaa8c3be23f8005d2c
Redirect /micro-measurements/list/product-11073 https://www.micro-measurements.com/pca/detail/5c47d1eca8c3be23f8005d2d
Redirect /micro-measurements/list/product-11074 https://www.micro-measurements.com/pca/detail/5c47d274a8c3be23f8005d6d
Redirect /micro-measurements/list/product-11075 https://www.micro-measurements.com/pca/detail/5c47d1d7a8c3be23f8005d10
Redirect /micro-measurements/list/product-11076 https://www.micro-measurements.com/pca/detail/5c47d276a8c3be23f8005d73
Redirect /micro-measurements/list/product-11077 https://www.micro-measurements.com/pca/detail/5c47d211a8c3be23f8005d58
Redirect /micro-measurements/list/product-11078 https://www.micro-measurements.com/pca/detail/5c47d334a8c3be23f8005d95
Redirect /micro-measurements/list/product-11079 https://www.micro-measurements.com/pca/detail/5c47d1eea8c3be23f8005d31
Redirect /micro-measurements/list/product-11080 https://www.micro-measurements.com/pca/detail/5c47d1eea8c3be23f8005d32
Redirect /micro-measurements/list/product-11093 https://www.micro-measurements.com/pca/detail/5c47d29fa8c3be23f8005d7f
Redirect /micro-measurements/list/product-11094 https://www.micro-measurements.com/pca/detail/5c47d1efa8c3be23f8005d33
Redirect /micro-measurements/list/product-11095 https://www.micro-measurements.com/pca/detail/5c47d1c0a8c3be23f8005ce7
Redirect /micro-measurements/list/product-11096 https://www.micro-measurements.com/pca/detail/5c47d1c1a8c3be23f8005ce8
Redirect /micro-measurements/list/product-11097 https://www.micro-measurements.com/pca/detail/5c47d1c2a8c3be23f8005ce9
Redirect /micro-measurements/list/product-11098 https://www.micro-measurements.com/pca/detail/5c47d1c2a8c3be23f8005cea
Redirect /micro-measurements/list/product-11099 https://www.micro-measurements.com/pca/detail/5c47d27ea8c3be23f8005d77
Redirect /micro-measurements/list/product-11100 https://www.micro-measurements.com/pca/detail/5c47d1efa8c3be23f8005d34
Redirect /micro-measurements/list/product-11104 https://www.micro-measurements.com/pca/detail/5c47d64aa8c3be23f8005f29
Redirect /micro-measurements/list/product-11107 https://www.micro-measurements.com/pca/detail/5c47d61aa8c3be23f8005e6a
Redirect /micro-measurements/list/product-11109 https://www.micro-measurements.com/pca/detail/5c47d61ca8c3be23f8005e72
Redirect /micro-measurements/list/product-11111 https://www.micro-measurements.com/pca/detail/5c47d61da8c3be23f8005e76
Redirect /micro-measurements/list/product-11114 https://www.micro-measurements.com/pca/detail/5c47d64aa8c3be23f8005f2b
Redirect /micro-measurements/list/product-11118 https://www.micro-measurements.com/pca/detail/5c47d623a8c3be23f8005e91
Redirect /micro-measurements/list/product-11122 https://www.micro-measurements.com/pca/detail/5c47d1f0a8c3be23f8005d35
Redirect /micro-measurements/list/product-11123 https://www.micro-measurements.com/pca/detail/5c47d282a8c3be23f8005d78
Redirect /micro-measurements/list/product-11124 https://www.micro-measurements.com/pca/detail/5c47d1d9a8c3be23f8005d13
Redirect /micro-measurements/list/product-11125 https://www.micro-measurements.com/pca/detail/5c47d1d9a8c3be23f8005d14
Redirect /micro-measurements/list/product-11126 https://www.micro-measurements.com/pca/detail/5c47d1daa8c3be23f8005d15
Redirect /micro-measurements/list/product-11138 https://www.micro-measurements.com/pca/detail/5c47d5b5a8c3be23f8005dce
Redirect /micro-measurements/list/product-11154 https://www.micro-measurements.com/pca/detail/5c47d1d9a8c3be23f8005d12
Redirect /micro-measurements/list/product-11155 https://www.micro-measurements.com/pca/detail/5c47d2eca8c3be23f8005d87
Redirect /micro-measurements/list/product-11156 https://www.micro-measurements.com/pca/detail/5c47d2f9a8c3be23f8005d8a
Redirect /micro-measurements/list/product-11189 https://www.micro-measurements.com/pca/detail/5c47d1dba8c3be23f8005d16
Redirect /micro-measurements/list/product-11190 https://www.micro-measurements.com/pca/detail/5c47d1dca8c3be23f8005d17
Redirect /micro-measurements/list/product-11191 https://www.micro-measurements.com/pca/detail/5c47d20ea8c3be23f8005d57
Redirect /micro-measurements/list/product-11192 https://www.micro-measurements.com/pca/detail/5c47d216a8c3be23f8005d5a
Redirect /micro-measurements/list/product-11193 https://www.micro-measurements.com/pca/detail/5c47d1f2a8c3be23f8005d38
Redirect /micro-measurements/list/product-11194 https://www.micro-measurements.com/pca/detail/5c47d1f2a8c3be23f8005d39
Redirect /micro-measurements/list/product-11195 https://www.micro-measurements.com/pca/detail/5c47d217a8c3be23f8005d5b
Redirect /micro-measurements/list/product-11196 https://www.micro-measurements.com/pca/detail/5c47d1f2a8c3be23f8005d3a
Redirect /micro-measurements/list/product-11197 https://www.micro-measurements.com/pca/detail/5c47d1f3a8c3be23f8005d3b
Redirect /micro-measurements/list/product-11198 https://www.micro-measurements.com/pca/detail/5c47d1c4a8c3be23f8005cec
Redirect /micro-measurements/list/product-11199 https://www.micro-measurements.com/pca/detail/5c47d1c4a8c3be23f8005ced
Redirect /micro-measurements/list/product-11200 https://www.micro-measurements.com/pca/detail/5c47d1c5a8c3be23f8005cee
Redirect /micro-measurements/list/product-11207 https://www.micro-measurements.com/pca/detail/5c47d1f5a8c3be23f8005d3d
Redirect /micro-measurements/list/product-11208 https://www.micro-measurements.com/pca/detail/5c47d219a8c3be23f8005d5c
Redirect /micro-measurements/list/product-11209 https://www.micro-measurements.com/pca/detail/5c47d1f6a8c3be23f8005d40
Redirect /micro-measurements/list/product-11210 https://www.micro-measurements.com/pca/detail/5c47d1f6a8c3be23f8005d41
Redirect /micro-measurements/list/product-11224 https://www.micro-measurements.com/pca/detail/5c47d1dca8c3be23f8005d18
Redirect /micro-measurements/list/product-11225 https://www.micro-measurements.com/pca/detail/5c47d1dda8c3be23f8005d19
Redirect /micro-measurements/list/product-11230 https://www.micro-measurements.com/pca/detail/5c47d1dfa8c3be23f8005d1b
Redirect /micro-measurements/list/product-11241 https://www.micro-measurements.com/pca/detail/5c47d1dfa8c3be23f8005d1c
Redirect /micro-measurements/list/product-11243 https://www.micro-measurements.com/pca/detail/5c47d1e1a8c3be23f8005d1e
Redirect /micro-measurements/list/product-11244 https://www.micro-measurements.com/pca/detail/5c47d1e2a8c3be23f8005d1f
Redirect /micro-measurements/list/product-11248 https://www.micro-measurements.com/pca/detail/5c47d1c8a8c3be23f8005cf2
Redirect /micro-measurements/list/product-11249 https://www.micro-measurements.com/pca/detail/5c47d1c6a8c3be23f8005cef
Redirect /micro-measurements/list/product-11250 https://www.micro-measurements.com/pca/detail/5c47d1bfa8c3be23f8005ce6
Redirect /micro-measurements/list/product-11251 https://www.micro-measurements.com/pca/detail/5c47d1c3a8c3be23f8005ceb
Redirect /micro-measurements/list/product-11256 https://www.micro-measurements.com/pca/detail/5c47d2daa8c3be23f8005d84
Redirect /micro-measurements/list/product-11291 https://www.micro-measurements.com/pca/detail/5c47d206a8c3be23f8005d52
Redirect /micro-measurements/list/product-11292 https://www.micro-measurements.com/pca/detail/5c47d1f7a8c3be23f8005d44
Redirect /micro-measurements/list/product-11293 https://www.micro-measurements.com/pca/detail/5c47d1f8a8c3be23f8005d46
Redirect /micro-measurements/list/product-11294 https://www.micro-measurements.com/pca/detail/5c47d1f9a8c3be23f8005d47
Redirect /micro-measurements/list/product-11295 https://www.micro-measurements.com/pca/detail/5c47d1f9a8c3be23f8005d48
Redirect /micro-measurements/list/product-11296 https://www.micro-measurements.com/pca/detail/5c47d1c7a8c3be23f8005cf0
Redirect /micro-measurements/list/product-11297 https://www.micro-measurements.com/pca/detail/5c47d1c8a8c3be23f8005cf1
Redirect /micro-measurements/list/product-11298 https://www.micro-measurements.com/pca/detail/5c47d1e2a8c3be23f8005d21
Redirect /micro-measurements/list/product-11299 https://www.micro-measurements.com/pca/detail/5c47d1e3a8c3be23f8005d22
Redirect /micro-measurements/list/product-11300 https://www.micro-measurements.com/pca/detail/5c47d1e5a8c3be23f8005d24
Redirect /micro-measurements/list/product-11301 https://www.micro-measurements.com/pca/detail/5c47d667a8c3be23f8005f95
Redirect /micro-measurements/list/product-11305 https://www.micro-measurements.com/pca/detail/5c47d1fca8c3be23f8005d4e
Redirect /micro-measurements/list/product-11307 https://www.micro-measurements.com/pca/detail/5c47d1e9a8c3be23f8005d28
Redirect /micro-measurements/list/product-11312 https://www.micro-measurements.com/pca/detail/5c47d1e6a8c3be23f8005d25
Redirect /micro-measurements/list/product-11315 https://www.micro-measurements.com/pca/detail/5c47d1f1a8c3be23f8005d37
Redirect /micro-measurements/list/product-11327 https://www.micro-measurements.com/pca/detail/5c47d1eda8c3be23f8005d30
Redirect /micro-measurements/list/product-11328 https://www.micro-measurements.com/pca/detail/5c47d33fa8c3be23f8005d97
Redirect /micro-measurements/list/product-11329 https://www.micro-measurements.com/pca/detail/5c47d208a8c3be23f8005d55
Redirect /micro-measurements/list/product-11330 https://www.micro-measurements.com/pca/detail/5c47d344a8c3be23f8005d98
Redirect /micro-measurements/list/product-11331 https://www.micro-measurements.com/pca/detail/5c47d21ba8c3be23f8005d5d
Redirect /micro-measurements/list/product-11332 https://www.micro-measurements.com/pca/detail/5c47d1e2a8c3be23f8005d20
Redirect /micro-measurements/list/product-11333 https://www.micro-measurements.com/pca/detail/5c47d1faa8c3be23f8005d49
Redirect /micro-measurements/list/product-11334 https://www.micro-measurements.com/pca/detail/5c47d1e4a8c3be23f8005d23
Redirect /micro-measurements/list/product-11335 https://www.micro-measurements.com/pca/detail/5c47d1e8a8c3be23f8005d27
Redirect /micro-measurements/list/product-11337 https://www.micro-measurements.com/pca/detail/5c47d619a8c3be23f8005e69
Redirect /micro-measurements/list/product-11338 https://www.micro-measurements.com/pca/detail/5c47d61ca8c3be23f8005e74
Redirect /micro-measurements/list/product-11343 https://www.micro-measurements.com/pca/detail/5c47d623a8c3be23f8005e90
Redirect /micro-measurements/list/product-11376 https://www.micro-measurements.com/pca/detail/5c47d1bfa8c3be23f8005ce5
Redirect /micro-measurements/list/product-11377 https://www.micro-measurements.com/pca/detail/5c47d1c9a8c3be23f8005cf3
Redirect /micro-measurements/list/product-11518 https://www.micro-measurements.com/pca/detail/5c47d2cda8c3be23f8005d83
Redirect /micro-measurements/list/product-11522 https://www.micro-measurements.com/pca/detail/5c47d5aea8c3be23f8005dc4
Redirect /micro-measurements/list/product-11523 https://www.micro-measurements.com/pca/detail/5c47d61aa8c3be23f8005e6d
Redirect /micro-measurements/list/product-11525 https://www.micro-measurements.com/pca/detail/5c47d206a8c3be23f8005d53
Redirect /micro-measurements/list/product-11527 https://www.micro-measurements.com/pca/detail/5c47d223a8c3be23f8005d61
Redirect /micro-measurements/list/product-11528 https://www.micro-measurements.com/pca/detail/5c47d619a8c3be23f8005e66
Redirect /micro-measurements/list/product-11529 https://www.micro-measurements.com/pca/detail/5c47d619a8c3be23f8005e67
Redirect /micro-measurements/list/product-11530 https://www.micro-measurements.com/pca/detail/5c47d1d0a8c3be23f8005d05
```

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