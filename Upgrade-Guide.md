## Upgrading To 3.0 From 4.x

### Homestead.yaml File

Under the `features` section you will need to indicate the default database type to use when Homestead automatically creates the databases that you have listed under the `databases` section.

Dusk utilities now come preinstalled in the Vagrant box, so the `webdriver` setting can be removed from the `features` section.
