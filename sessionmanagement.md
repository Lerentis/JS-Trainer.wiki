# Session-Management

<!-- toc -->

<br>

The Session-Management in this web-Application is based on the phpBB3.1 Session-Management to ensure a global session for the user.
In order to achieve this we work in our entire code with the phpBB3.1 API.

## Registration

We will go over the registration and the login process on the php end, but not the html forms. These are self explaining.

```
<?php

define('IN_PHPBB', TRUE);
define('FORUM_ADD',TRUE);
define('IN_PORTAL',TRUE);

$phpbb_root_path = '/usr/share/phpBB3/';
$phpEx = substr(strrchr(__FILE__, '.'), 1);

include($phpbb_root_path . 'common.' . $phpEx);
include($phpbb_root_path . '/includes/functions_user.' . $phpEx);
include($phpbb_root_path . '/phpbb/passwords/manager.' . $phpEx);

// Start session management

$user->session_begin();
$auth->acl($user->data);
$user->setup();

$state = null;

$data = array(
    'firstname'             => $request->variable('firstname',''),
    'lastname'              => $request->variable('lastname',''),
    'password'              => $request->variable('password',''),
    'email'                 => $request->variable('email','')
);

$passwords_manager = $phpbb_container->get('passwords.manager');
$hashPass = $passwords_manager->hash($data['password']);


$user_row = array(
    'username'              => $data['firstname'],
    'user_password'         => $hashPass,
    'user_email'            => $data['email'],
    'group_id'              => 2, // by default, the REGISTERED user group is id
    'user_type'             => USER_NORMAL,
    'user_ip'               => $user->ip,
    'user_regdate'          => time()
);

    if($user_id = user_add($user_row,$cp_data=false)){
        $state =  $data['firstname'] . " successfully registered";
        $auth->login($data['firstname'],$data['password']);
        header('refresh:2,../user.php');
    }
    else{
        $state = "registration failed";
        header('refresh:2,../register.php');
    }
?>

```

At first we need some setup of the user management of phpBB with the calls of:

* $user->session_begin();
* $auth->acl($user->data);
* $user->setup();

These start the Session-Management of phpBB and let's us use more functions of the ACL (Account Control Layer). 
As a next step we need to get our variables from the user.
The needed variables are submitted via https-POST, but are striped from any malicious code with the:

* $request->variable('FIELD');

Function, provided by phpBB.
As we will not store plaintext passwords in 2016 (that should never be the case), we hash them with the phpBB passwords manager. This hash is a salted **bcrypt** hash, which is state of the art in modern BSD and some Linux based Operating Systems.

* $passwords_manager = $phpbb_container->get('passwords.manager');
* $hashPass = $passwords_manager->hash($data['password']);


Now we only have to save all our data in an array and use the function user_add to handle the registration process. 
After a successful registration the user should already be logged in. We achieve this by calling the login function of our ACL-Object. This gives us a valid php-Session in phpBB as well as on our website.

## Login

```
<?php

define('IN_PHPBB', true);

$phpbb_root_path = '/usr/share/phpBB3/';
$phpEx = substr(strrchr(__FILE__, '.'), 1);

include($phpbb_root_path . 'common.' . $phpEx);

// Start session management
$user->session_begin();
$auth->acl($user->data);
$user->setup();

$username=$request->variable('username','');
$password=$request->variable('password','');

$result=$auth->login($username,$password , true);

$state = null;

if($result['status'] == LOGIN_SUCCESS ){
    $state = "login success";
    header('refresh:2,../user.php');
}
else{
    $state = "login failed";
    header('refresh:2,../login.php');
}
?>

```
The login process is as described in the [Registration](#Registration) part rather easy. We simply setup a Session-Management and call the login function of the ACL object.

## Logout

```
<?php

define('IN_PHPBB', true);

$phpbb_root_path = '/usr/share/phpBB3/';
$phpEx = substr(strrchr(__FILE__, '.'), 1);

include($phpbb_root_path . 'common.' . $phpEx);

// Start session management
$user->session_begin();
$auth->acl($user->data);
$user->setup();

if($user->data['is_registered']){
    $user->session_kill();
    $user->session_begin();
    header('refresh:0,../index.php');
}else{
    header('refresh:0,../index.php');
}

?>
```

The logout is more a refresh of the session and declare the new session as invalid. We have to do it like that, to ensure a global session.
The specific functions are again part of the ACL object:

* $user->session_kill();
* $user->session_begin();