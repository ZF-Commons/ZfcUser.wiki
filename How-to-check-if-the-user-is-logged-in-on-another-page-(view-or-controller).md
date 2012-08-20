## Task
Check if the user is logged in on another page (ie: user identity widget)

## Solution
ZfcUser provides a View Helper ([zfcUserIdentity](https://github.com/ZF-Commons/ZfcUser/blob/master/src/ZfcUser/View/Helper/ZfcUserIdentity.php)) which you can use from any view script in your application.  Just add the following call to the location in your markup where you want the form to be rendered:

```
<?php echo $this->zfcUserIdentity(); ?>
```

### Furthermore
You can also get user's fields, like email:

```
<?php echo $this->zfcUserIdentity()->getEmail(); ?>
```

### Controller
You can also return the same value inside your custom controller:

```
<?php echo $this->zfcUserAuthentication()->getIdentity(); ?>
```

### Note
The view helper may also return the Authentication Service :

```
<?php $authService = $this->zfcUserIdentity()->getAuthService(); ?>
```