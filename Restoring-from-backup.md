1. Download files from site
2. Download database dump from site
3. Extract files & database and configure to match your DB params in /config/database.php
4. Check permissions on files/folders
5. If there are any errors, double check the plugins that are installed & ensure you have a users table!
6. If plugins seem to be missing you can install them manually at CLI - see https://octobercms.com/docs/console/commands#plugin-install-command for syntax, and list of plugins can be found at http://staging.mautic.org/maut-org-adm/system/updates/manage (see code column for plugin 'name' to reference when installing
7. Once all is in place, the back-end is at the same path as the staging site
8. If you're locked out, here's how to add a user https://octobercms.com/forum/post/admin-account-suspended-how-to-get-back-in#post-6285 (although I found the superuser setting wasn't in permissions any more but a separate field set with a 1)