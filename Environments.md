
### Serves:
- Dev (North Virginia on AWS):
  - Web: 54.203.154.47 `bluejay.vpg-web.com`
  - App: 54.244.151.130 `54.244.151.130`
  - Auth: 52.36.162.139 `rocketred.vpg-web.com` 
  - MongoDB replica: `jle`

- Staging (North Virginia on AWS):
  - Web: 54.69.79.238
  - App: 54.202.252.221
  - Auth: 52.36.162.139

- Prod (Oregon on AWS):
  - Web: 54.86.168.8, MongoDB `johnny-thunder.vpg-web.com`
  - App: 34.232.117.37, MongoDB `ambush-bug.vpg-web.com`
  - Auth: 54.172.31.199, MongoDB `earth-1.vpg-web.com`
  - MongoDB replica: `earth-1`

- Monarch Dev:
  - Web: 52.11.117.143
  - Auth: 52.36.162.139

### PCA Admin (Drupal):

 - Dev (`54.244.151.130 www/pca-drupal`): http://dev.pca.vpg-web.com
 - Prod (`34.232.117.37 www/pca-d7`): https://products.vpg-web.com

  Credentials: sagivl | VPGwebVPG

### Environments:
- Monarch Dev: http://dev.monarch.micro-measurements.com/pca/  (52.11.117.143)
- Monarch Search: http://dev.search.micro-measurements.com/ (54.203.154.47)
```
      'database' => 'mm_dev_new',
      'username' => 'vpg',
      'password' => 'xxx',
      'host' => '52.36.162.139',
      'port' => '',
      'driver' => 'mysql',
```
- Old website: http://www.vishaypg.com/micro-measurements/ (98.101.180.207)
- http://stage.micro-measurements.com/ && http://admin.micro-measurements.com/ (54.69.79.238)
```
      'database' => 'mm_stage',
      'username' => 'vpg',
      'password' => 'xxx',
      'host' => '52.36.162.139',
      'port' => '',
      'driver' => 'mysql',
```