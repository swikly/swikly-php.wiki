#Make a Direct Swik

## A Direct Swik you said ?

#### - What is a Direct Swik ?

* It is a new way of integrating Swikly in you own website.

#### - How does it work ?

* When you're creating a new Swik, we are sending you back a redirection URL to our website. Once you redirect your client to that address, he has to confirm the form with all his informations and fill his credit card details.

* If his credit card informations are right we are redirecting him to the callback URL that you gave us and the money is secured by our system.

#### - How could I be sure that it worked ?

* Go to [Swikly](https://swikly.com) and login into your account. On your dashboard you'll be able to see all your swiks.


## Technical informations

Before looking at this make sure you understood the [[ Initialization ]]

It will be required for the Step 3.

All the information are for the server side.

Full examples are availables in the *examples/* folder of this repository.

## 1 - Create a swik object ##

```PHP
<?php
$swik = new Swik();
```

## 2 - Set all the informations for your swik ##

Optional parameters:

* ClientFirstName, ClientLastName, ClientPhoneNumber, SendEmail.

* SendEmail: If *"true"* Swikly send an email to the client to warn him about the newly created Swik. If false, the client is not warned about the creation of the swik, he will just receive a confirmation once he will validate the Swik.
You need to use a string. By default the value is *"true"*. Possible values: *"true"*, *"false"*. All other values are converted to *"false"* automatically.

All the others parameters are **REQUIRED**.
```PHP
<?php
$swik->setClientFirstName($userData['firstName'])
    ->setClientLastName($userData['lastName'])
    ->setClientEmail($userData['emailUser'])
    ->setClientPhoneNumber($userData['phoneNumber'])
    ->setClientLanguage($userData['language'])
    ->setSwikAmount("35")
    ->setSwikDescription("A short description of the swik")
    ->setSwikEndDay("12")
    ->setSwikEndMonth("04")
    ->setSwikEndYear("2017")
    ->setSwikId($id)
    ->setSendEmail("true")
    ->setSwikType("security deposit") // "reservation" or "security deposit" used only when setSendEmail("true")
    ->setCallbackUrl('http://mywebsite.com/confirmation');
```

## 3 - Creating the new swik ##

The newDirectSwik function make a call on the swikly api. If all the informations are correct the swik is created and you receive the redirect URL.

```PHP
<?php
$result = $swkAPI->newDirectSwik($swik);
```

## 4 - Handling the result ##

* If no error happened, a status 'ok' is returned with the redirect link.
* If an error happened the status is set to 'ko' and an error message is set.

```PHP
<?php
if ($result['status'] == 'ko') {
    error_log("Failed to create a swik " . $result['message']);
}
echo $result;
```

## 5 - Full code ##

```PHP
<?php
// 1. Load the composer file.
require 'vendor/autoload.php';

use Swikly\SwiklyAPI;
use Swikly\Swik;

$swkAPI = new SwiklyAPI('Your_Api_Key', 'YOUR_API_SECRET', 'developement');

function makeNewDirectSwik($id, $userData) {
    // Create a Swik object
    $swik = new Swik();

    // Set all the Swik informations
    $swik->setClientFirstName($userData['firstName'])
        ->setClientLastName($userData['lastName'])
        ->setClientEmail($userData['emailUser'])
        ->setClientPhoneNumber($userData['phoneNumber'])
        ->setClientLanguage($userData['language'])
        ->setSwikAmount("35")
        ->setSwikDescription("A short description of the swik")
        ->setSwikEndDay("12")
        ->setSwikEndMonth("04")
        ->setSwikEndYear("2017")
        ->setSwikId($id)
        ->setSendEmail("true")
        ->setSwikType("security deposit") // "reservation" or "security deposit" used only when setSendEmail("true")
        ->setCallbackUrl('http://mywebsite.com/confirmation');

    // Create the new Swik and get the redirect URL to validate it
    $result = $swkAPI->newDirectSwik($swik);

    // Log the error if one occured and return the result
    if ($result['status'] == 'ko') {
        error_log("Failed to create a swik " . $result['message']);
    }
    return $result;
}

echo json_encode(makeNewDirectSwik("myId", $_POST));

```


[[<< Get the list of your Swiks|Get the list of your Swiks]] || [[Back to home|Home]] || [[Accept a Swik >>|Accept a Swik]]