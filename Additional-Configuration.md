
CONFIGURATION
-------------

When you enable this module, you will not have immediately restricted access to your site. You need to enable Nodeaccess for each
content type you wish to set access to. If you disable a content type from node access, then access to those nodes in that type will
default to what you have listed in your permissions and not be controlled on a per node basis.

**ALLOWED ROLES:**

Allowed roles are configured in the permissions section under Nodeaccess. Select the roles that you wish to control access to. Note that if you elect to grant access to Authenticated Users, all of the roles become granular. Authenticated grants make everything else granular. Note that if you elect authenticated grants for any permission on any node, that node becomes accessible to all roles within that permission set.

![](https://mbagnall.s3.us-east-1.amazonaws.com/per-node-access.png)
---
**NODE TYPE SETTINGS:**  
<img src="https://mbagnall.s3.us-east-1.amazonaws.com/content-sidebar-open.png" align="right">
For each node type on your site, you can set default role access permissions 
and choose if the nodeaccess tab should be available on that node edit page. If nodeaccess
options for that node are not enabled, the grant tab will not appear on the node 
edit page regardless of user permissions.

For each node type, you can also choose the default permissions for that type. 
To emulate standard Drupal permissions, you would give anonymous user and 
authenticated user view permissions for each node type. Note that once this 
module is first enabled, view grants are defined for each node based on the
current access grants in the permissions section of your Drupal site.

The default permissions for each node type will apply to any node which does 
not have permissions set, either at the time you submit the settings or when 
any new node is created. For already existing nodes, the defaults will apply 
only to those nodes which have not had custom permissions set on the node 
grants tab.

Note that on the defaults section for each node type you can set permissions for
node authors. These cannot be modified on a per-node basis. So set these wisely.

**TIPS:**

If you grant authenticated users edit permission, you cannot revoke that for 
any user who is a member of authenticated users. For example, if you wanted 
all users to be able to edit a node except for one user, you cannot do this by
granted edit permission to authenticated users, then adding the user to the 
node without view permissions. Drupal doesn't let you do that.
