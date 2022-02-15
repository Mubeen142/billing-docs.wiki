## How-To-Update

### Getting Started:
* All data is saved when performing an update including all plans, user balances etc...
* Before you update, make sure your Pterodactyl is running the latest version

### Automatic Updating
1. `cd /var/www/pterodactyl && php artisan billing:inst`
2. `cd /var/www/pterodactyl && php artisan billing:install stable {license_key}`

### Manual Updating
1. Upload all the folders you see to "/var/www/pterodactyl" ( Enable option to overwrite old files )
2. Edit file "config/app.php" and paste this string "'Bill' => Pterodactyl\Models\Billing\Bill::class," after line "'View' => Illuminate\Support\Facades\View::class," at the end of the file
3. Open Command Line and run the following command: php artisan migrate --path=/database/migrations/billing
4. You'll see that the Billing system is now Installed, however there are few more steps left.
5. Build Panel assets by running "yarn build:production", guide can be found here: https://pterodactyl.io/community/customization/panel.html
6. Activate your Billing License ( Admin Area -> Billing Settings -> Update -> Enter a valid license key) You can request a unique license key @ our Discord server
7. Navigate to Admin Area -> Application API -> Create a new Application API select Read and Write for all options; Paste API in Admin Area -> Billing -> In the top field called "API settings"
8. You're all set, and ready to go!


