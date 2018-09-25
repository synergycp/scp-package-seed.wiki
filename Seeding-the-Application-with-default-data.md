You can seed the application with some start data using:

```bash
/scp/docker/bin/scp-exec php_server php artisan db:seed
```

Then, you can login as an admin using the default dev credentials:

```
Username: dev
Password: scp-dev
```

There are 100 client accounts pre-seeded. The emails for the accounts are `test1@dev.synergycp.com` through `test100@dev.synergycp.com`. The password for every account is `scp-dev`. 