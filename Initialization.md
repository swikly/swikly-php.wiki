# Initialization

## Composer

```bash
composer require swikly/sdk
```

Once it's installed you need to require it in your file.

```PHP
<?php
// 1. Load the composer file.
require 'vendor/autoload.php';

use Swikly\SwiklyAPI;
use Swikly\Swik;

```

## Manual installation

Download the sources from GitHub.

Once downloaded you need to require the init file:

```PHP
<?php

require_once('/path/to/swikly-php/init.php');

use Swikly\SwiklyAPI;
use Swikly\Swik;

```

To be able to use the API correctly you need to be authenticated.

Once you have created your user account on [Swikly](https://swikly.com) you can ask for your API credentials.

Then you just need to create a SwiklyAPI object to be able to create or remove swiks.

```PHP
<?php
$swkAPI = new SwiklyAPI('Your_Api_Key', 'YOUR_API_SECRET', 'developement');
```

Parameters:

1. Api Key: provided by Swikly if you have an account and requested your credentials.
2. Api Secret: provided by Swikly if you have an account and requested your credentials.
3. Type: 'development' or 'production'. The 'development' type lets you test the API on our sandbox environment.

You will use the SwiklyAPI object to communicate with the API in order to:

* [[ Create a Swik ]]
* [[ Delete a Swik ]]
* [[ Get the list of your Swiks ]]
* [[ Make a Direct Swik ]]

[[Back to menu|Home]]