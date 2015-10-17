### Within deep folders

* It may take longer to initialise the view as we're parsing every parent folder to look for configuration files

### Configurations

* If you have write access on a share belonging to another ownCloud instance, editing the configuration file in your folder will also modify the original folder

### Update failed, the app contains unauthorized Code

It is currently not possible to write compliant code using the tools provided by core when accessing the filesystem, so we had to make an exception. You can see exactly where we had to use non-compliant code by using the [occ utility](https://github.com/owncloud/documentation/blob/master/admin_manual/configuration_server/occ_command.rst):

`$ sudo -uwww-data ./occ app:check-code galleryplus`