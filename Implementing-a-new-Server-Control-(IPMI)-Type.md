Packages can implement new Server Control Types to add support for IPMI/other power control devices that do not come with SynergyCP by default. Implementing a new Server Control type is simple.

## Create the Handler

The Handler is the class that runs certain PHP code when a user clicks a power control button on your Server Control Type. All Handlers must implement the interface `App\Server\Control\Type\ControlHandler`. It is recommended that you start by copying our `ControlDoNothing` class which can be found [here](https://gist.github.com/cabloo/774e4950f5d65bf49a26f0f84d9002c3).

You can name your version of the class whatever you like, just make sure it's in your package's namespace.

## Add the Handler

To add the Handler to the list of available options, you will need to do a [Database Migration](https://github.com/synergycp/scp-package-seed/wiki/Database) to include it. An example of this can be found with the `ControlDoNothing` class above.