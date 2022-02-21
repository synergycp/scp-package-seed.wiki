## **Setting Up an EventServiceProvider**

In order to add a listener to an event you’ll need to set up a new `EventServiceProvider` class. The naming convention for the new class should be the package name followed by `EventServiceProvider`. It should inherit the `EventServiceProvider` class.

```
<?php

namespace Packages\Rdns\App;

class RdnsEventServiceProvider extends EventServiceProvider
{
//a protected $listen array is need in the EventServiceProvider
  protected $listen = [
    //set the event class to an array
    CreatedEvent::class => [
      //you can have multiple listeners for the same event
      EventLogger::class,
      SyncToServer::class,
    ],
    DeletedEvent::class => [
      EventLogger::class,
      DeleteFromServer::class,
    ],
  ];
}
```

Add your new `EventServiceProvider` to your packages' `providers.php` file, refer to [Service Providers](https://github.com/synergycp/scp-package-seed/wiki/Service-Providers). Only one EventServiceProvider is needed, but you can have multiple if you wish to organize your package that way.


## **Setting Up a Listener to an Event**

Add the listener classes you want listening to the event. Listener classes must have a public handle method with the event as the parameter. Example:

```
<?php

namespace Packages\Rdns\App;

class DeleteFromServer {
  //the argument for the handler needs to be the event the listener is tied to in the EventServiceProvider
  public function handle (DeletedEvent $event) {
   //the logic for the event listener runs in the handle method
  }
}
```

Then add the event class you wish to listen to and the listener to your `EventServiceProvider`'s mapping.

