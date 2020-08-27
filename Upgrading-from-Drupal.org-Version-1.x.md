Upgrading from the nodeaccess module on Drupal.org is straight forward. Remove the existing module using composer. Then add this module using composer and run the update hook.

Steps:
---
1. DO NOT UNINSTALL THE MODULE. If you do this you will lose all your settings.
2. Remove the existing module either by doing `composer remove drupal/nodeaccess` or deleting the module folder depending on how you installed it.
3. Install the new module by typing `composer require mbagnall/nodeaccess:^8`
4. In your Drupal installation, run `drush updb` or run the update process via the Drupal UI.

This will convert all of your current settings to the new module's way of storing data. 