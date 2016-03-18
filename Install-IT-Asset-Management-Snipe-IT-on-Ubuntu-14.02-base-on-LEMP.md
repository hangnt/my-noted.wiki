Snipe-IT is a Free Open Source (FOSS) project for IT asset management, to enable IT departments to track who has which laptop, when it was purchased, which software licenses and accessories are available, and so on.

REQUIREMENTS

- Already installed LEMP or LAPM on Ubuntu.

SETUP

1. Clone source code to the root folder.
wget https://github.com/snipe/snipe-it/archive/master.zip
unzip master.zip

2. Configuration

*** Update server's hostname in the production array. Type hostname from a terminal prompt on the machine. The environmental variable section of bootstrap/start.php minght look like:
 $env = $app->detectEnvironment( [
            'local'      => [ 'homestead', 'AlisonMBP' ],
            'travis-ci'  => getenv('APP_ENV') == 'travis-ci',
            'staging'    => [ 'stagingweb01' ],
            'production' => [ 'Snipeit' ]
        ] );

*** Set timezone and language preferences ****

'timezone' => 'Asia/Ho_Chi_Minh',
'locale' => 'en',

*** Edit database settings ***
Copy the example database config from app/config/production/database.example.php to app/config/production/database.php. Update the file app/config/production/database.php with your database name and credentials, replacing snipeit_laravel with your database name, travis with your database username, and so on:

'mysql'=> array(
    'driver'   => 'mysql',
    'host'     => 'localhost',
    'database' => 'snipeit_laravel',
    'username' => 'travis',
    'password' => '',
    'charset'  => 'utf8',
    'collation'=> 'utf8_unicode_ci',
    'prefix'   => '',
),

*** Edit Mail settings ***

Copy the example mail config from app/config/production/mail.example.php to app/config/production/mail.php, and update the new app/config/production/mail.php file with your settings for SMTP server, email username and password.

These settings will be used to send emails to your users, when they register and when they request a password reset.

While your mail settings will vary depending on how you've set up your server, the one line you must change regardless of your configuration is:

'from' => array('address' => null, 'name' => null),
Make sure as you edit this section that you change the values, not the keys. For example,

'from' => array('address' => 'me@example.com', 'name' => 'John Smith'),
is correct, while

'from' => array('me@example.com' => null, 'John Smith' => null),
is incorrect and will cause errors when it tries to send email.

Make sure you enclose your values in single quotes. For example,

'username' => 'myusername',
is correct, while

'username' => myusername,
is incorrect and will cause errors when it tries to send email.

If you don't have an SMTP server to use, you can set the driver value to mail:

'driver' => 'mail',

*** Set Directory Permission ***

chmod -R 755 app/storage
chmod -R 755 app/private_uploads
chmod -R 755 public/uploads

*** Install dependencies with composer ***
cd <install-dir>
curl -sS https://getcomposer.org/installer | php
php composer.phar install --no-dev --prefer-source

php artisan app:install --env=production

The output of your terminal windows should show you a generated secret key.

Update the value of key in your app/config/production/app.php file with the newly generated secret key.

*** Update document root on nginx configuration.

Done!!!

