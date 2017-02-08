# Delete a swik

Before reading this make sure you understood the [[ Initialization ]] process. It will be required for the Step 3.

## 1 - Create a swik object ##

```PHP
<?php
$swik = new Swik();
```

## 2 - Set the swik's informations ##

The Id is your Id that you provide when you created the swik.

```PHP
<?php
$swik->setSwikId("YOUR_ID");
```

## 3 - Canceling / Deleting a swik ##

The deleteSwik function make a call on the swikly api. If Id is correct the swik is deleted.

```PHP
<?php
$result = $swkAPI->deleteSwik($swik);
```

## 4 - Handling the result ##

* If no error happened, a status 'ok' is returned and the swik is correctly deleted.
* If there is an error with the Id that you set or with the Swikly API itself you can hande it as you prefer.

```PHP
<?php
if ($result['status'] == 'ok') {
    echo "Swik deleted correctly";
} else {
    echo "Failed delete swik";
    echo "Error = " . $result['message'];
}
```

## 5 - Full code ##

```PHP
<?php
// 1. Load the composer file.
require 'vendor/autoload.php';

use Swikly\SwiklyAPI;
use Swikly\Swik;

$swkAPI = new SwiklyAPI('Your_Api_Key', 'YOUR_API_SECRET', 'development');

// Create a swik object
$swik = new Swik();

// Set the Id you used to create it
$swik->setSwikId("YOUR_ID");

// Deleting the swik
$result = $swkAPI->deleteSwik($swik);

// Print result of the operation
if ($result['status'] == 'ok') {
    echo "Swik deleted correctly";
} else {
    echo "Failed delete swik";
    echo "Error = " . $result['message'];
}
```
[[<< Create a Swik|Create a Swik]] || [[Back to home|Home]] || [[Get the list of your Swiks >>|Get the list of your Swiks]]