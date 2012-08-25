## Task
Perform a custom action when a new user account is created.  

## Solution
The user service (`zfcuser_user_service`) provided by ZfcUser triggers an event (`createFromForm`) immediately before persisting the user account. 

If you have access to the service locator which ZfcUser has previously loaded it's services into, you can simply pull the user service and attach an event to it's internal event manager. 

```php
$zfcServiceEvents = $locator->get('zfcuser_user_service')->getEventManager();
$zfcServiceEvents->attach('createFromForm', function($e) {
    $user = $e->getParam('user');  // User account object
    $form = $e->getParam('form');  // Form object
    // Perform your custom action here
});
```

If you can't get access to the user service instance directly, you can use the StaticEventManager to attach an event directly via the class name:

```php
$em = \Zend\EventManager\StaticEventManager::getInstance();
$em->attach('ZfcUser\Service\User', 'createFromForm', function($e) {
    $user = $e->getParam('user');  // User account object
    $form = $e->getParam('form');  // Form object
    // Perform your custom action here
});
```