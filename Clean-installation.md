## Web server:

_Note_: all commands should run using **`sudo`**.

- Got to `/var/www/html`.
- Git clone `vpg-monarch-mm` repository.
- Rename cloned folder to whatever we need (`mm_latest` for example).
- Assign ownership of cloned folder and all sub folders to `ec2-user`: **`chown -R ec2-user:ec2-user mm_latest/`**
- Enter cloned repository directory.
- Create `sites/default/files` folder: **`mkdir sites/default/files`**
- Under folder above, create `custom_search`, `ctools`, `composer`, `honeypot`, `feeds`, `css` and `js` folders: **`mkdir custom_search ctools composer honeypot feeds css js`**
- Assign ownership of `sites/default/files` and all sub folders to `apache`: 
   **`chown -R apache:apache sites/default/files`**
- Enter `sites/all/modules` folder.
- If exists, delete `mm_docs` folder.
- Clone `mm_docs` repository.
- Clone `vpg-d7-module-mm-calcs-dev` repository and rename folder to `vpg_mm_calculator`.
- Clone `vpg-d7-vpg_docs-mm_dev` repository and rename folder to `vpg_docs`.
- Clone `vpg-d7-module-pca-client-dev` repository and rename folder to `pca_client`.
- Under `pca_client` checkout `dev` branch.
- Assign ownership of above modules to `ec2-user`: 
    **`chown -R ec2-user:ec2-user mm_docs pca_client vpg_mm_calculator vpg_docs`**
- Enter `sites/all/libraries` folder.
- Clone `vpg-d7-library-pca-client-dev` repository and rename folder to `pca_client`.
- Clone `vpg-d7-library-mm-calcs-dev` repository and rename folder to `vpg_mm_calculator`.
- Clone `vpg-d7-vpg_docs-lib-mm_dev` repository and rename folder to `vpg_docs`.
- Assign ownership of above libraries to `ec2-user`: 
    **`chown -R ec2-user:ec2-user pca_client vpg_mm_calculator vpg_docs`**
- If `NodeJS` is not installed already, install it using [nvm](https://nodesource.com/blog/installing-node-js-tutorial-using-nvm-on-mac-os-x-and-ubuntu/). Use `6.12` version.
- Under `sites/all/libraries/vpg_mm_calculator`, run `npm i`.
- Assign ownership of `node_modules` to `ec2-user`: **`chown -R ec2-user:ec2-user node_modules/`**
- Configure `sites/default/settings.php` with 3 DBs (default, pca and mongodb).
- Configure Apache. When done, restart `httpd` and `php-fpm`.
- [Install MongoDb PHP driver](https://github.com/RealCommerce-VPG/MicroMeasurements/wiki/Install-MongoDb-PHP-driver).
- Using Drush, set `pca_client_access_key` (running Cron should set it as well).
- Check PCA client configuration: `/admin/config/content/pca_client`
- Create `sites/default/translations` folder: **`mkdir sites/default/translations`**, with `apache:apache` ownership.
- As Admin, go to `admin/config/regional/translate/update` and pull latest translations for Drupal modules API.


