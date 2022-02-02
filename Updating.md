## How-To-Update

### Getting Started:
* All data is saved when performing an update including all plans, user balances etc...
* Before you update, make sure your Pterodactyl is running the latest version

### Automatic Updating
1. `cd /var/www/pterodactyl`
2. `php artisan billing:install`
3. Yeah, it's that easy. You're done.

### Manual Updating
1. Download latest billing module files
2. Connect using FTP and enter `/var/www/pterodactyl`
3. Upload all billing module files
4. migrate database: `php artisan migrate --path=/database/migrations/billing`
5. run `yarn build:production`


