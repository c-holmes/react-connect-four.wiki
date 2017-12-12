### Prod Pushing
Compile production code by `npm run build`

### Prod Syncing
```
rsync -a public/ root@IPADDR:/var/www/connect4/public
```