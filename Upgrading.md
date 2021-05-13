Before you begin updating Homestead you should ensure you have removed your current virtual machine by running the following command in your Homestead directory:

```
vagrant destroy
```

Next, you need to update the Homestead source code. If you cloned the repository, you can execute the following commands at the location you originally cloned the repository:

```
git fetch

git pull origin release
```

Next, you should update the Vagrant box using the `vagrant box update` command:

```
vagrant box update
```

After updating the Vagrant box, you should run the `bash init.sh` command from the Homestead directory in order to update Homestead's additional configuration files. You will be asked whether you wish to overwrite your existing `Homestead.yaml`, `after.sh`, and `aliases` files. 

> **NOTE** if you do not wish to override your current settings then please review the [Upgrading](#Upgrading) section below.

```
// macOS / Linux...
bash init.sh

// Windows...
init.bat
```

Finally, you will need to regenerate your Homestead virtual machine to utilize the latest Vagrant installation:

```
vagrant up
```

## Upgrading from a Preview Version

### Upgrading To 4.0 From 3.x

Pull down the new Homestead changes from master, perform the changes mentioned below, and then kill & 

#### Homestead.yaml File

Under the `features` section you will need to indicate the default database type to use when Homestead automatically creates the databases that you have listed under the `databases` section.

Dusk utilities now come preinstalled in the Vagrant box, so the `webdriver` setting can be removed from the `features` section.
