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

Products redirects (multiple options on MongoDB => manually mapped - 48 out of 188):
```
Redirect 301 /micro-measurements/list/product-11008 https://www.micro-measurements.com/pca/accessories/surface_cleaning
Redirect 301 /micro-measurements/list/product-11010 https://www.micro-measurements.com/pca/accessories/adhesives
Redirect 301 /micro-measurements/list/product-11011 https://www.micro-measurements.com/pca/ae-10
Redirect 301 /micro-measurements/list/product-11012 https://www.micro-measurements.com/pca/ae-15
Redirect 301 /micro-measurements/list/product-11013 https://www.micro-measurements.com/pca/610
Redirect 301 /micro-measurements/list/product-11014 https://www.micro-measurements.com/pca/600
Redirect 301 /micro-measurements/list/product-11021 https://www.micro-measurements.com/pca/accessories/installation_tools
Redirect 301 /micro-measurements/list/product-11022 https://www.micro-measurements.com/pca/accessories/bondable_terminals
Redirect 301 /micro-measurements/list/product-11023 https://www.micro-measurements.com/pca/accessories/solders_and_accessories
Redirect 301 /micro-measurements/list/product-11024 https://www.micro-measurements.com/pca/accessories/wires_and_cables
Redirect 301 /micro-measurements/list/product-11026 https://www.micro-measurements.com/pca/m-coat
Redirect 301 /micro-measurements/list/product-11027 https://www.micro-measurements.com/pca/m-coat
Redirect 301 /micro-measurements/list/product-11028 https://www.micro-measurements.com/pca/m-coat
Redirect 301 /micro-measurements/list/product-11029 https://www.micro-measurements.com/pca/m-coat
Redirect 301 /micro-measurements/list/product-11030 https://www.micro-measurements.com/pca/m-coat
Redirect 301 /micro-measurements/list/product-11031 https://www.micro-measurements.com/pca/m-coat
Redirect 301 /micro-measurements/list/product-11032 https://www.micro-measurements.com/pca/m-coat
Redirect 301 /micro-measurements/list/product-11033 https://www.micro-measurements.com/pca/m-coat
Redirect 301 /micro-measurements/list/product-11035 https://www.micro-measurements.com/pca/m-coat
Redirect 301 /micro-measurements/list/product-11039 https://www.micro-measurements.com/pca/accessories/application_kits
Redirect 301 /micro-measurements/list/product-11040 https://www.micro-measurements.com/pca/mak-1
Redirect 301 /micro-measurements/list/product-11041 https://www.micro-measurements.com/pca/accessories/precision_resistors
Redirect 301 /micro-measurements/list/product-11042 https://www.micro-measurements.com/pca/accessories/bridge_completion_modules
Redirect 301 /micro-measurements/list/product-11101 https://www.micro-measurements.com/pca/denex
Redirect 301 /micro-measurements/list/product-11102 https://www.micro-measurements.com/pca/p3
Redirect 301 /micro-measurements/list/product-11108 https://www.micro-measurements.com/pca/h-cement
Redirect 301 /micro-measurements/list/product-11110 https://www.micro-measurements.com/pca/pbx
Redirect 301 /micro-measurements/list/product-11112 https://www.micro-measurements.com/pca/accessories/adhesives
Redirect 301 /micro-measurements/list/product-11113 https://www.micro-measurements.com/pca/accessories/protective_coatings
Redirect 301 /micro-measurements/list/product-11115 https://www.micro-measurements.com/pca/accessories/protective_coatings
Redirect 301 /micro-measurements/list/product-11117 https://www.micro-measurements.com/pca/accessories/protective_coatings
Redirect 301 /micro-measurements/list/product-11257 https://www.micro-measurements.com/pca/detail/5c49d0b0eaf7657493741c29
Redirect 301 /micro-measurements/list/product-11262 https://www.micro-measurements.com/instruments
Redirect 301 /micro-measurements/list/product-11271 https://www.micro-measurements.com/pca/instruments/digital_data_systems
Redirect 301 /micro-measurements/list/product-11272 https://www.micro-measurements.com/pca/detail/5c49d0b0eaf7657493741c1a
Redirect 301 /micro-measurements/list/product-11302 https://www.micro-measurements.com/pca/instruments/special_purpose_equipment
Redirect 301 /micro-measurements/list/product-11321 https://www.micro-measurements.com/pca/stress-analysis-gages/linear_patterns
Redirect 301 /micro-measurements/list/product-11322 https://www.micro-measurements.com/pca/stress-analysis-gages/tee_rosettes
Redirect 301 /micro-measurements/list/product-11323 https://www.micro-measurements.com/pca/stress-analysis-gages/rectangular_rosette
Redirect 301 /micro-measurements/list/product-11324 https://www.micro-measurements.com/pca/stress-analysis-gages/shear_torque_rosettes
Redirect 301 /micro-measurements/list/product-11325 https://www.micro-measurements.com/pca/stress-analysis-gages/delta_rosettes
Redirect 301 /micro-measurements/list/product-11373 https://www.micro-measurements.com/pca/instruments/digital_data_systems
Redirect 301 /micro-measurements/list/product-11516 https://www.micro-measurements.com/special-use-sensors
Redirect 301 /micro-measurements/list/product-11519 https://www.micro-measurements.com/gages/high-temperature
Redirect 301 /micro-measurements/list/product-11521 https://www.micro-measurements.com/pca/crack
Redirect 301 /micro-measurements/list/product-11524 https://www.micro-measurements.com/special-use-sensors
Redirect 301 /micro-measurements/list/product-11532 https://www.micro-measurements.com/pca/gages/high-temperature
Redirect 301 /micro-measurements/list/product-11533 https://www.micro-measurements.com/pca/gages/high-temperature
```

Products redirects (missing on MongoDB => set to default page - 33 out of 188):
```
Redirect 301 /micro-measurements/list/product-11004 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11036 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11037 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11038 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11120 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11350 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11364 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11365 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11366 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11367 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11368 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11369 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11370 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11371 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11372 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11403 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11404 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11405 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11517 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11520 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11526 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11554 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11555 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11556 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11557 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11558 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11559 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11560 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11561 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11562 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11563 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11565 https://www.micro-measurements.com/pca
Redirect 301 /micro-measurements/list/product-11574 https://www.micro-measurements.com/pca
```

Products redirects (automatically generated - 107 out of 188):
```
Redirect 301 /micro-measurements/list/product-11015 https://www.micro-measurements.com/pca/detail/5c49d0afeaf7657493741ba2
Redirect 301 /micro-measurements/list/product-11016 https://www.micro-measurements.com/pca/detail/5c49d0afeaf7657493741bac
Redirect 301 /micro-measurements/list/product-11017 https://www.micro-measurements.com/pca/detail/5c49d0afeaf7657493741bab
Redirect 301 /micro-measurements/list/product-11018 https://www.micro-measurements.com/pca/detail/5c49d0afeaf7657493741ba7
Redirect 301 /micro-measurements/list/product-11019 https://www.micro-measurements.com/pca/detail/5c49d0afeaf7657493741ace
Redirect 301 /micro-measurements/list/product-11020 https://www.micro-measurements.com/pca/detail/5c49d0afeaf7657493741acf
Redirect 301 /micro-measurements/list/product-11034 https://www.micro-measurements.com/pca/detail/5c49d0afeaf7657493741ab4
Redirect 301 /micro-measurements/list/product-11068 https://www.micro-measurements.com/pca/detail/5c49d0abeaf7657493741989
Redirect 301 /micro-measurements/list/product-11069 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419c7
Redirect 301 /micro-measurements/list/product-11070 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419c2
Redirect 301 /micro-measurements/list/product-11071 https://www.micro-measurements.com/pca/detail/5c49d0abeaf765749374198b
Redirect 301 /micro-measurements/list/product-11072 https://www.micro-measurements.com/pca/detail/5c49d0abeaf765749374198c
Redirect 301 /micro-measurements/list/product-11073 https://www.micro-measurements.com/pca/detail/5c49d0abeaf765749374198d
Redirect 301 /micro-measurements/list/product-11074 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419cd
Redirect 301 /micro-measurements/list/product-11075 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf7657493741970
Redirect 301 /micro-measurements/list/product-11076 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419d3
Redirect 301 /micro-measurements/list/product-11077 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419b8
Redirect 301 /micro-measurements/list/product-11078 https://www.micro-measurements.com/pca/detail/5c49d0aceaf76574937419f5
Redirect 301 /micro-measurements/list/product-11079 https://www.micro-measurements.com/pca/detail/5c49d0abeaf7657493741991
Redirect 301 /micro-measurements/list/product-11080 https://www.micro-measurements.com/pca/detail/5c49d0abeaf7657493741992
Redirect 301 /micro-measurements/list/product-11093 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419df
Redirect 301 /micro-measurements/list/product-11094 https://www.micro-measurements.com/pca/detail/5c49d0abeaf7657493741993
Redirect 301 /micro-measurements/list/product-11095 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf7657493741947
Redirect 301 /micro-measurements/list/product-11096 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf7657493741948
Redirect 301 /micro-measurements/list/product-11097 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf7657493741949
Redirect 301 /micro-measurements/list/product-11098 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf765749374194a
Redirect 301 /micro-measurements/list/product-11099 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419d7
Redirect 301 /micro-measurements/list/product-11100 https://www.micro-measurements.com/pca/detail/5c49d0abeaf7657493741994
Redirect 301 /micro-measurements/list/product-11104 https://www.micro-measurements.com/pca/detail/5c49d0afeaf7657493741b89
Redirect 301 /micro-measurements/list/product-11107 https://www.micro-measurements.com/pca/detail/5c49d0afeaf7657493741aca
Redirect 301 /micro-measurements/list/product-11109 https://www.micro-measurements.com/pca/detail/5c49d0afeaf7657493741ad2
Redirect 301 /micro-measurements/list/product-11111 https://www.micro-measurements.com/pca/detail/5c49d0afeaf7657493741ad6
Redirect 301 /micro-measurements/list/product-11114 https://www.micro-measurements.com/pca/detail/5c49d0afeaf7657493741b8b
Redirect 301 /micro-measurements/list/product-11118 https://www.micro-measurements.com/pca/detail/5c49d0afeaf7657493741af1
Redirect 301 /micro-measurements/list/product-11122 https://www.micro-measurements.com/pca/detail/5c49d0abeaf7657493741995
Redirect 301 /micro-measurements/list/product-11123 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419d8
Redirect 301 /micro-measurements/list/product-11124 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf7657493741973
Redirect 301 /micro-measurements/list/product-11125 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf7657493741974
Redirect 301 /micro-measurements/list/product-11126 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf7657493741975
Redirect 301 /micro-measurements/list/product-11138 https://www.micro-measurements.com/pca/detail/5c49d0afeaf7657493741a2e
Redirect 301 /micro-measurements/list/product-11154 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf7657493741972
Redirect 301 /micro-measurements/list/product-11155 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419e7
Redirect 301 /micro-measurements/list/product-11156 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419ea
Redirect 301 /micro-measurements/list/product-11189 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf7657493741976
Redirect 301 /micro-measurements/list/product-11190 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf7657493741977
Redirect 301 /micro-measurements/list/product-11191 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419b7
Redirect 301 /micro-measurements/list/product-11192 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419ba
Redirect 301 /micro-measurements/list/product-11193 https://www.micro-measurements.com/pca/detail/5c49d0abeaf7657493741998
Redirect 301 /micro-measurements/list/product-11194 https://www.micro-measurements.com/pca/detail/5c49d0abeaf7657493741999
Redirect 301 /micro-measurements/list/product-11195 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419bb
Redirect 301 /micro-measurements/list/product-11196 https://www.micro-measurements.com/pca/detail/5c49d0abeaf765749374199a
Redirect 301 /micro-measurements/list/product-11197 https://www.micro-measurements.com/pca/detail/5c49d0abeaf765749374199b
Redirect 301 /micro-measurements/list/product-11198 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf765749374194c
Redirect 301 /micro-measurements/list/product-11199 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf765749374194d
Redirect 301 /micro-measurements/list/product-11200 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf765749374194e
Redirect 301 /micro-measurements/list/product-11207 https://www.micro-measurements.com/pca/detail/5c49d0abeaf765749374199d
Redirect 301 /micro-measurements/list/product-11208 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419bc
Redirect 301 /micro-measurements/list/product-11209 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419a0
Redirect 301 /micro-measurements/list/product-11210 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419a1
Redirect 301 /micro-measurements/list/product-11224 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf7657493741978
Redirect 301 /micro-measurements/list/product-11225 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf7657493741979
Redirect 301 /micro-measurements/list/product-11230 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf765749374197b
Redirect 301 /micro-measurements/list/product-11241 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf765749374197c
Redirect 301 /micro-measurements/list/product-11243 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf765749374197e
Redirect 301 /micro-measurements/list/product-11244 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf765749374197f
Redirect 301 /micro-measurements/list/product-11248 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf7657493741952
Redirect 301 /micro-measurements/list/product-11249 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf765749374194f
Redirect 301 /micro-measurements/list/product-11250 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf7657493741946
Redirect 301 /micro-measurements/list/product-11251 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf765749374194b
Redirect 301 /micro-measurements/list/product-11256 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419e4
Redirect 301 /micro-measurements/list/product-11291 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419b2
Redirect 301 /micro-measurements/list/product-11292 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419a4
Redirect 301 /micro-measurements/list/product-11293 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419a6
Redirect 301 /micro-measurements/list/product-11294 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419a7
Redirect 301 /micro-measurements/list/product-11295 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419a8
Redirect 301 /micro-measurements/list/product-11296 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf7657493741950
Redirect 301 /micro-measurements/list/product-11297 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf7657493741951
Redirect 301 /micro-measurements/list/product-11298 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf7657493741981
Redirect 301 /micro-measurements/list/product-11299 https://www.micro-measurements.com/pca/detail/5c49d0abeaf7657493741982
Redirect 301 /micro-measurements/list/product-11300 https://www.micro-measurements.com/pca/detail/5c49d0abeaf7657493741984
Redirect 301 /micro-measurements/list/product-11301 https://www.micro-measurements.com/pca/detail/5c49d0b0eaf7657493741bf5
Redirect 301 /micro-measurements/list/product-11305 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419ae
Redirect 301 /micro-measurements/list/product-11307 https://www.micro-measurements.com/pca/detail/5c49d0abeaf7657493741988
Redirect 301 /micro-measurements/list/product-11312 https://www.micro-measurements.com/pca/detail/5c49d0abeaf7657493741985
Redirect 301 /micro-measurements/list/product-11315 https://www.micro-measurements.com/pca/detail/5c49d0abeaf7657493741997
Redirect 301 /micro-measurements/list/product-11327 https://www.micro-measurements.com/pca/detail/5c49d0abeaf7657493741990
Redirect 301 /micro-measurements/list/product-11328 https://www.micro-measurements.com/pca/detail/5c49d0aceaf76574937419f7
Redirect 301 /micro-measurements/list/product-11329 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419b5
Redirect 301 /micro-measurements/list/product-11330 https://www.micro-measurements.com/pca/detail/5c49d0aceaf76574937419f8
Redirect 301 /micro-measurements/list/product-11331 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419bd
Redirect 301 /micro-measurements/list/product-11332 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf7657493741980
Redirect 301 /micro-measurements/list/product-11333 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419a9
Redirect 301 /micro-measurements/list/product-11334 https://www.micro-measurements.com/pca/detail/5c49d0abeaf7657493741983
Redirect 301 /micro-measurements/list/product-11335 https://www.micro-measurements.com/pca/detail/5c49d0abeaf7657493741987
Redirect 301 /micro-measurements/list/product-11337 https://www.micro-measurements.com/pca/detail/5c49d0afeaf7657493741ac9
Redirect 301 /micro-measurements/list/product-11338 https://www.micro-measurements.com/pca/detail/5c49d0afeaf7657493741ad4
Redirect 301 /micro-measurements/list/product-11343 https://www.micro-measurements.com/pca/detail/5c49d0afeaf7657493741af0
Redirect 301 /micro-measurements/list/product-11376 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf7657493741945
Redirect 301 /micro-measurements/list/product-11377 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf7657493741953
Redirect 301 /micro-measurements/list/product-11518 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419e3
Redirect 301 /micro-measurements/list/product-11522 https://www.micro-measurements.com/pca/detail/5c49d0afeaf7657493741a24
Redirect 301 /micro-measurements/list/product-11523 https://www.micro-measurements.com/pca/detail/5c49d0afeaf7657493741acd
Redirect 301 /micro-measurements/list/product-11525 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419b3
Redirect 301 /micro-measurements/list/product-11527 https://www.micro-measurements.com/pca/detail/5c49d0abeaf76574937419c1
Redirect 301 /micro-measurements/list/product-11528 https://www.micro-measurements.com/pca/detail/5c49d0afeaf7657493741ac6
Redirect 301 /micro-measurements/list/product-11529 https://www.micro-measurements.com/pca/detail/5c49d0afeaf7657493741ac7
Redirect 301 /micro-measurements/list/product-11530 https://www.micro-measurements.com/pca/detail/5c49d0aaeaf7657493741965
```

General redirects - mapped but missing on new MM:
```
Redirect 301 /micro-measurements/applications/pcb https://www.micro-measurements.com/pcb
Redirect 301 /micro-measurements/customer-satisfaction https://www.micro-measurements.com/feedback
RedirectMatch 301 /micro-measurements/customer-satisfaction/(.*) https://www.micro-measurements.com/feedback
```

General redirects - mapped to default:
```

Redirect 301 /micro-measurements/press/2017/StrainSmart-9000-Data-Acquisition-Software/en https://www.micro-measurements.com/news
Redirect 301 /micro-measurements/stress-analysis-strain-gages/c5k-c4a https://www.micro-measurements.com/stress-analysis
Redirect 301 /micro-measurements/stress-analysis-strain-gages/instruction-list https://www.micro-measurements.com/stress-analysis
```

General redirects - valid:
```
Redirect 301 /micro-measurements https://www.micro-measurements.com
Redirect 301 /micro-measurements/about-us https://www.micro-measurements.com/about
Redirect 301 /micro-measurements/applications https://www.micro-measurements.com/applications
Redirect 301 /micro-measurements/applications/aluminum https://www.micro-measurements.com/applications/aluminum
Redirect 301 /micro-measurements/applications/composites https://www.micro-measurements.com/applications/composite-content
Redirect 301 /micro-measurements/applications/concrete-rock https://www.micro-measurements.com/applications/concrete
Redirect 301 /micro-measurements/applications/glass https://www.micro-measurements.com/applications/glass
Redirect 301 /micro-measurements/applications/steel https://www.micro-measurements.com/applications/steel
Redirect 301 /micro-measurements/applications/structural-health https://www.micro-measurements.com/applications/structural-health
Redirect 301 /micro-measurements/contacts https://www.micro-measurements.com/contact
RedirectMatch 301 /micro-measurements/contacts/(.*) https://www.micro-measurements.com/contact
Redirect 301 /micro-measurements/contact-us https://www.micro-measurements.com/contact
RedirectMatch 301 /micro-measurements/contact-us/(.*) https://www.micro-measurements.com/contact
Redirect 301 /micro-measurements/databooks https://www.micro-measurements.com/knowledge-base/databooks
Redirect 301 /micro-measurements/installation-accessories https://www.micro-measurements.com/accessories
Redirect 301 /micro-measurements/installation-accessories/adhesives https://www.micro-measurements.com/accessories
Redirect 301 /micro-measurements/installation-accessories/application-kits https://www.micro-measurements.com/accessories
Redirect 301 /micro-measurements/installation-accessories/msds-list https://www.micro-measurements.com/safety-data-sheets-sds
Redirect 301 /micro-measurements/installation-accessories/protective-coatings https://www.micro-measurements.com/accessories
Redirect 301 /micro-measurements/installation-accessories/sds-list https://www.micro-measurements.com/safety-data-sheets-sds
Redirect 301 /micro-measurements/instruments https://www.micro-measurements.com/instruments
RedirectMatch 301 /micro-measurements/instruments/(.*) https://www.micro-measurements.com/instruments
Redirect 301 /micro-measurements/photo-stress-plus https://www.micro-measurements.com/photostress
RedirectMatch 301 /micro-measurements/photo-stress-plus/(.*) https://www.micro-measurements.com/photostress
Redirect 301 /micro-measurements/press https://www.micro-measurements.com/news
RedirectMatch 301 /micro-measurements/press/2011/(.*) https://www.micro-measurements.com/news
RedirectMatch 301 /micro-measurements/press/2012/(.*) https://www.micro-measurements.com/news
RedirectMatch 301 /micro-measurements/press/2013/(.*) https://www.micro-measurements.com/news
RedirectMatch 301 /micro-measurements/press/2014/(.*) https://www.micro-measurements.com/news
RedirectMatch 301 /micro-measurements/press/2015/(.*) https://www.micro-measurements.com/news
RedirectMatch 301 /micro-measurements/press/2016/(.*) https://www.micro-measurements.com/news
Redirect 301 /micro-measurements/press/2017/advanced-sensors-technology-strain-gages/en https://www.micro-measurements.com/press/micro-measurements-announces-successful-integration-advanced-sensors-technology-strain-gage
Redirect 301 /micro-measurements/press/2017/Global-Market-Introduction-of-Free-Filament-Wire-Strain-Gages-and-Ceramic-Cements-for-Extreme-High-Temperature-Environments/en https://www.micro-measurements.com/press/micro-measurements®-announces-global-market-introduction-free-filament-wire-strain-gages-and
Redirect 301 /micro-measurements/press/2017/miniature-lightweight-hybrid-sensors-for-force-displacement-pressure-strain-acceleration-measurements/en https://www.micro-measurements.com/press/micro-measurements-introduces-miniature-lightweight-hybrid-sensors-force-displacement-pressure
Redirect 301 /micro-measurements/press/2017/Pre-attached-Teflon-Leadwire-Option-for-High-Temperature-Experimental-Stress-Analysis/en https://www.micro-measurements.com//press/micro-measurements®-introduces-pre-attached-teflon-leadwire-option-high-temperature
Redirect 301 /micro-measurements/press/2017/Quick-Turn-Program/en https://www.micro-measurements.com/press/micro-measurements-introduces-worldwide-quick-turn-program
Redirect 301 /micro-measurements/press/2017/s5060-multi-grid-transducer-class-strain-gage-in-advanced-sensors-technology/en https://www.micro-measurements.com/press/micro-measurements-introduces-transducer-class-multi-grid-strain-sensors-multi-axis-force
Redirect 301 /micro-measurements/press/2017/S5198-miniature-planar-rosette-strain-gage-pattern-for-PCB-testing/en https://www.micro-measurements.com/press/micro-measurements-announces-global-market-introduction-miniature-planar-rosette-strain-gage
Redirect 301 /micro-measurements/quality-assurance https://www.micro-measurements.com/knowledge-base/document-library#qual-link
Redirect 301 /micro-measurements/related https://www.micro-measurements.com/resources
Redirect 301 /micro-measurements/stress-analysis-strain-gages https://www.micro-measurements.com/stress-analysis
Redirect 301 /micro-measurements/stress-analysis-strain-gages/all-linear-patterns https://www.micro-measurements.com/pca/stress-analysis-gages/linear_patterns
Redirect 301 /micro-measurements/stress-analysis-strain-gages/all-rectangular-rosette https://www.micro-measurements.com/pca/stress-analysis-gages/rectangular_rosettes
Redirect 301 /micro-measurements/stress-analysis-strain-gages/all-shear-torque-rosettes https://www.micro-measurements.com//pca/stress-analysis-gages/shear_torque_rosettes
Redirect 301 /micro-measurements/stress-analysis-strain-gages/all-tee-rosettes https://www.micro-measurements.com/pca/stress-analysis-gages/tee_rosettes
Redirect 301 /micro-measurements/stress-analysis-strain-gages/appnotes-list https://www.micro-measurements.com/knowledge-base/document-library
Redirect 301 /micro-measurements/stress-analysis-strain-gages/c2a-l2a https://www.micro-measurements.com/gages/l2a-c2a
Redirect 301 /micro-measurements/stress-analysis-strain-gages/calculator-list https://www.micro-measurements.com/calculators
RedirectMatch 301 /micro-measurements/stress-analysis-strain-gages/calculators/ta/(.*) https://www.micro-measurements.com/calculators
RedirectMatch 301 /micro-measurements/stress-analysis-strain-gages/calculators/tn/(.*) https://www.micro-measurements.com/document-library
Redirect 301 /micro-measurements/stress-analysis-strain-gages/crack https://www.micro-measurements.com/special-use-sensors
Redirect 301 /micro-measurements/stress-analysis-strain-gages/delta-rosettes https://www.micro-measurements.com/delta-rosette
Redirect 301 /micro-measurements/stress-analysis-strain-gages/displacement https://www.micro-measurements.com/special-use-sensors
Redirect 301 /micro-measurements/stress-analysis-strain-gages/high-temperature https://www.micro-measurements.com/products/high-temperature
RedirectMatch 301 /micro-measurements/stress-analysis-strain-gages/high-temperature/(.*) https://www.micro-measurements.com/products/high-temperature
Redirect 301 /micro-measurements/stress-analysis-strain-gages/knowledge-base-list https://www.micro-measurements.com/resources
Redirect 301 /micro-measurements/stress-analysis-strain-gages/linear-pt015-pt032 https://www.micro-measurements.com/stress-analysis
Redirect 301 /micro-measurements/stress-analysis-strain-gages/linear-pt060-pt062 https://www.micro-measurements.com/stress-analysis
Redirect 301 /micro-measurements/stress-analysis-strain-gages/linear-pt125-pt187 https://www.micro-measurements.com/stress-analysis
Redirect 301 /micro-measurements/stress-analysis-strain-gages/linear-pt250-2 https://www.micro-measurements.com/stress-analysis
Redirect 301 /micro-measurements/stress-analysis-strain-gages/Option-SP35-for-CEA-and-WK https://www.micro-measurements.com/stress-analysis
Redirect 301 /micro-measurements/stress-analysis-strain-gages/other-linear-patterns https://www.micro-measurements.com/stress-analysis
Redirect 301 /micro-measurements/stress-analysis-strain-gages/other-rectangular-rosettes https://www.micro-measurements.com/stress-analysis
Redirect 301 /micro-measurements/stress-analysis-strain-gages/other-rosettes https://www.micro-measurements.com/stress-analysis
Redirect 301 /micro-measurements/stress-analysis-strain-gages/other-tee-rosettes https://www.micro-measurements.com/stress-analysis
Redirect 301 /micro-measurements/stress-analysis-strain-gages/pressure https://www.micro-measurements.com/stress-analysis
Redirect 301 /micro-measurements/stress-analysis-strain-gages/rectangular-rosette-0.014to0.030 https://www.micro-measurements.com/stress-analysis
Redirect 301 /micro-measurements/stress-analysis-strain-gages/rectangular-rosette-0.031to0.062 https://www.micro-measurements.com/stress-analysis
Redirect 301 /micro-measurements/stress-analysis-strain-gages/rectangular-rosette-0.120to0.250 https://www.micro-measurements.com/stress-analysis
Redirect 301 /micro-measurements/stress-analysis-strain-gages/residual-stress https://www.micro-measurements.com/special-use-sensors
Redirect 301 /micro-measurements/stress-analysis-strain-gages/Rosettes-pt062 https://www.micro-measurements.com/stress-analysis
Redirect 301 /micro-measurements/stress-analysis-strain-gages/Rosettes-pt120-pt250 https://www.micro-measurements.com/stress-analysis
Redirect 301 /micro-measurements/stress-analysis-strain-gages/technotes-list https://www.micro-measurements.com/document-library
Redirect 301 /micro-measurements/stress-analysis-strain-gages/tee-rosette-0.050to0.062 https://www.micro-measurements.com/stress-analysis
Redirect 301 /micro-measurements/stress-analysis-strain-gages/tee-rosette-0.120to0.250 https://www.micro-measurements.com/stress-analysis
Redirect 301 /micro-measurements/stress-analysis-strain-gages/temperature-rtd https://www.micro-measurements.com/products
Redirect 301 /micro-measurements/stress-analysis-strain-gages/weldable https://www.micro-measurements.com/gages/high-temperature
Redirect 301 /micro-measurements/superstock https://www.micro-measurements.com/super-stock
Redirect 301 /micro-measurements/training-programs https://www.micro-measurements.com/training
RedirectMatch 301 /micro-measurements/training-programs/(.*) https://www.micro-measurements.com/training
Redirect 301 /micro-measurements/transducer-class-strain-gages https://www.micro-measurements.com/transducer-class
RedirectMatch 301 /micro-measurements/transducer-class-strain-gages/(.*) https://www.micro-measurements.com/transducer-class
Redirect 301 /micro-measurements/university https://www.micro-measurements.com/educators
RedirectMatch 301 /micro-measurements/university/(.*) https://www.micro-measurements.com/educators
Redirect 301 /micro-measurements/videos https://www.micro-measurements.com/videos
```

[Configuration manual](https://httpd.apache.org/docs/2.4/rewrite/remapping.html)