Once the module is enabled, you can configure your content types. You can enable or disable Nodeaccess for any specific type of content desired. Some nodes can be access-enabled and some can be access-ignored. Your choice. _Keep in mind that if you do not click the enabled checkbox before saving the defaults for a node type, those defaults will not be saved._

When you add or create a new node type (Structure > Content Type > Add), you will be able to open the relevant tab in the list of tabs at the bottom of the node type information. From here you can select to enable content type access and define default roles. Author roles cannot be set on a per-node basis. Those are always taken from the defaults on this page.

![](https://mbagnall.s3.us-east-1.amazonaws.com/node-configuration.png)

## IMPORTANT:

If you grant authenticated users edit permission, you cannot revoke that for any user who is a member of authenticated users. For example, if you wanted all users to be able to edit a node except for one user, you cannot do this by granted edit permission to authenticated users, then adding the user to the node without view permissions. Drupal doesn't let you do that.