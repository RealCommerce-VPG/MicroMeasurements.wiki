- Install required dependencies: `yum install git php-devel make gcc openssl-devel`
- Build the driver:
  - `cd /tmp`
  - `git clone https://github.com/mongodb/mongo-php-driver.git`
  - `cd mongo-php-driver/`
  - `git checkout v1.5` (if needed for MongoDB v2.6, use `v1.4`)
  - `git submodule update --init`
  - `phpize`
  - `./configure --with-php-config=/usr/bin/php-config --with-mongodb-ssl=openssl`
  - `make all`
  - `sudo make install`
- Configure php.ini: add `"extension=mongodb.so"`
- Restart Apache: `systemctl restart httpd.service`
- If using PHP 7, restart `php-fpm` : `sudo systemctl restart php-fpm`
- At `devel/phpinfo`, verify mongoDB support is enabled:

![chrome_gethj6ya2t](https://user-images.githubusercontent.com/17882245/49148228-78b53280-f30f-11e8-8304-2a6df7b27ef7.png)
