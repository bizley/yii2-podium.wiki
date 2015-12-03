# Requirements

- Yii 2 (tested with 2.0.6)
- PECL intl extension >= 2.0.0 (required by [zelenin/slugifier](https://github.com/zelenin/slugifier))

# 6 STEPS INSTALLATION

## 1. Extension Installation

The preferred way to install Podium is through [Composer](https://getcomposer.org/).

Run command ```php composer.phar require bizley/podium "*"``` or add ```"bizley/podium": "*"``` to the ```require``` section of your composer.json.

## 2. Extension Configuration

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
        ],
    ],

```allowedIPs``` add this option with your IP address if you want to run Podium installation on a remote server.

With this configuration Podium takes care of user identity which means that users can register and sign in independently from the main application (and because of that user signed in to the application will not be signed in to the Podium and vice versa).

If you would like Podium to inherit user application's identity (so users signed in to the application will be signed in to the Podium as well) set ```'podium'``` configuration key as following:

    'podium' => [
        'class' => 'bizley\podium\Module',
        'allowedIPs' => ['xxx.xxx.xxx.xxx'] // optional
        'userComponent' => 'inherit',
        'adminId' => 1, // optional
        'userPasswordField' => 'user_pass_hash', // optional
    ],

```userComponent``` with 'inherit' value tells Podium to inherit user identity  
```adminId``` in case of 'userComponent' = 'inherit' add this option with ID of existing user that should be the main Podium administrator - in most cases it should be ID of your application's account  
```userPasswordField``` in case of 'userComponent' = 'inherit' add this option with the name of database column storing user's password hash **if** it is not default ```password_hash```

Read more about this mode in [Inherited User Identity] section.

## 3. Extension Console Configuration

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

## 4. Podium Installation

Go to the ```/podium``` url of your application. It will redirect you to the ```/podium/install``` url.  
Click **Start Podium Installation** button.

Podium will create all database tables and prepare administrator account.

## 5. Podium Configuration

Sign in to Podium using administrator account.  
Go to the Administration section and then click the Settings tab.  
Modify all necessary fields (make sure you set proper **Podium "From" email address** - otherwise there might be a problem with sending emails).

## 6. Cron job

Add and customize the following cron job:

    */2	* * * * php /path/to/your/application/yii podium/queue/run &>/dev/null

This will try to send up to 100 emails every other minute.