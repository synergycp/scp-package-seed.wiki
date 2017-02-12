1. Come up with a unique package folder name, which must be all lower case letters, no spaces.
2. Clone base package (`scp-package-seed`) into `packages/` folder of Synergy: `git clone git@github.com:synergycp/scp-package-seed.git <Your package's folder name>`
3. Change namespace in all files accordingly (replace `ExamplePackage` with your namespace)
4. Update `.env` in main Synergy installation and run `php artisan config:cache`.