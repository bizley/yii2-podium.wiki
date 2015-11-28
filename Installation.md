# Requirements

- Yii 2 (tested with 2.0.6)
- PECL intl extension >= 2.0.0 (required by zelenin/slugifier)

# Extension Installation

The preferred way to install Podium is through [Composer](https://getcomposer.org/).

Run command ```php composer.phar require bizley/podium "*"``` or add ```"bizley/podium": "*"``` to the ```require``` section of your composer.json.

# Extension Configuration

Update or add the following lines to your configuration file:

    'bootstrap' => ['log', 'podium'],
    'components' => [
        'db' => [
            'class' => 'yii\db\Connection',
            'dsn' => 'mysql:host=host_address;dbname=database_name',
            'username' => 'username',
            'password' => 'password',
            'charset' => 'utf8',
            'enableSchemaCache' => true
        ],
    ],
    'modules' => [
        'podium' => [
            'class' => 'bizley\podium\Module',
            'allowedIPs' => ['xxx.xxx.xxx.xxx'] // optional
            'userComponent' => 'inherit', // optional
            'adminId' => 1, // optional
        ],
    ],

```allowedIPs``` add this option with your IP address if you want to run Podium installation on a remote server  
```userComponent``` add this option with 'inherit' value if you **don't want** Podium to take over the User Identity handling (see [Inherited User Identity])  
```adminId``` in case of 'userComponent' = 'inherit' add this option with ID of existing user that should be the main Podium administrator

# Extension Console Configuration

Update or add the following lines to your console configuration file:

    'modules' => [
        'podium' => 'bizley\podium\Module',
    ],
    'components' => [
        'db' => [
            'class' => 'yii\db\Connection',
            'dsn' => 'mysql:host=host_address;dbname=database_name',
            'username' => 'username',
            'password' => 'password',
            'charset' => 'utf8',
            'enableSchemaCache' => true
        ],
        'mailer' => [
            'class' => 'yii\swiftmailer\Mailer',
            'useFileTransport' => false,
            'transport' => [
                'class' => 'Swift_SmtpTransport',
                'host' => '',
                'username' => '',
                'password' => '',
                'port' => '',
                'encryption' => '',
            ],
        ],
    ],

Configure mailer components so Podium can send emails.

# Podium Installation

Go to the ```/podium``` url of your application. It should redirect you to the ```/podium/install``` url.  
Click **Start Podium Installation** button.

Podium should create all database tables and prepare administrator account.

# Podium Configuration

Sign in to Podium using administrator account.  
Go to the Administration section and then click the Settings tab.  
Modify all necessary fields (make sure you set proper **Podium "From" email address** - otherwise there might be a problem with sending emails).

# Cron job

Add and customize the following cron job:

    */2	* * * * php /path/to/your/application/yii podium/queue/run &>/dev/null

This will try to send up to 100 emails every other minute.