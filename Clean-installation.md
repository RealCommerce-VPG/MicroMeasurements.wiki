Note: all commands should run using `sudo`.

Web server, Monarch products:

1. Got to `/var/www/html`.
2. Git clone `vpg-monarch-mm` repository.
3. Enter cloned repository directory.
4. Create `sites/default/files` folder.
5. Under folder above, create `custom_search`, `ctools`, `composer`, `honeypot`, `feeds`, `css` and `js` folders.
6. Assign ownership of `sites/default/files` and all sub folders to `apache`: 
   **`chown -R apache:apache sites/default/files`**
7. Enter `sites/all/modules` folder.
8. Clone `vpg-d7-module-pca-client-dev` repository and rename folder to `pca_client`.
9. Clone `vpg-d7-module-mm-calcs-dev` repository and rename folder to `vpg_mm_calculator`.
10. Clone `vpg-d7-vpg_docs-mm_dev` repository and rename folder to `vpg_docs`.
11. Assign ownership of above modules to `ec2-user`: 
    **`chown -R ec2-user:ec2-user pca_client vpg_mm_calculator vpg_docs`**
12. Enter `sites/all/libraries` folder.
13. Clone `vpg-d7-library-pca-client-dev` repository and rename folder to `pca_client`.
14. Clone `vpg-d7-library-mm-calcs-dev` repository and rename folder to `vpg_mm_calculator`.
15. Clone `vpg-d7-vpg_docs-lib-mm_dev` repository and rename folder to `vpg_docs`.
16. Assign ownership of above librariesto `ec2-user`: 
    **`chown -R ec2-user:ec2-user pca_client vpg_mm_calculator vpg_docs`**
17. Configure Apache.

